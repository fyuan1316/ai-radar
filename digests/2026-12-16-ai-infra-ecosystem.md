# AI 推理 & MLOps 生态周报 2026-12-16

窗口:2026-12-09 ~ 2026-12-16(接上期 12-09)。边界日 12-09 合入的 PR 已按 PR 号与上期判重,上期写过的(sgl-router #56434、MLflow #28457/#28526/#24420、Ray #68948 等)不再重复。已过滤版本 bump、dependabot、CI、文档、单模型适配和 kernel 调优类提交。源仓库沿用改名后的路径(lingo→kubeai-project/kubeai、training-operator→kubeflow/trainer、model-registry→kubeflow/hub、llama-stack→ogx-ai/ogx)。

本期新 release:TensorRT-LLM v1.4.0rc6(12-09)/ rc7(12-15)、KServe v0.22.0-rc1(12-09,上期发稿时还没发布)、MLflow 3.12.2/3.12.1/3.8.3/3.8.2(仅 Databricks `spark_udf` 修复)、Ollama v0.40.23-rc0。vLLM、SGLang、Ray 本周没有发版,变化都在 main 上。

本期主线有两条:
- **vLLM 把 Rust 前端变成默认选项**:main 上 `VLLM_USE_RUST_FRONTEND` 默认值从 `0` 改为 `auto`,下一个版本起,`vllm serve` 能用 Rust 前端时就会用。Rust 前端同时补上了 TLS 证书热加载。我们的运行时模板、探针和监控指标都要按"默认是 Rust 前端"重新验证一遍。
- **引擎层的多租户安全修复集中出现**:vLLM 有路径穿越和视频解码导致进程崩溃两处修复;SGLang 修了 `--trust-request-chat-template` 在三个路由上失效、客户端可以伪造健康检查请求 id 两个问题;TRT-LLM 给 disagg 协调器和 KV bounce 通道加了鉴权;MLflow Gateway 修了两处 SSRF/凭据外泄。PD 分离方面,vLLM 新增 KV 校验和,SGLang 补上了失败请求的 KV 释放时序。

## 摘要(5 条以内)

1. **vLLM main 默认改用 Rust 前端(`VLLM_USE_RUST_FRONTEND=auto`)**:`auto` 模式先调用 `vllm-rs frontend --dry-run` 判断 Rust 前端能不能服务当前配置,能就用 Rust,不能就退回 Python 前端,并在日志里写明原因;`--grpc-port` 这类只有 Rust 实现的输入会直接选 Rust(#72401)。12-15 合入的 #72769 把默认值从 `0` 改为 `auto`,还没有进入任何 release。如果要固定使用 Python 前端,需要显式设置 `VLLM_USE_RUST_FRONTEND=0`。Rust 前端同时新增 `--enable-ssl-refresh`(默认关):每 5 秒轮询证书、私钥和 CA 文件的内容,变化后原子替换 HTTP/gRPC 监听器的 TLS 上下文,已建立的连接继续用旧证书。因为按路径重新解析,所以兼容 cert-manager 和 K8s Secret 挂载的 symlink 原子替换方式(#47362)。 https://github.com/vllm-project/vllm/pull/72769 https://github.com/vllm-project/vllm/pull/72401 https://github.com/vllm-project/vllm/pull/47362
2. **推理引擎集中修复多租户安全问题**:(a) vLLM 的两个示例 connector(encoder cache、hidden state)之前直接用请求里的标识符拼文件路径,`../escaped` 这样的标识符可以在共享存储目录之外创建或覆盖文件;现在按 resolve 后的真实路径校验(#51448)。OpenCV 视频解码挪到独立子进程,恶意构造的视频容器导致 native 崩溃时,只会让这一个请求返回 `ValueError`,不会再拖垮 API server(#60612)。(b) SGLang 的 `--trust-request-chat-template`(默认关)之前只在 `/v1/chat/completions` 和 `/v1/tokenize` 生效,`/v1/responses`、`/v1/decisions`、`/v1/systemone` 上请求仍然可以替换服务端的 chat template;现在所有渲染路径共用同一处检查(#58285)。客户端之前可以把 `rid` 设成健康检查前缀,让请求永远拿不到回复、状态残留,SIGTERM 排空也会一直等它;现在只接受服务端自己生成的探针 rid(#58159)。(c) TRT-LLM disagg 协调器在配置 `internal_request_auth_key` 后对请求做 HMAC 签名校验,拒绝未签名、篡改、时钟偏差超过 60 秒和重放的请求,并限制请求体大小(#22935)。NIXL bounce 控制消息改为 token 授权,wire 版本从 3 升到 4;**版本不一致的对端会退回标准 NIXL,只打一条警告**,滚动升级 ctx/gen worker 时要注意(#23113)。 https://github.com/vllm-project/vllm/pull/51448 https://github.com/vllm-project/vllm/pull/60612 https://github.com/sgl-project/sglang/pull/58285 https://github.com/sgl-project/sglang/pull/58159 https://github.com/NVIDIA/TensorRT-LLM/pull/22935 https://github.com/NVIDIA/TensorRT-LLM/pull/23113
3. **PD 分离:KV 数据正确性与资源回收**:(a) vLLM 新增与具体 connector 无关的 KV 校验和(`--kv-transfer-config` 里的 `enable_kv_checksum`,默认关):prefill 侧用 Triton kernel 按层和 KV head 计算 checksum,跨 TP/PP 汇总后随 `kv_transfer_params` 发给 decode,decode 加载完成后再算一遍做比对,不一致时按 `kv_load_failure_policy`(`fail` 或 `recompute`)处理。P/D 两侧 TP、PP、block size 不同也能比对,目前不支持 context parallel(#72296)。这解决的是"KV 传输静默损坏、输出出错但没有任何报错"的问题。(b) SGLang 在 prefill 请求失败或被中止时,之前可能在传输 worker 还在读的情况下就释放了 KV 行;现在先等传输排空再释放(每轮调度最多等 5 秒,无开关,A/B 测试显示没有吞吐损失)(#56602)。(c) 本周 vLLM 热点 issue:GB200 NVL72 上用 NIXL `cuda_ipc`/MNNVL 时,prefill 退出后,读过它 KV 的 decode 进程仍然映射着那块显存(每卡约 50 GB),新 prefill 调度到同一节点会因为显存不足起不来,**K8s 滚动升级会卡住**,只能重启 decode 才能释放(#73115,未修复)。 https://github.com/vllm-project/vllm/pull/72296 https://github.com/sgl-project/sglang/pull/56602 https://github.com/vllm-project/vllm/issues/73115
4. **TensorRT-LLM v1.4.0rc6/rc7 带来多项破坏性变更**:rc6 基础镜像升到 NGC PyTorch 26.11(CUDA 13.5、PyTorch 2.15),要求 Python 3.12;Responses API 的 `parallel_tool_calls` 默认改为 true;新增实验性的 `trtllm-serve --enable_checkpoint_mode`,提供 `/ready` 和 `/checkpoint/*` 接口。rc7 把 `/health`、`/version`、`/v1/models` 移到独立的 system router,**删除了 `OpenAIServer` 上对应的方法,子类覆盖这些方法将不再生效**(#21448);外部 `trtllm.engine.v1` 引擎(`TLLM_ENGINE_ENDPOINT`)改走标准的 LLM + OpenAIServer 链路(#23772)。上期写过的 disagg `/health` 误报和 etcd 租约恢复(#17206/#23327)已随 rc7 发布;rc6 的已知问题里有一条"etcd 服务发现在心跳延迟后可能永久不再路由到存活 worker",rc7 已不再列出。 https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.4.0rc7 https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.4.0rc6
5. **MLflow:tracking server 可以直接对外提供 MCP,Gateway 修复两处凭据外泄**:`mlflow server --enable-mcp`(默认关)通过 HTTP `/mcp` 暴露 tracking 的 MCP 工具,请求在进程内转给 REST 处理,复用同一套鉴权、workspace 隔离和响应脱敏,没有单独的 MCP 权限表(#28243)。trace 存储可以插件化,通过 `--trace-store-uri` / `MLFLOW_TRACE_STORE_URI` 和 tracking 存储分开配置(#27263)。安全方面:LiteLLM 1.113 新增的 OAuth client-credentials 参数会被 Gateway 透传,调用方可以让服务端向任意主机(包括 loopback)发 POST,绕过了上游主机保护;现在拒绝 `oauth_*` 参数(#28814,有对应的 GHSA)。`UpdateGatewaySecret` 之前可以只改 `api_base`/`auth_url`,把已保存的 key 发到调用方指定的新主机;现在改这两个字段必须同时重新提供 `secret_value`(#28694,破坏性变更)。 https://github.com/mlflow/mlflow/pull/28243 https://github.com/mlflow/mlflow/pull/27263 https://github.com/mlflow/mlflow/pull/28814 https://github.com/mlflow/mlflow/pull/28694

## 推理引擎动态

### vLLM

无新 release,main 上的变化:

- **Rust 前端默认开启、TLS 热加载**:见摘要 1。Rust 前端的其他补齐:`/metrics` 增加标准进程指标(#72792);render server 也提供 `/metrics`(#72795);gRPC 新增 prefix cache 重置和 profiling 控制 RPC(#71259);修复引擎退出时没有安装信号处理、没有杀掉引擎进程组的问题(#72530);引擎死亡时,正在进行的 `/health_generate` 请求会先拿到响应再退出(#73778)。 https://github.com/vllm-project/vllm/pull/72792 https://github.com/vllm-project/vllm/pull/72530
- **安全修复**:见摘要 2。另外 `orjson` 换成 `meteorjson`(#73410);Rust chat template 对非法 strftime 格式的处理(#69270);scale-out 多模态特征解码后会做校验(#66237)。 https://github.com/vllm-project/vllm/pull/73410
- **PD 与 KV**:KV 校验和见摘要 3。Mooncake 新增 decode 侧主动拉取的 `MooncakePullConnector`(#61974);Mooncake 传输层抽象出 backend 接口并支持 TENT(#64486);NIXL P/D 支持 PCP prefill(#61746)。 https://github.com/vllm-project/vllm/pull/61974 https://github.com/vllm-project/vllm/pull/64486
- **启动与内存**:新增 `--release-weight-page-cache`(默认关),所有 rank 加载完成后用 `posix_fadvise(DONTNEED)` 把 checkpoint 文件从 page cache 里释放掉。在多个推理 Pod 共享节点内存的场景下,可以减少 page cache 占用(#58625)。 https://github.com/vllm-project/vllm/pull/58625
- **容错**:缩容后释放失效的 NCCL communicator(#68132);异步 EPLB worker 失败会上报给容错模块,不再卡住(#66146);`AsyncLLM.shutdown()` 会让正在处理的请求明确失败,不再挂起(#73157/#73092)。 https://github.com/vllm-project/vllm/pull/68132
- **热点 RFC**:"引擎在线重配置:热加载和计划内的热重启"。PoC 数据显示,一次完整重启要 2~9 分钟,不重启直接替换 forward 只要 1~4 秒;目标包括在线调整 KV 容量、batch 上限和并行度(#73184,讨论中)。如果落地,"改配置就要滚动重建 Pod"的运维模式会改变。 https://github.com/vllm-project/vllm/issues/73184

### SGLang

无新 release,main 上的变化:

- **安全修复**:见摘要 2。另外 PD 模式下拒绝 `--allow-auto-truncate`(#58585);metadata buffer 布局不一致的 PD 对端会在握手时被拒绝(#51742)。 https://github.com/sgl-project/sglang/pull/58585 https://github.com/sgl-project/sglang/pull/51742
- **`/metrics` 改由独立子进程渲染**:之前 Prometheus multiprocess registry 在 HTTP 事件循环上同步渲染并持有 GIL,每次抓取期间所有流式响应都会停顿,表现为周期性卡顿。现在由一个常驻 helper 进程渲染,输出内容逐字节相同;helper 超时或崩溃时这次抓取返回 503,下次抓取重新拉起 helper(#56463)。**我们平台的抓取间隔如果设得比较短,升级前后可以对比一下流式 ITL 毛刺**。 https://github.com/sgl-project/sglang/pull/56463
- **sgl-router 新增感知 TTFT 的 `load_based` 策略**:在共享 L3 KV(Mooncake over RDMA)场景下,综合计算队列、L3 预取等待和 decode 压力选择 worker。PR 给出的数据(8 卡 GLM-5.3-Flash):相比 `cache_aware`,P95 TTFT 降 10.2%,队列等待降 56%,GPU 负载不均衡度(CV)降 26.5%;代价是 L1 命中率从 93% 降到 53%,命中更多转到 L3(#56952)。 https://github.com/sgl-project/sglang/pull/56952
- PD 释放时序修复见摘要 3;另外 PD decode 侧的 TTFT 改为从 prefill 收到请求时开始计时(#56608)。 https://github.com/sgl-project/sglang/pull/56608

### TensorRT-LLM / TGI / Ollama

- **TensorRT-LLM**:rc6/rc7 见摘要 4,协调器和 bounce 鉴权见摘要 2(这两个 PR 在 rc7 发布之后合入,要等下一个 rc)。另外,profiling API 有破坏性收紧:`/start_profile` 会严格校验参数,`profile_prefix` 拒绝路径分隔符,非法输入不会再让 worker 进程退出(#23374)。 https://github.com/NVIDIA/TensorRT-LLM/pull/23374
- **TGI**:已 archived,无更新。
- **Ollama**:v0.40.23-rc0 和 main 上主要是 MLX runner、新模型和 OpenAI 兼容细节,无重大更新。 https://github.com/ollama/ollama/releases/tag/v0.40.23-rc0

## 模型服务 & 编排

### KServe 上游

**v0.22.0-rc1** 已于 12-09 发布(上期发稿时还没有)。其中 llm-d v1.1.0 的集成(#6705)和 vLLM 参数透传修复(#6689)在 12-15 的 OAI 周报里已经从 RHOAI 3.7 的角度写过,这里不重复。 https://github.com/kserve/kserve/releases/tag/v0.22.0-rc1

窗口内 master 上值得关注的变化:

- **LLMInferenceService 新增 Pod 资源归属指标**:新增 `kserve_llminferenceservice_pod_info`,通过 K8s controller ownership 校验出 Pod UID 和服务 UID 的对应关系(支持 Deployment、LeaderWorkerSet、DisaggregatedSet),可以用 PromQL 把 Pod 的 CPU、内存、GPU 用量准确地关联到具体服务,避免 Pod 重名造成错误归属;还支持导出用户指定的标签(#6780)。**这正是做按服务/按租户 GPU 成本分摊需要的数据**。 https://github.com/kserve/kserve/pull/6780
- **S3/Azure 存储 URI 的前缀匹配问题**:`s3://bucket/models/bert` 之前会把 `models/bert-v2/` 也一起下载进来。现在可以在 URI 后加 `?strictPrefix=true` 开启精确匹配;默认仍是旧行为,但会打弃用警告(#6538)。 https://github.com/kserve/kserve/pull/6538
- 自签服务证书只因 SAN 变化而重签时复用原有私钥,避免每次生成 RSA-4096 密钥带来的 CPU 尖峰(#6515);InferenceGraph router Pod 设置 `RuntimeDefault` seccomp,可以通过 PSA restricted 校验(#6846);新增 storage initializer 的发行版定制钩子,用于给 `hf://` 下载注入平台 CA(#6849)。 https://github.com/kserve/kserve/pull/6515 https://github.com/kserve/kserve/pull/6846

### Ray

无新 release,master 上的变化:

- **Ray Serve LLM 路由状态同步改造**:多个 `LLMRouter` 之间的负载预留和会话绑定改为通过 Rust replica mesh 同步;`LLMServer` 的请求生命周期事件改为通过 ZMQ PUB/SUB 直接发给所有 router,不再走 Python 事件循环上的 Serve RPC 广播。某个 router 挂掉也不会让其他 router 一直占着它的负载预留(#67917)。 https://github.com/ray-project/ray/pull/67917
- **Serve 缩容到零的修复**:`min_replicas=0` 加 `initial_replicas` 的 deployment,在 KubeRay 增量升级(`NewClusterWithIncrementalUpgrade`)后,`initial_replicas` 会一直作为副本数下限,导致无法缩到零;现在只在 `target_capacity<100` 时才生效(#68195)。 https://github.com/ray-project/ray/pull/68195
- **最低 Python 版本升到 3.11(破坏性变更)**:3.10 下无法再安装(#68838),自定义 Ray 镜像要跟着升级。 https://github.com/ray-project/ray/pull/68838
- Autoscaler V2 支持把多 worker 的副本作为整体分组扩缩(#68097)。 https://github.com/ray-project/ray/pull/68097

### KubeAI

0 提交,无重大更新。

## 训练 & 微调

- **Kubeflow Trainer**:controller 配置校验现在会拒绝"开启 `metrics.auth.enabled` 但没开 `secureServing`"的组合。之前只有 Helm 模板做了检查,用 kustomize 或手改配置的部署会以明文 HTTP 暴露带鉴权的指标端点,导致 bearer token 明文传输(#4660)。另外修了恢复后 TrainJob 状态显示不准确的问题,并新增 Suspended 列(#4656)。 https://github.com/kubeflow/trainer/pull/4660 https://github.com/kubeflow/trainer/pull/4656
- **LlamaFactory**:只有 Qwen4 模型和 SFT 适配,无重大更新。

## 模型生命周期(MLflow / Registry / Feast)

- **MLflow**:MCP over HTTP、可插拔 trace 存储和 Gateway 安全修复见摘要 5。其他权限修复:artifact listing 的 `path` 如果放在请求体里,之前会按根目录做鉴权,绕过了 experiment/run 级别的检查(#28658);basic-auth 下的 registry 和数据集搜索会按读权限过滤结果(#28840/#28830/#28796)。`MLFLOW_ALLOW_MODEL_CODE_EXECUTION=false` 现在也覆盖 `add_libraries_to_model`、`WheeledModel` 和 `spark_udf` 路径,不再对模型自带的 requirements 执行 pip(#28603/#28660,破坏性变更)。Helm chart 默认允许 K8s Service FQDN 作为合法主机(#28569)。 https://github.com/mlflow/mlflow/pull/28658 https://github.com/mlflow/mlflow/pull/28603 https://github.com/mlflow/mlflow/pull/28569
- **Kubeflow Hub**:只有 catalog 索引、过滤查询和 Python 客户端的 bug 修复,无重大更新。
- **Feast**(无新 release):新增通过 Flink Operator 做物化的 `FlinkApplicationComputeEngine` 和 Flink 流处理器;新增在线/离线特征一致性监控;gRPC feature server 在 registry 刷新失败后会继续重试刷新,不再停止。 https://github.com/feast-dev/feast/commit/0390528881c5445678e3f2eb461eaf82f16cbb82 https://github.com/feast-dev/feast/commit/0108659c15e8b937fa3ca72feeea80ba5613d026 https://github.com/feast-dev/feast/commit/e9352d354874ad9ea8db8fc9185d49ab721b4735

## LLM 评估 & 安全

- **lm-evaluation-harness**:只有任务数据集和指标修复,无重大更新。
- **garak**:只有 AVID 报告导出整理和探针 bug 修复,无重大更新。
- **OGX(原 llama-stack)**:只有 provider 兼容性修复(SGLang 的 `parallel_tool_calls=False`、Anthropic thinking 关闭的映射等)和集成测试,无重大更新。

## 值得跟进

- [ ] **vLLM 运行时模板适配 Rust 前端默认**:下一个 vLLM 版本发布后,用 `auto` 跑一遍我们的启动参数,从日志确认实际用的是哪个前端;核对 Rust 前端的 `/metrics` 指标名和 `/health`、`/health_generate` 探针行为是否和 Python 前端一致;对接 cert-manager 的部署评估开启 `--enable-ssl-refresh`。暂时需要固定 Python 前端的部署,显式设置 `VLLM_USE_RUST_FRONTEND=0`。 https://github.com/vllm-project/vllm/pull/72769
- [ ] **PD 分离部署**:在 vLLM P/D 预发环境开启 `enable_kv_checksum` 并设置 `kv_load_failure_policy=recompute`,评估开销;在 GB200/MNNVL 上做 P/D 滚动升级前先确认 #73115 的状态,必要时在升级编排里加上"替换 prefill 时联动重启 decode"的步骤。 https://github.com/vllm-project/vllm/issues/73115
- [ ] **安全基线**:如果平台托管 SGLang 并开放 `/v1/responses`,在包含 #58285 的版本发布前,网关层先剥离请求中的 `chat_template_kwargs.chat_template`;vLLM 如果用了示例 connector,升级到包含 #51448 的版本;TRT-LLM disagg 部署配置 `internal_request_auth_key`,ctx/gen 升级时注意 bounce wire 版本 3→4 会退回标准 NIXL。 https://github.com/sgl-project/sglang/pull/58285
- [ ] **TRT-LLM 1.4 适配**:运行时镜像改用 Python 3.12 / CUDA 13.5;确认有没有子类覆盖了 `OpenAIServer.health()`;Responses API 的 `parallel_tool_calls` 默认值变化需要告知用户。 https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.4.0rc7
- [ ] **KServe 成本可观测**:用 `kserve_llminferenceservice_pod_info` 加 DCGM 指标,做一版"每个 LLMInferenceService 的 GPU 用量"看板;用户的 S3 模型 URI 评估统一加 `?strictPrefix=true`。 https://github.com/kserve/kserve/pull/6780
- [ ] **MLflow 托管服务**:升到包含 #28814/#28694 的版本;评估把 `--enable-mcp` 作为面向 Agent 的实验追踪入口(复用现有 workspace 权限);调用 `UpdateGatewaySecret` 的客户端代码要适配"改 URL 必须带 secret"。 https://github.com/mlflow/mlflow/pull/28814
- [ ] **Ray 镜像**:自定义 Ray 镜像升级到 Python ≥3.11;用 KubeRay 增量升级、并且配置了 `min_replicas=0` 的 Serve 应用,等 #68195 发版后验证能否缩到零。 https://github.com/ray-project/ray/pull/68195
