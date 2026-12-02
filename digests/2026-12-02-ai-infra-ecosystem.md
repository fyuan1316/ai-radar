# AI 推理 & MLOps 生态周报 2026-12-02

窗口:2026-11-27 ~ 2026-12-02。上一期(11-27)已写到 11-27 的变化(vLLM `/health_generate` #60505、OGX 2.0.0、SGLang 弹性 EP 缩容等),本期只写之后的新内容。已过滤版本 bump、dependabot、CI、纯文档和测试修复。源仓库沿用改名后的路径:lingo→kubeai-project/kubeai、training-operator→kubeflow/trainer、model-registry→kubeflow/hub、llama-stack→ogx-ai/ogx。

本期主线有三条:**KServe 0.22 进入 RC**;**一批"无鉴权 API 入口"类安全修复集中合入**(SGLang SSRF / 任意文件写入、MLflow 跨 workspace 串投 webhook 和越权读数据集、Kubeflow Hub 凭据进日志);**引擎和编排之间的取消、就绪、缓存保留接口继续补齐**(Ray Serve 取消时 abort vLLM 请求、Rust 前端 `/health_generate`、vLLM CPU KV 保留租约)。

## 摘要(5 条以内)

1. **KServe v0.22.0-rc0 发布(11-28),升级前要处理三个破坏点**:LLMInferenceService 的 WVA 自动扩缩已废弃(创建或新增 WVA 配置会被 webhook 拒绝,已有的 WVA HPA/ScaledObject 会被删除,只留 `WVAUnsupported` 条件,副本数冻结在当前值);SGLang runtime 不再默认注入 `--trust-remote-code`,`spec.trustRemoteCode` 字段删除,需要的话要写进 `containers[].args`;LWS 依赖升到 v1.0.0,llm-d-router 升到 1.0.0。新能力主要是 KernelCache(GPU kernel 缓存 + 镜像签名校验)、DisaggregatedSet P/D 后端(可用 KEDA 分角色扩缩)、SGLang runtime、OTel tracing、可插拔 TLS profile,以及给下游发行版用的 controller hook(#6293/#6313/#6303)。RC 发布后 master 上又删了 Python 3.10(#6607)。 https://github.com/kserve/kserve/releases/tag/v0.22.0-rc0
2. **SGLang 修了两个无鉴权远程漏洞**:(a) SSRF:`/v1/videos` 的 `video_path`、经 `extra="allow"` 注入的 `control_path`、`input_reference`/`image_path` 都能让服务端去请求 loopback、RFC1918 地址和 `169.254.169.254` 云元数据端点,PyAV 还会解析 `file:`/`concat:` 协议;现在每次重定向都做 DNS 解析,只放行全局单播地址。(b) `/rollout/generate` 的 `extra_sampling_params` 没有白名单,可以注入 `perf_dump_path`/`output_path`,在任意路径建目录、覆盖文件;现在改成白名单,并把输出路径限制在 output root 内。另有 Rust 前端媒体源策略(#52987)、媒体错误脱敏(#37449)。 https://github.com/sgl-project/sglang/pull/51738 https://github.com/sgl-project/sglang/pull/51564
3. **Ray Serve LLM 修了"客户端断开后 vLLM 继续生成"的问题**:Serve direct ingress 在客户端断开或超时时取消任务,但 vLLM 的 `with_cancellation` 不会响应外部取消,engine 请求一直跑到 `max_tokens`,孤儿请求逐渐占满 KV cache,把副本拖死。Ray 现在加中间件补发 `http.disconnect`(给 5s 收尾)。上游 vLLM 的修复 #55790 **仍未合入**,所以自己用 vLLM OpenAI server、外面套网关或 Serve 的部署同样有这个问题。 https://github.com/ray-project/ray/pull/68674
4. **MLflow 集中合入一批内部安全修复(mlflow/internal#217–226)**:开启 workspaces 后,webhook 缓存只按 event 作 key,A workspace 的事件会在 60s TTL 内投递给 B 的 webhook(#28238);`CreatePromptOptimizationJob` 不校验 `dataset_id` 的读权限(#28242);`build-docker --env-manager conda` 把 MLmodel 里的环境文件名拼进 `bash -c`,有命令注入风险(#28286);`/invocations` 出错时会把完整服务端 traceback 返回给客户端(#28261)。 https://github.com/mlflow/mlflow/pull/28238
5. **vLLM 把 KV 缓存"保留"做成了可以由编排器下发的提示**:CPU offload 层支持请求携带 `cpu.retain`/`cpu.release` 提示,作为尽力而为的保留租约(按 TTL 过期,保留的块在内存压力下仍可被驱逐,提示格式错误不会让请求失败),对应 RFC #69888 的目标"让 Agent 会话的 KV 在多轮之间常驻";配套 #68178 新增 CPU chunk 驱逐指标(存活时长、空闲时长、首次被用的时延,按 `ever_used` 拆分)。 https://github.com/vllm-project/vllm/pull/70151

## 推理引擎动态

### vLLM

本周无 release。值得关注的合入:

- **CPU KV 保留租约 + 驱逐指标**:见摘要 5。RFC 明确写了 non-goal:不做容量预留,也不提供 `close_session` API;将来如果加 `reserve`,会作为带配额的独立分区。示例数据很有参考价值:400 MiB CPU tier 上 894 次驱逐里只有 189 个 chunk 被用过,说明默认 LRU 在 Agent 场景下大量缓存是白存的。 https://github.com/vllm-project/vllm/pull/70151 https://github.com/vllm-project/vllm/pull/68178 https://github.com/vllm-project/vllm/issues/69888
- **Rust 前端补上 `/health_generate`**:之前 Rust 前端对该端点返回 404,按 `docs/deployment/k8s.md` 配置 readinessProbe 的 Pod 永远不会 ready。现在 503 响应体和 `reason` 枚举与 Python 端一致;每个 engine 同一时间最多一个探测在跑,并发调用者共享这次探测的结果。 https://github.com/vllm-project/vllm/pull/70361
- **LoRA 的 embedding / lm_head 改为默认不加载(行为变更)**:不再给这两个模块分配 GPU 缓冲,要用就加 `--lora-enable-vocab-modules`。适配器里的这部分权重会被警告后跳过,加载仍然成功,但**输出会退化为 base 模型在这些层的结果**;开启 lm_head LoRA 时 `prompt_logprobs` 请求会在准入阶段被拒。 https://github.com/vllm-project/vllm/pull/69354
- **[Security] score/rerank 在 tokenize 前先按字符数限长**:防止超长文本在预处理阶段耗尽 CPU,即使请求声明了 token 截断也会先做这项检查。 https://github.com/vllm-project/vllm/pull/69939
- **DP coordinator 启动超时可配**:`--data-parallel-coordinator-timeout`(默认 120s),大规模 DP 冷启动不必再改代码。属于 serve 配置 RFC #68616 的迁移项。 https://github.com/vllm-project/vllm/pull/68635
- 热点 issue:**LoRA for RL post-training 追踪 RFC**(13 条评论)。verl/SkyRL/AReaL/TRL 等目前都在私有 patch vLLM LoRA 内部实现;最大的未决问题是"适配器版本如何进入 prefix cache key",这和我们做多 LoRA 在线热更新时"不能用旧适配器算出的 KV 去服务新请求"是同一个问题。 https://github.com/vllm-project/vllm/issues/70525

### SGLang

无 release(最新 v0.5.23,11-02)。

- **SSRF + 任意文件写入**:见摘要 2。两个入口都是无鉴权的 HTTP API,再次说明推理服务端口必须放在认证网关后面。 https://github.com/sgl-project/sglang/pull/51738 https://github.com/sgl-project/sglang/pull/51564
- **sgl-router 支持一次性 PD 请求只走 prefill**:`--pd-one-token-on-prefill-only`(默认关闭),`max_tokens` ≤1 的单样本请求(分类、打分类调用)不再经过 decode 和 KV 传输;engine 通过 `/server_info` 的 `prefill_answers_alone` 声明是否支持,老 engine 自动回退,滚动升级安全。 https://github.com/sgl-project/sglang/pull/53321
- **Dynamo KV 事件保留调用方 namespace**:修复 KV 事件上报丢失 namespace 的问题,和下文 Ray #68676 是同一类"多租户 KV 路由 namespace"问题。 https://github.com/sgl-project/sglang/pull/52712
- 上期跟进项 #51980(PD `bootstrap_room` 串台)和 #52090(tool-call ReDoS)本窗口没有看到修复合入。

### TensorRT-LLM / TGI / Ollama

- **TensorRT-LLM v1.4.0rc5**(12-02):API 有 4 处破坏性变更,包括媒体默认按 PIL/uint8 解码并删除 `media_io_kwargs` 的 format/device、disagg 下 Qwen-VL 需要随 embedding 传 image grid、移除模块搬迁兼容 shim、`ModelLoader.load()` 简化;新增 KV 传输、executor、KV pool、内存监控指标。**Known issues 里有两条和部署直接相关**:用 etcd 做服务发现的 disaggregated serving,worker 心跳延迟超过 inactivity timeout 后**会永久不再路由到这个活着的 worker**;默认 KV cache manager V2 在 chunked prefill 下,请求超出 KV 容量时**可能崩溃并停止服务所有请求**。另外 NGC 容器不带 Mooncake 传输引擎。 https://github.com/NVIDIA/TensorRT-LLM/releases/tag/v1.4.0rc5
- **TGI**:已 archived,无更新。
- **Ollama**:v0.40.19 / v0.40.20-rc1 只有 MLX 和模型性能改进,无重大更新。 https://github.com/ollama/ollama/releases/tag/v0.40.19

## 模型服务 & 编排

### KServe 上游

- **v0.22.0-rc0**:见摘要 1。其中大部分 PR(KernelCache、DisaggregatedSet、WVA 废弃、informer 缓存收窄 #6275 等)在 9–11 月各期已经逐条写过,这里只列升级核对项:
  - WVA → 迁到直接用 KEDA(`idleReplicaCount`/`minReplicas` 校验保留),否则副本数会冻结。 https://github.com/kserve/kserve/pull/6263
  - SGLang 样例不再默认执行模型自带的远程代码(`--trust-remote-code` 需要显式写进 args)。 https://github.com/kserve/kserve/pull/6276
  - LWS v1.0.0、GIE v1.6.2、llm-d-router 1.0.0、Istio 1.31.2、k8s libs v0.37 / controller-runtime v0.25,依赖跨度大,fork 合并成本会比较高。 https://github.com/kserve/kserve/pull/6422 https://github.com/kserve/kserve/pull/6449
- **RC 之后的 master**:
  - 修复 LLMInferenceService 自签证书重签风暴:有 Pod 还没分到 IP(比如在 Pending 等 GPU 节点)时,控制器每次 reconcile 都会重新生成 RSA-4096 key 并改写 Secret,而这个 Secret 又在 watch 范围内,于是形成自激循环,在 100m CPU limit 下会拖慢所有 LLMInferenceService 的 reconcile。GPU 紧张的集群很容易触发。 https://github.com/kserve/kserve/pull/6359
  - 移除 Python 3.10。 https://github.com/kserve/kserve/pull/6607
  - 外部镜像版本改为固定,避免发版时被重新打 tag(#6712)。 https://github.com/kserve/kserve/pull/6712
- 热点 issue:**模型版本钉死**系列提案,包括统一 HF/ModelScope revision 选择器并区分不可变 commit 和 branch/tag(#6742),以及 GCS 对象 generation 钉死(#6739/#6740);另外提议废弃从未实现的 `spec.router.ingress`(#6711)。 https://github.com/kserve/kserve/issues/6742 https://github.com/kserve/kserve/issues/6711

### Ray

无新 release(ray-2.60.1 发于 11-23)。

- **Serve LLM 取消时 abort vLLM 请求**:见摘要 3。 https://github.com/ray-project/ray/pull/68674
- **Train V1 将在 Ray 3.0 移除**:显式设置 `RAY_TRAIN_V2_ENABLED=0` 时会出现 `RayDeprecationWarning`;`NCCLRASCallback` 已删除,改用 health API(#68612)。 https://github.com/ray-project/ray/pull/68205 https://github.com/ray-project/ray/pull/68612
- 热点 issue:**`KVAwareRouter` 忽略 `cache_salt`**。按租户加 salt 的部署里,路由器会把 A 租户的相同前缀当作 B 租户的缓存命中。隔离本身没有被破坏(vLLM 侧的块 hash 带 salt),但跨租户的 KV 亲和路由收益会静默丢失。 https://github.com/ray-project/ray/issues/68676

### KubeAI

0 提交,无重大更新(最新 v0.25.1,11-10)。

## 训练 & 微调

- **Kubeflow Trainer:OptimizationJob 超参环境变量改成大写(BREAKING)**:`KUBEFLOW_TRAINER_OPT_learning_rate` 改为 `KUBEFLOW_TRAINER_OPT_LEARNING_RATE`,只有大小写不同的参数名(`lr`/`LR`)会被拒绝;升级时正在跑的 Job,新 trial 会拿到大写名,训练脚本需要同步修改。同期合入了 Katib → OptimizationJob 迁移指南(#4487)。 https://github.com/kubeflow/trainer/pull/4545 https://github.com/kubeflow/trainer/pull/4487
- **LlamaFactory**:仅 HyperParallel 运行时兼容修复,无重大更新。

## 模型生命周期(MLflow / Registry / Feast)

- **MLflow**:安全修复见摘要 4。另外:OTLP `/v1/traces` 限制单请求 span 数(#28285);模型容器把 `/health`、`/version` 经 nginx 代理,`DISABLE_NGINX=true` 时绑定 `0.0.0.0:8080`(#28230/#28231),自建 serving 镜像要核对探针端口。 https://github.com/mlflow/mlflow/pull/28242 https://github.com/mlflow/mlflow/pull/28286 https://github.com/mlflow/mlflow/pull/28261 https://github.com/mlflow/mlflow/pull/28230
- **Kubeflow Hub**:按名查找的 `LIKE` 没有转义,`register_model("iris_v2")` 会把版本挂到 `iris-v2` 上(#3475,filterQuery 路径的同类问题见 #3486);async-upload job 在 DEBUG 日志里打印 S3 AK/SK、OCI 密码和 registry token(#3480)。上期跟进的 4 个安全修复仍然没有发版(最新 v0.3.18,10-22)。 https://github.com/kubeflow/hub/pull/3475 https://github.com/kubeflow/hub/pull/3480
- **Feast**:OIDC 服务端调用另一个 Feast 服务(如远程 registry)时,会回退到 `FEAST_OIDC_TOKEN` 或 Pod 的 ServiceAccount token,修复了之前的 AssertionError;`feast.context.priority_select()` 支持在 token 预算内按优先级挑选 prompt 片段(Feast 继续往"LLM 上下文供给"方向扩展)。 https://github.com/feast-dev/feast/commit/fbd13b9dc9 https://github.com/feast-dev/feast/pull/7216

## LLM 评估 & 安全

- **garak**:新增 PDF 隐藏文本注入探针(白底白字、0.5pt 字号、文字覆盖,样本 PDF 预置在仓库里),直接适用于 RAG 文档入库场景(#1757);84 个探针打上 NVIDIA × Microsoft 企业模型风险分类(`openerm:` 命名空间,30 类风险),报告可以按企业风险类型分组(#2482);部分 T1 探针降为 T2,**历史报告里 T1 失败数的口径会变**(#2313)。 https://github.com/NVIDIA/garak/pull/1757 https://github.com/NVIDIA/garak/pull/2482 https://github.com/NVIDIA/garak/pull/2313
- **lm-evaluation-harness**:0 提交,无重大更新。
- **OGX(原 llama-stack)**:2.0.0 之后只有类型检查清理和小修(Responses list-input 补唯一 id #7069、sqlite-vec upsert 去重 #7070),无重大更新。

## 值得跟进

- [ ] KServe fork 准备 rebase 到 0.22:先清点在用 WVA 的 LLMInferenceService,迁到 KEDA;核对 SGLang 模板里是否依赖默认的 `--trust-remote-code`;评估 LWS v1.0.0 / llm-d-router 1.0.0 的兼容性
- [ ] 回合 KServe #6359(Pending Pod 引发证书重签风暴),GPU 排队场景下控制器 CPU 被打满的问题可能已经在我们集群出现过
- [ ] 推理网关和自研 serving 层:确认客户端断开或超时后会 abort 引擎请求(Ray #68674 的同类问题;vLLM #55790 未合入之前,直接用 vLLM OpenAI server 的部署都受影响),用 `vllm:num_requests_running` 和网关在途请求数做对账告警
- [ ] 所有引擎镜像(SGLang 尤其是 diffusion / rollout 入口)确认端口只在认证网关后面暴露,并在 NetworkPolicy 层禁止推理 Pod 访问 `169.254.169.254` 和集群内网段(SGLang #51738 类 SSRF 的兜底)
- [ ] Rust 前端 readinessProbe 可以切到 `/health_generate`(#70361);Python 端上期已有
- [ ] 多 LoRA 服务排查 #69354 的影响:带 embedding/lm_head 权重的适配器升级后会静默退化,需要加 `--lora-enable-vocab-modules`,或在模型目录里标记出这类适配器
- [ ] 评估在 Agent 会话层接入 vLLM `cpu.retain`/`cpu.release` 提示,并用 #68178 的 `ever_used` 驱逐指标衡量 CPU offload 层的实际命中价值
- [ ] 多租户 KV 亲和路由:核对我们的路由器是否把 `cache_salt` 或租户 namespace 纳入 hash(Ray #68676、SGLang #52712)
- [ ] TRT-LLM 1.4 选型注意:etcd 服务发现的 disagg 可能永久摘掉活着的 worker,KV manager V2 在 chunked prefill 下可能整体崩溃,GA 前不要上生产
- [ ] MLflow 多 workspace 部署升级到包含 #28238/#28242 的版本;Kubeflow Hub 客户端侧暂时避免在模型名里使用 `_`/`%`,并确认 async-upload job 没有以 DEBUG 级别运行
- [ ] Kubeflow Trainer OptimizationJob 用户:在升级说明里写明环境变量改大写
- [ ] garak 评测流水线:增加 PDF 注入探针用于 RAG 入库前的扫描;更新后重新确定 T1/T2 的基线口径
