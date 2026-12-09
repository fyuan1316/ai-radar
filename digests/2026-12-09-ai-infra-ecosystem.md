# AI 推理 & MLOps 生态周报 2026-12-09

窗口:2026-12-04 ~ 2026-12-09(接上期 12-04 之后)。本期有 4 个大版本:vLLM v0.35.0、SGLang v1.0.0、Ray 2.61.0、Feast v0.69.0。发版说明里上期已写过的内容(vLLM Rust 前端 `/v1/messages`、Mooncake 跨 PP 复用、Feast 共享 registry 默认拒绝等)不再重复,只写之前没写过、且影响平台集成的部分。已过滤版本 bump、dependabot、CI、纯文档,以及单模型适配和内核调优类提交。源仓库沿用改名后的路径(lingo→kubeai-project/kubeai、training-operator→kubeflow/trainer、model-registry→kubeflow/hub、llama-stack→ogx-ai/ogx)。

本期主线有两条:
- **上游集中做"破坏性收紧"**:Ray 默认开 token 鉴权,SGLang 1.0 把以前"警告后自动改写"的配置改成直接启动失败,并给管理接口单独上 key;vLLM 宣布 v0.37 移除旧的 `api_server` 入口。我们的运行时模板和监控抓取配置都需要跟着改。
- **PD 分离的故障处理从引擎内部延伸到路由层和服务发现层**:sgl-router 在 decode 失败时中止 prefill;TRT-LLM 修了 disagg 协调器在 worker 死掉后 `/health` 仍返回 200 的问题,以及 etcd 租约过期后无法恢复的问题;vLLM 支持 P/D 实例分别做进程 checkpoint/恢复。

## 摘要(5 条以内)

1. **Ray 2.61.0 所有集群默认开启 token 鉴权(破坏性变更)**:除非设置 `RAY_AUTH_MODE=disabled`,否则每个节点、driver、client 都要带集群 token,dashboard 打开任何页面前都要求 token。各节点、dashboard、autoscaler 以及 Serve HAProxy exporter(9101)的 **Prometheus 指标端点也要 token**,没带返回 401,token 错误返回 403;可以带 token 抓取,或者设置 `RAY_AUTH_SKIP_METRICS=1`。KubeRay 侧要注意:**KubeRay ≤1.7.x 时,RayCluster 没配 `authOptions: {mode: token}` 的话头节点会起不来**;KubeRay 1.8.0+ 在没配 authOptions 时会给每个容器注入 `RAY_AUTH_MODE=disabled`。另外,auth 关闭的集群反而会拒绝带 `Authorization` 头的请求(HTTP 401),前面挂的反向代理必须剥掉这个头。 https://github.com/ray-project/ray/releases/tag/ray-2.61.0
2. **SGLang v1.0.0:配置校验从"警告后改写"变成"直接失败",管理接口必须用独立 key**:0.5 系列中已弃用的 flag 和环境变量(`--disable-cuda-graph`、`--dp-size + --enable-dp-attention`、`SGL_` 前缀等)现在会导致启动失败,报错里会给出替代项;环境变量值非法也直接启动失败,不再回落到默认值。权重更新、LoRA 加载/卸载、profiling、`/pause_generation`、`/pd_role_switch` 等**管理接口必须配置 `--admin-api-key`**,只有 `--api-key` 时返回 403(#49896)。sgl-model-gateway 已从仓库删除,由 **sgl-router 0.1.0** 接替(镜像 `lmsysorg/sgl-router:v0.1.0`,部分 gateway 功能还没迁移过来)。官方从 1.x 起承诺:先弃用再移除,"静默覆盖用户配置"一律视为 bug。 https://github.com/sgl-project/sglang/releases/tag/v1.0.0
3. **vLLM v0.35.0:镜像改为 Python 3.14,旧 `api_server` 入口将在 v0.37 移除,发版包含两个多租户相关的安全修复**:所有官方镜像从 Python 3.12 换成 3.14,默认 CUDA 13.2.1,挂载进容器的自编译扩展需要重新构建(#68457);`python -m vllm.entrypoints.openai.api_server`、旧 `grpc_server`、`run_batch` 入口**将在 v0.37.0 移除**,需要迁到 `vllm serve`(#66688);安全方面,CUDA kernel 指针运算从 int32 改为 int64,修复了 `num_tokens*stride` 超过 2^32 时**跨用户数据泄露**的问题(#53131),上期写过的 `--root-path` 鉴权绕过修复(#52794)也是首次随正式版发布。 https://github.com/vllm-project/vllm/releases/tag/v0.35.0 https://github.com/vllm-project/vllm/pull/53131
4. **PD 分离:路由层和服务发现层的故障处理补齐**:(a) sgl-router 在 decode 返回非 2xx、传输报错或请求过期时会主动中止 prefill。此前 prefill 会一直卡在 `Bootstrapping`,直到 300s 超时才释放负载计数(#54417);对流式 decode,改为等到第一个非错误 SSE 事件才放开 prefill(#55844);默认重试次数从 0 次改为 1 次,只在客户端还没收到任何响应时才重试(#55696)。(b) TRT-LLM disagg 协调器启动完成后,`/health` 之前无条件返回 200,ctx/gen worker 死掉也照样返回 200;现在根据路由器的存活列表判断(#17206)。etcd 租约过期后,worker 之前无法重新注册,现在能检测到过期并恢复(#23327)。 https://github.com/sgl-project/sglang/pull/54417 https://github.com/sgl-project/sglang/pull/55844 https://github.com/NVIDIA/TensorRT-LLM/pull/17206 https://github.com/NVIDIA/TensorRT-LLM/pull/23327
5. **MLOps 组件的多租户边界继续收紧**:Feast v0.69.0 的 offline server 对每个请求的 feature view 都校验 `read_offline` 权限;SQL 字符串形式的 `entity_df` 会以 offline store 自己的凭据执行,不受 feature view 范围限制,所以**默认禁止**,需要 `offline_server.enable_sql_entity_df: true` 开启,开启后调用还要求 project `update` 权限,operator CRD 增加了对应的 `enableSqlEntityDf` 字段。MLflow 的 artifact 代理之前没有先解析路径里的 `.` 段再做 workspace 隔离,`./workspaces/<其他workspace>/x` 形式的路径没有和不带 `./` 的同一路径走同一套校验;现在会先解析再校验,并拒绝删除 artifact 根目录和 workspace 根目录(#28457)。 https://github.com/feast-dev/feast/commit/dd1d8ddc782bab205a31ccd167d3fc84a7713c47 https://github.com/mlflow/mlflow/pull/28457

## 推理引擎动态

### vLLM

**v0.35.0**(12-08,1709 个提交):平台集成相关的部分见摘要 3。补充:

- **新增 `/health_generate` 就绪端点**(Python 和 Rust 前端都有,#60505/#70361):真正跑一次生成来判断就绪,比 `/health` 更适合做 K8s readiness probe,但要注意探针本身会占用推理算力。 https://github.com/vllm-project/vllm/pull/60505
- **其他移除和默认值变化**:`lm-format-enforcer` 结构化输出后端已删除;Mamba1、DBRX、TeleChat2/3 等模型已删除;embedding/`lm_head` LoRA 改为需要 `--lora-enable-vocab-modules` 显式开启(#69354);TorchAO 量化后端将在 v0.37 移除。**模型目录里如果还有 DBRX/Jamba,升级前要下架**。 https://github.com/vllm-project/vllm/releases/tag/v0.35.0
- 输入预算类防护:新增按 prompt 计算的媒体预处理字节上限 `VLLM_MAX_MEDIA_PREPROCESSING_BYTES`(默认约 683 MiB);`/tokenize`、`/score`、`/rerank` 等接口也开始受 `max_tokenize_tokens` / `VLLM_MAX_COMPLETION_PROMPTS` 约束(#69098、#67348、#53473)。 https://github.com/vllm-project/vllm/pull/69098

发版后合入 main 的变化:

- **NIXL push 模式改为按路由器下发的 `transfer_id` 配对 P/D 请求(破坏性变更)**:路由器给同一次分发的 P 和 D 请求设置同一个新 id,不再按 request id 匹配。这修了客户端重试导致 request id 重复时配错对的问题。**没有设置 `transfer_id` 的路由器会导致跳过 KV 传输,decode 侧自己重新算 prefill**(不报错,只是性能退化);`NIXL_CONNECTOR_VERSION` 升到 18。Mooncake 和 MoRI-IO 已经在用这个方案。 https://github.com/vllm-project/vllm/pull/59758
- **KV connector 支持进程 checkpoint,NIXL P/D 实例可以分别恢复**:引擎释放 KV 之后调用 connector 的 `checkpoint_prepare/restore`;每次恢复都会给 engine id 换一个新后缀,强制对端重新握手;同一份 checkpoint 可以恢复出多个副本。目前只有 NIXL 支持,而且要求启动时就开 `--checkpoint-prepare-on-startup`。对"冷启动加速 / 快速扩副本"很有用。 https://github.com/vllm-project/vllm/pull/64371
- **容错:控制器可以主动暂停健康引擎,再做重试或缩容**(#65200):缩容成功后会唤醒所有存活引擎。之前在空闲状态下同时杀掉 rank0 worker 和 DP coordinator,幸存引擎都报告健康,但第一个请求就会超时;现在修复了。PR 里的验证是在 OpenShift 上做的。 https://github.com/vllm-project/vllm/pull/65200
- 其他:可选的跨 DP prefill hold(`--enable-prefill-hold`,在线拟合每步成本,用 ski-rental 策略决定是否延后 prefill,#66927);Mooncake 高并发 KV 拉取遇到 EMFILE 时调大 ZMQ socket 上限(#72215);Rust 前端补上媒体域名和本地路径白名单,与 SGLang 的同类功能对齐(#72506);对象存储 KV 层新增 Azure Blob 后端(#71646)。 https://github.com/vllm-project/vllm/pull/66927 https://github.com/vllm-project/vllm/pull/72215 https://github.com/vllm-project/vllm/pull/72506 https://github.com/vllm-project/vllm/pull/71646

### SGLang

**v1.0.0**(12-04,1835 个 PR):破坏性变更见摘要 2。补充:

- **安全**:`/server_info`、日志、crash dump 中的 access key 和 HiCache 存储凭据都做了脱敏(#48518、#49761);tokenizer worker 和 WebSocket 路由之前没应用 API key,已修复(#49894);Python 和 Rust 服务端改为从同一张表读取每个路由的鉴权级别(#50559)。 https://github.com/sgl-project/sglang/pull/49894
- **Rust 前端(实验性,`SGLANG_RUST_SERVER=1`)**:覆盖了 Python 服务端几乎全部 HTTP API(OpenAI、`/v1/responses`、Anthropic Messages、Ollama、score/embed/rerank)。和 vLLM 的路线一样,都在把前端换成 Rust。 https://github.com/sgl-project/sglang/releases/tag/v1.0.0
- **扩展点**:平台和插件可以在不改 SGLang 源码的情况下注册 kernel、attention 后端、MoE 执行器、KV dtype、权重传输和 HiCache 存储后端。**接入国产加速卡或自研 KV 存储不再需要维护 fork**。 https://github.com/sgl-project/sglang/releases/tag/v1.0.0
- 行为变化:`usage.completion_tokens_details` 总会返回(模型没有思考时 `reasoning_tokens: 0`,之前是 null);有回溯风险的 `stop_regex` 会被拒绝;PD multiplexing(`--enable-pdmux`)已移除。

发版后合入 main 的变化:

- **sgl-router PD 链路**:见摘要 4。另外,对已关闭连接不再原样重发 PD 的某一段请求(#56434);`--chat-routing` 默认改为 `reorg`(#55467)。 https://github.com/sgl-project/sglang/pull/56434
- **路由器接入外部 KV 索引后端**:KV Indexer 增加 placement 上报,并新增 Global KVCM(Tair KVCM MetaService)后端,属于"超节点 L1 KV 共享"系列的第 4 个 PR。 https://github.com/sgl-project/sglang/pull/56248
- **KV 下载路径校验**:从 KV 存储拉取模型文件时,之前直接用 key 拼本地路径,带 `../` 或绝对路径的 key 可以写到模型目录之外;现在先用 realpath 校验(S3 connector 同类修复见 #53039)。 https://github.com/sgl-project/sglang/pull/53041
- Mooncake PD 控制面改用带版本号的 wire 格式(#53950,上期 #53825 的后续);引擎会把空闲的 HBM 借给 Mooncake 池(#53975);`/v1/loads` 会上报已推送给 rank 但 scheduler 还没收到的请求数(#55518)。 https://github.com/sgl-project/sglang/pull/53950 https://github.com/sgl-project/sglang/pull/53975

### TensorRT-LLM / TGI / Ollama

- **TensorRT-LLM**(无新 release):
  - disagg `/health` 误报就绪、etcd 租约恢复:见摘要 4。
  - **NIXL 对端断连后永久不可用**:UCX 报出 `NIXL_ERR_REMOTE_DISCONNECT` 后,对端元数据没有失效,之后发往这个 peer 的所有传输都立即失败,只能重启进程。现在改为单飞探测加退避后刷新对端元数据(修复 #22530 引入的回归)。 https://github.com/NVIDIA/TensorRT-LLM/pull/23085
  - **`trtllm-serve` 可以挂接外部自定义引擎**:新增 `trtllm.engine.v1` 协议客户端,通过 `TLLM_ENGINE_ENDPOINT=<host:port|unix://...>` 把 OpenAI 前端接到符合协议的外部引擎(C++/Rust 实现都可以);目前是 MVP,暂时没有 CLI 参数。 https://github.com/NVIDIA/TensorRT-LLM/pull/23555
- **TGI**:已 archived,无更新。
- **Ollama**:v0.40.22-rc1 和 main 上的提交主要是 MLX runner 和 OpenAI/Anthropic 兼容细节修复,无重大更新。 https://github.com/ollama/ollama/releases/tag/v0.40.22-rc1

## 模型服务 & 编排

### KServe 上游

v0.22.0-rc1 的发版准备已经合入(#6797),但 release 还没发布。窗口内值得关注的修复:

- **LLMInferenceService 没配 `spec.router.route` 时一直 `Ready=False`**:从 v0.20 开始,带 scheduler、但只用 `spec.router.gateway.refs`、没有 HTTPRoute 的服务会卡在 `WaitingForGateway`。现在改为从 InferencePool 的 `status.parents` 取 gateway refs 来判断。 https://github.com/kserve/kserve/pull/5972
- **LLMInferenceService 支持 `modelscope://` URI**:私有仓库通过 ServiceAccount 引用的 `MODELSCOPE_API_TOKEN` Secret 访问;单机、多机、prefill、tokenizer 工作负载都走同一条下载路径。**对国内用户很实用**。 https://github.com/kserve/kserve/pull/6438
- 节点删除后会回收对应的 LocalModelNode 和它的下载 Job(之前会一直 Pending 并持续告警,#6478);Python 同步 predict 支持可选的线程 offload(#5020)。 https://github.com/kserve/kserve/pull/6478 https://github.com/kserve/kserve/pull/5020

### Ray

**ray-2.61.0**(12-05):token 鉴权默认开启,见摘要 1。补充:

- 注意:上期写过的 GCS Lease 选主(#68322)和 gang PG 泄漏修复(#68524)**不在 2.61.0 中**,还要等下个版本。
- **Serve**:gang 副本在迁移、滚动更新、缩容、删除时会优雅排空(#67172);HAProxy 和多路复用入口改为经过各 application 自己的 request router(#66592);健康检查区分 `ActorUnavailableError` 和 actor 死亡(#65986)。 https://github.com/ray-project/ray/releases/tag/ray-2.61.0
- **Ray LLM**:新增 ModelExpress 支持,新副本可以直接从正在服务的副本拉取权重和编译缓存(#67316),冷启动扩容可以借鉴;内置 vLLM 升到 0.34.0。 https://github.com/ray-project/ray/pull/67316
- **Ray Train**:新增 `RunConfig.health_config`(alpha,由控制器、节点、worker 三层探针驱动);关闭 Train V2 时会提示 Train V1 将在 Ray 3.0 移除。Ray Data 最低 pyarrow 版本升到 23.0.0(破坏性变更)。
- 发版后:Ray on Spark 的 job server 也要求 token(#68948);PG 被删除时 actor 一定会被销毁,不会再被重启(#68910)。 https://github.com/ray-project/ray/pull/68948

### KubeAI

0 提交,无重大更新。

## 训练 & 微调

- **Kubeflow Trainer**:initializer 新增 Kaggle 存储提供方,可以下载模型和数据集(#4514);其余为文档和依赖更新。 https://github.com/kubeflow/trainer/pull/4514
- **LlamaFactory**:只有一个 Ascend 文档提交,无重大更新。

## 模型生命周期(MLflow / Registry / Feast)

- **Feast v0.69.0**(12-04):offline server 权限收紧见摘要 5;上期写过的共享 registry 默认拒绝(0785b36)也包含在这个版本里。另外:feature server 和 MCP 工具调用可以输出 MLflow tracing(#7292);operator 支持给独立 MCP server 配 TLS;`/health` 改为只做存活检查,向量 registry 刷新失败不再让 `/health` 失败(2169609)。 https://github.com/feast-dev/feast/releases/tag/v0.69.0 https://github.com/feast-dev/feast/pull/7292
- **MLflow**(3.18.1 changelog 已合入,GitHub release 还没发布):
  - workspace 路径隔离修复见摘要 5。同类修复:Portkey gateway provider 会丢弃客户端传入的 `x-portkey-*` 头,防止客户端覆盖服务端配置(#28526);请求体 protobuf 只解析了一部分时直接拒绝(#28510);detection secret 缺少 provider key 时,不再回落使用服务端自己的 key(#28366,延续上期 #28409 的思路)。 https://github.com/mlflow/mlflow/pull/28526 https://github.com/mlflow/mlflow/pull/28366
  - AI Gateway endpoint 新增 `exclude_content` 选项,trace 中不记录请求和响应内容,适合有合规要求的场景。 https://github.com/mlflow/mlflow/pull/24420
- **Kubeflow Hub**:proxy 新增 `MR_READ_ONLY=true` 只读模式,两个 API 版本的写请求都返回 403,CORS 预检照常放行;可以用来做只读副本或灾备站点。 https://github.com/kubeflow/hub/pull/3518

## LLM 评估 & 安全

- **lm-evaluation-harness**:只有任务数据集和指标修复,无重大更新。
- **garak**:v0.18.0(12-04)上期已写;窗口内只有 Refusal judge、GOAT 探针等 bug 修复,无重大更新。
- **OGX(原 llama-stack)**:**Batches 输出文件格式变了(破坏性变更)**:`response.body` 从 JSON 字符串改为 JSON 对象,错误文件每行改为 OpenAI 的完整响应结构(#7194/#7195)。另外修复了父进程退出后 job worker 成为孤儿进程的问题(#7197)。 https://github.com/ogx-ai/ogx/pull/7195 https://github.com/ogx-ai/ogx/pull/7197

## 值得跟进

- [ ] **Ray 2.61 升级预案**:RayCluster 模板统一显式写 `authOptions`(要启用鉴权就写 `mode: token`;要保持关闭,在 KubeRay ≤1.7 上给每个 pod 设 `RAY_AUTH_MODE=disabled`);Prometheus ServiceMonitor 加上 token,或者设置 `RAY_AUTH_SKIP_METRICS=1`;如果 Ray dashboard 前面的网关会透传 `Authorization` 头,要先确认 auth 关闭的集群不会因此返回 401。 https://github.com/ray-project/ray/releases/tag/ray-2.61.0
- [ ] **SGLang 运行时模板升级到 1.0**:先用 1.0 镜像对现有启动参数做一轮启动测试,替换已删除的 flag 和 `SGL_` 前缀环境变量;如果平台用到了 LoRA 热加载或权重更新接口,给运行时注入 `--admin-api-key`(和用户 API key 分开管理,存在 Secret 里);用到 sgl-model-gateway 的地方迁到 sgl-router 0.1.0,并逐项确认缺失的功能。 https://github.com/sgl-project/sglang/releases/tag/v1.0.0
- [ ] **vLLM 运行时模板**:把 `python -m vllm.entrypoints.openai.api_server` 改为 `vllm serve`(v0.37 将移除旧入口);用户自定义镜像有 Python 3.12 扩展的要重新构建;评估用 `/health_generate` 做 readiness probe 的探测开销;尽快升到 v0.35.0 修复 #53131 跨用户数据泄露。 https://github.com/vllm-project/vllm/pull/66688
- [ ] **PD 网关**:如果用 vLLM NIXL push 模式,网关要给同一次分发的 P/D 请求设置同一个 `transfer_id`(否则会静默退化成 decode 自己算 prefill),并加一条"KV 传输跳过率"告警;decode 失败时主动 abort prefill(参考 sgl-router #54417/#55844);PD 组的 `/health` 不能只表示"启动完成"(参考 TRT-LLM #17206)。 https://github.com/vllm-project/vllm/pull/59758
- [ ] **KServe**:用 gateway refs 而不配 route 的 LLMInferenceService 部署,等 v0.22 正式版带上 #5972;在国内环境验证 `modelscope://` 加私有 token 的下载链路。 https://github.com/kserve/kserve/pull/5972
- [ ] **Feast 托管服务**:升级到 v0.69 前,确认有没有客户端用 SQL 字符串作为 `entity_df`;需要的话通过 operator 的 `enableSqlEntityDf` 开启,并授予 project update 权限。 https://github.com/feast-dev/feast/commit/dd1d8ddc782bab205a31ccd167d3fc84a7713c47
- [ ] **MLflow 多 workspace**:升到包含 #28457 的版本;合规敏感的租户启用 AI Gateway 的 `exclude_content`。 https://github.com/mlflow/mlflow/pull/28457
- [ ] **OGX Batches**:下游解析 batch 输出文件的代码要适配 `response.body` 从字符串改为对象。 https://github.com/ogx-ai/ogx/pull/7195
