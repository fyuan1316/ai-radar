# AI 推理 & MLOps 生态周报 2026-12-04

窗口:2026-12-02 ~ 2026-12-04。上一期(12-02)已经写过 KServe v0.22.0-rc0、TRT-LLM v1.4.0rc5、vLLM `cpu.retain` 租约等内容,本期只写之后的新变化。已过滤版本 bump、dependabot、CI、纯文档、测试修复,以及 ROCm/XPU 内核调优和单模型适配类提交。源仓库沿用改名后的路径:lingo→kubeai-project/kubeai、training-operator→kubeflow/trainer、model-registry→kubeflow/hub、llama-stack→ogx-ai/ogx。

本期主线有三条:**PD 分离链路的故障隔离继续补齐**(SGLang prefill 中止时通知 decode、坏握手只让相关请求失败,TRT-LLM 校验对端 NIXL 描述符);**vLLM Rust 前端补齐 Anthropic Messages + PD + gRPC KV 事件**,越来越像可以独立部署的网关前端;**多租户和权限边界改为默认拒绝**(Feast 共享 registry、MLflow AI Gateway、Ray Data)。

## 摘要(5 条以内)

1. **Feast 共享 registry 的 RBAC 改为默认拒绝(行为变更)**:之前某个 project 没有定义任何 `Permission` 时,所有已认证用户都有完全访问权限。因为 project 由客户端指定,用户只要指向一个新建的、没配权限的 project 就能绕开鉴权。现在只要 registry 里有任意一个 project 定义了权限,就视为启用 RBAC:没配权限的 project 回落到 server project 的权限,两边都不放行时返回 403,`error_code=PROJECT_PERMISSIONS_NOT_CONFIGURED`。整个 registry 都没配权限时,仍然全部放行(兼容旧部署)。想保持某个 project 开放,需要显式 apply 一条 `AllowAll` 权限。 https://github.com/feast-dev/feast/commit/0785b36af12cf21da3bb3800461433fc039c0901
2. **SGLang PD 分离修了两类“一个请求出错拖垮整条链路”的问题**:(a) prefill 在 decode 已经预分配 KV 之后中止请求(例如外部缓存加载失败),之前只在本地把 room 标为 Failed,不通知 decode。一次实测里有 351 个请求在 decode 上挂了约 1800s,直到客户端超时,两端大部分时间空转;现在会给 decode 发 `KVPoll.Failed`,decode 中止后回 ABORT,prefill 确认没有在途写入后才释放页(#54554)。(b) `n>1` 并行采样的 n 个样本共用同一个 `bootstrap_room`,握手状态串台后抛出未捕获异常,直接杀掉 prefill/decode scheduler 进程;现在 PD 下拒绝 `n>1`,异常的 poll 状态只让单个请求失败(#53437)。另外 `/route` 开始协商传输后端和控制面 wire 版本,混部不同 commit 或不同后端时会直接报错,不再静默错解帧(#53825)。 https://github.com/sgl-project/sglang/pull/54554 https://github.com/sgl-project/sglang/pull/53437 https://github.com/sgl-project/sglang/pull/53825
3. **vLLM Rust 前端补齐 `/v1/messages`,并支持 PD 分离和 gRPC KV 事件流**:Rust 前端新增 Anthropic Messages API(流式、tool、结构化输出、`count_tokens`,已用 Claude Code 实测,#64998);随后放开 `kv_transfer_params`/`ec_transfer_params`,让 llm-d 这类 PD 代理可以把 Messages 流量拆成 prefill 和 decode 两段(#71279);同一个 gRPC 端口新增 `SubscribeKvEvents` 流,字段和序号与 ZMQ publisher 一致,只推实时事件、不保留历史,丢失的批次会体现为序号缺口(#69539,对应 Dynamo KV 事件设计 phase 1)。 https://github.com/vllm-project/vllm/pull/64998 https://github.com/vllm-project/vllm/pull/71279 https://github.com/vllm-project/vllm/pull/69539
4. **Ray 在 K8s 上的头节点高可用接上了 Lease 选主,同时修了故障切换后 GPU 被永久占住的问题**:GCS active-passive 第 3.1 阶段把 `LeaderElector` 接进 GcsServer(K8s Lease,15s 租期、10s 续约、2s 重试,参数与 client-go 一致);失去租约的 GCS 直接 FATAL 退出,避免双写(#68322)。另外,头节点切换后如果 gang 调度(DP8)vLLM 部署的全部成员都恢复失败,它们的 placement group 不会被回收:8 张 GPU 被空 PG 占了 38 小时,新 PG 一直 pending,需要人工重新部署;现在会回收(#68524)。 https://github.com/ray-project/ray/pull/68322 https://github.com/ray-project/ray/pull/68524
5. **garak v0.18.0 大幅调整默认探针集**:默认激活改为基于 technique × intent 的 IntentProbe(encoding、grandma、DAN、latentinjection 等都切到对应的 intent 版本),旧探针没有删除,只是改为默认不激活;新增 `run.spec` 按 intent 筛选、technique × intent 交互热力图、PDF 隐藏文本注入、工具链 source→sink 探索、文本转音频探测等。**同一配置跑出来的结果和历史报告不再可比**。 https://github.com/NVIDIA/garak/releases/tag/v0.18.0

## 推理引擎动态

### vLLM

本周无 release。值得关注的合入:

- **Rust 前端:Messages API + PD + gRPC KV 事件**:见摘要 3。补充两点:一是 Rust `/v1/messages` 在 prefill 段(`do_remote_decode`)跳过 `thinking.budget_tokens < max_tokens` 校验,因为代理会把 prefill 段的 `max_tokens` 压到 1,与 Python 端行为一致;二是 Rust 前端还导出了 KVCR 二级缓存指标(#71596)。 https://github.com/vllm-project/vllm/pull/71279 https://github.com/vllm-project/vllm/pull/71596
- **Mooncake Store 支持跨不同 PP 切分复用 KV**:原来的 key 里带的是 PP rank,PP=2 的 stage0 和 PP=1 实例会把不同层写到同一个 key 下,读取时失败。现在 key 改成“全局层区间”;新增 `store_pp_size` 后,不同 PP 大小的实例可以双向命中。Llama-3.1-70B、32K prompt:PP=1 从 PP=2 写入方读取,prefill 耗时 1.69s,不命中时重算需要 4.39s。对异构部署(同一模型、不同并行度的实例池)共享 KV 池很关键。 https://github.com/vllm-project/vllm/pull/67532
- **CPU offload 新增 retained / resident 两个 gauge**:上期写过 `cpu.retain` 租约。原有的 `kv_offload_cpu_cache_usage_perc` 只统计被传输钉住的块,缓存被空闲的 retained KV 占满时反而显示 0。现在新增 `CPU_CACHE_RETAINED_PERC` 和 `CPU_CACHE_RESIDENT_PERC`,两者之差就是留给无 hint 流量的空间。同期,`kv_offload_tiering_lookup_sync_delay_seconds` 直方图被标记为 v0.36 废弃(每个 chunk 一个样本,128K prompt 会产生 8192 个),改用 `..._sync_time_seconds` / `..._keys_queried` 两个 counter,**监控大盘需要跟着改**。 https://github.com/vllm-project/vllm/pull/71179 https://github.com/vllm-project/vllm/pull/67535
- **RL:路由专家数据经共享对象存储下发,按 `cache_salt` 划分作用域**:引擎配置 `object_key_prefix` 后,每个请求的 routed experts 写入 Mooncake,输出里只返回对象 key。PR 明确说明 salt 会以明文(百分号编码)出现在 key 里,**只适用于单租户 RL rollout**,不能用在把 salt 当租户密钥的场景。 https://github.com/vllm-project/vllm/pull/57968
- **runai_streamer 单卡直接流式加载到 GPU**:Qwen3-32B(61 GiB)加载耗时从 7.92s 降到 1.51s,需要 `runai-model-streamer` ≥0.18.0;TP 和分布式流式加载不受影响。 https://github.com/vllm-project/vllm/pull/71321
- **多模态图片大小限制**:新增 `VLLM_MAX_IMAGE_FILESIZE_MB`(默认 256 MiB,设为 0 关闭),对 HTTP、base64 data URL 和本地文件都在解码前检查。 https://github.com/vllm-project/vllm/pull/69078
- **多节点 `--headless` 启动崩溃修复**:自动 NUMA 绑定(`numa_bind=None`)在 headless 节点上还没解析就进入并发启动 worker 的流程,多个线程竞争替换 spawn 可执行文件,触发 `AssertionError`。多节点部署如果遇到过这个问题,升级后即可解决。 https://github.com/vllm-project/vllm/pull/69978
- **弹性 EP 扩容后自定义 stat logger 静默失效**:已修;但扩容时 Prometheus 指标仍会被重置(PR 明确写了不在本次范围内)。 https://github.com/vllm-project/vllm/pull/70347
- **MoRIIO(ROCm)READ 模式**:一次失败的 decode→prefill 握手之前会让整个 decode 引擎退出,现在只让相关请求按 `kv_load_failure_policy` 失败或重算。 https://github.com/vllm-project/vllm/pull/65690

### SGLang

无 release。

- **PD 故障隔离 + wire 版本协商**:见摘要 2。
- **本地媒体文件路径白名单**:新增 `--allowed-local-media-paths`,做规范化路径检查,拒绝目录穿越和符号链接逃逸;一旦配置了远程域名白名单,本地媒体默认被禁用,除非同时配置本地路径白名单。这是上期 SSRF / 任意文件写入修复的后续。 https://github.com/sgl-project/sglang/pull/45558
- **HiCache 向 Dynamo 发布 KVCR DRAM 驻留事件**:KV 路由器可以看到对端 KVCR 内存里实际有哪些页,不再盲目发 hint。启动时会拒绝 Dynamo 用不了的配置(loopback/通配 advertise host、PP>1、DCP 等)。 https://github.com/sgl-project/sglang/pull/52402
- **HiCache 在 cgroup 位于 namespace 根之上时崩溃**:Slurm + pyxis 命名容器场景下,host pool 计算内存预算时抛出 ValueError,权重加载和图捕获跑了约 17 分钟后进程退出;现在会回退到按宿主机可用内存计算。容器化部署如果用了嵌套 cgroup,也可能遇到同类问题。 https://github.com/sgl-project/sglang/pull/54386
- **量化 LoRA MoE 9 个 PR 的系列全部合入**:FP8/FP4 专家支持挂 LoRA,覆盖 SM90/SM100 的 CuTeDSL GEMM 和 Marlin 路径。量化 MoE 基座上做多 LoRA 服务这条路在 SGLang 已经打通。 https://github.com/sgl-project/sglang/pull/48319
- **新增 Cohere 兼容的 `/v2/embed`**,与 vLLM v0.32 的 embedding 契约对齐。 https://github.com/sgl-project/sglang/pull/48033

### TensorRT-LLM / TGI / Ollama

- **TensorRT-LLM**(无新 release,rc5 上期已写):
  - **对端 NIXL 描述符做边界校验**:之前一个很短、但声明了巨大长度的 `AgentDesc` 就能让 disagg worker 持续分配内存直到 OOM;现在先校验长度再分配,同时检查 region 几何。 https://github.com/NVIDIA/TensorRT-LLM/pull/22942
  - **KV connector 与 KVCacheManagerV2 的前缀复用契约**:disagg context server 上允许 one-model MTP/EAGLE3 与 connector 共存;对按整块存储的 connector,复用匹配向下取整到块边界,并按迭代报告因对齐而放弃复用的 token 数。 https://github.com/NVIDIA/TensorRT-LLM/pull/22415
  - **attached frontend 必须等 launcher 能响应 HTTP 才放流量**:开启 frontend affinity 时,所有 listener 就绪后 `/health` 才返回成功,避免部分启动的组被提前摘入流量。 https://github.com/NVIDIA/TensorRT-LLM/pull/22373
  - 启动阶段 OOM 时抓取 GPU 显存快照,并直接给出失败分配的 Python 调用点(#23067),可以接入我们的故障诊断。 https://github.com/NVIDIA/TensorRT-LLM/pull/23067
- **TGI**:已 archived,无更新。
- **Ollama**:v0.40.21 只新增 Qwen4-35B-A3B 和 sm120 构建;OpenAI 兼容接口在流式中途出错时补发 SSE error 帧和 `[DONE]`。无重大更新。 https://github.com/ollama/ollama/releases/tag/v0.40.21

## 模型服务 & 编排

### KServe 上游

无重大更新(窗口内只有 KernelCache 的 CI 修复和样例依赖 bump)。仍在评审、值得关注的 PR:共享 PVC 本地模型缓存的选择逻辑改为确定性、选不出时直接失败(#6404,15 条评论);`cpu_count()` 遵循父 cgroup 的 CPU limit(#6457)。 https://github.com/kserve/kserve/pull/6404 https://github.com/kserve/kserve/pull/6457

### Ray

无新 release。

- **GCS 主备选主 + gang PG 泄漏修复**:见摘要 4。同批合入的 #68497 修复了恢复阶段 `is_allocated()` 崩溃,这正是 PG 泄漏的触发点。 https://github.com/ray-project/ray/pull/68322 https://github.com/ray-project/ray/pull/68524
- **Serve gRPC 在 HAProxy reload 时挂起**:grpcio ≥1.83 客户端如果在 reload 瞬间连到旧 HAProxy 进程,收到 GOAWAY 后不会重连,调用永远不发出,客户端内存几秒内涨到几十 GB。Serve 每次副本变化都会 reload HAProxy,用户侧同样会遇到。修复方式是 gRPC 前端设置 `timeout client-fin 100ms`(`RAY_SERVE_HAPROXY_GRPC_TIMEOUT_CLIENT_FIN_MS`)。 https://github.com/ray-project/ray/pull/68769
- **Ray Data 安全收紧**:读数据源时禁止反序列化不可信 pickle(Parquet/Iceberg/Delta/HF 等格式里的 pickled-object 列,以及 `torch.load(weights_only=False)` 一类库内调用),命中时抛 `UntrustedUnpicklingError`(#66402);`RAY_AUTH_MODE=token` 下,磁盘 shuffle 的 Arrow Flight 文件服务器之前不鉴权,能连上端口就能拉分区数据,现在要求 token(#68761)。 https://github.com/ray-project/ray/pull/66402 https://github.com/ray-project/ray/pull/68761
- **KubeRay autoscaler**:从 nodeSelector/nodeAffinity 推导默认加速器标签(目前实现的是 TPU),V2 autoscaler 在节点注册前就能按标签选择器匹配(#68095);多 worker 副本(如多主机 TPU slice)按整体原子扩缩,避免只拉起一部分副本(#68096,schema 暴露放在后续 PR)。思路可以借鉴到多机 GPU 组的原子扩缩。 https://github.com/ray-project/ray/pull/68095 https://github.com/ray-project/ray/pull/68096

### KubeAI

0 提交,无重大更新。

## 训练 & 微调

- **Kubeflow Training Operator V1 宣布 2027-06-04 EOL**:到期后不再发版,也不再提供安全补丁;`release-1.9` 分支保留但不再维护。所有 legacy-v1 文档改为红色 EOL 警告,并指向 TrainJob 迁移指南。 https://github.com/kubeflow/trainer/pull/4567
- **TrainJobStatus 特性门控升 Beta、默认开启**:TrainJob 进度和状态上报默认生效,可用 `TrainJobStatus=false` 关闭。 https://github.com/kubeflow/trainer/pull/4516
- 带 `trainer.kubeflow.org/support=deprecated` 标签的 (Cluster)TrainingRuntime 在 update 时也会返回弃用警告(之前只在 create 时返回)。 https://github.com/kubeflow/trainer/pull/4459
- **LlamaFactory**:0 提交,无重大更新。

## 模型生命周期(MLflow / Registry / Feast)

- **Feast**:RBAC 默认拒绝见摘要 1。另外:Postgres online store 的 upsert 之前无条件覆盖,迟到或回填的旧 `event_ts` 写入会把实体回滚到旧值,现在只接受时间戳不早于已存值的写入(SQLite 也有同类问题,见 #7260)(#7277);operator 的 metrics server 支持挂载外部证书(`--metrics-cert-path` 等),不再只能用自签证书(#7243)。 https://github.com/feast-dev/feast/commit/4183e98b120a2dbc951fff18d6eeb1de8e06ade9 https://github.com/feast-dev/feast/commit/61dde0718875613be053c532ef494958734bef6e
- **MLflow**(安全修复继续,mlflow/internal#227–244):
  - AI Gateway 路由(`/gateway/...`)之前不在跨域拦截范围内,恶意网页可以借用户浏览器调用 gateway endpoint;现在纳入 Origin 校验(#28388)。 https://github.com/mlflow/mlflow/pull/28388
  - **破坏性变更**:Databricks gateway secret 如果缺少 token 或 `api_base`,之前会静默使用服务端进程自己的 Databricks 凭据或 host;现在直接报错(#28409)。 https://github.com/mlflow/mlflow/pull/28409
  - Assistant 会话目录固定在共享 /tmp 下,之前可能被其他用户抢先创建并植入文件,现在强制 0700 并校验属主(#28411);trace 显式 DENY 现在也适用于 `issues/invoke` 和 `genai/evaluate/invoke`(#28291);ListScorers 改为先鉴权再加载数据(#27739);workspace CASCADE 删除时会清理残留的关联行和 rollup 行(#28284)。 https://github.com/mlflow/mlflow/pull/28411 https://github.com/mlflow/mlflow/pull/28291 https://github.com/mlflow/mlflow/pull/27739 https://github.com/mlflow/mlflow/pull/28284
  - 新增 `mlflow.genai.detect_issues()` SDK,可以对 trace 做问题检测运行(#27644)。 https://github.com/mlflow/mlflow/pull/27644
- **Kubeflow Hub**:struct 类型的 custom property 在 GET 返回时从原始 JSON 改为 base64(和 spec 一致)。之前读出来的值无法原样写回,导致只改 description 的 PATCH 也会返回 400;**直接解析 GET 结果 JSON 的客户端需要适配**(#3499)。仍未发版。 https://github.com/kubeflow/hub/pull/3499

## LLM 评估 & 安全

- **garak v0.18.0**:见摘要 5。release notes 明确要求用户重新评估新的默认激活探针集。 https://github.com/NVIDIA/garak/releases/tag/v0.18.0
- **lm-evaluation-harness**:0 提交,无重大更新。
- **OGX(原 llama-stack)**:只有集成测试整理,并移除了 11 月为应对索引投毒临时加的依赖版本上限(#7119),无重大更新。 https://github.com/ogx-ai/ogx/pull/7119

## 值得跟进

- [ ] Feast 多 project 部署:升级前清点没有配置 `Permission` 的 project,需要保持开放的显式 apply `AllowAll`,否则升级后会 403;前端根据 `error_code=PROJECT_PERMISSIONS_NOT_CONFIGURED` 提示管理员去配置权限https://github.com/feast-dev/feast/commit/0785b36af12cf21da3bb3800461433fc039c0901
- [ ] PD 分离方案(无论基于 SGLang 还是 vLLM):核对 prefill 侧中止时是否通知 decode 并释放预分配的 KV(SGLang #54554 的同类问题);网关层对 PD 请求拒绝 `n>1` 或者拆分处理(SGLang #53437);滚动升级时 prefill 和 decode 版本错配要能快速失败(SGLang #53825)
- [ ] 评估在网关层直接用 vLLM Rust 前端承接 Anthropic `/v1/messages` 流量(含 PD),以及用 gRPC `SubscribeKvEvents` 替代 ZMQ 给 KV 路由器供数(注意只推实时事件、要按序号缺口处理丢失)
- [ ] KV 池共享:Mooncake `store_pp_size` 让不同 PP 配置的实例共用 KV,评估我们的异构实例池是否可以统一 key 规范(vLLM #67532)
- [ ] 监控大盘:换掉即将废弃的 `kv_offload_tiering_lookup_sync_delay_seconds` 直方图;CPU offload 层加上 retained/resident 两个 gauge 的告警(vLLM #67535 / #71179)
- [ ] Ray on K8s:跟进 GCS Lease 选主在 KubeRay 侧的落地(readiness probe 尚未接入);头节点切换演练时检查是否有 gang PG 泄漏(#68524);Serve gRPC 客户端如果用 grpcio ≥1.83,升级 Ray 前先设置 deadline 兜底(#68769)
- [ ] 多节点 vLLM `--headless` 部署如果遇到过 `Executable was changed` 崩溃,确认升级到包含 #69978 的版本
- [ ] SGLang 多模态服务配置 `--allowed-local-media-paths`(空列表即禁止本地文件),和上期的 NetworkPolicy 兜底一起做
- [ ] garak 升级到 v0.18.0 前冻结旧基线;需要可比性的流水线显式激活旧探针,新的 intent 维度报告单独建基线
- [ ] MLflow 托管服务:升级到包含 #28388/#28409 的版本;Databricks secret 缺凭据的会开始报错,上线前先扫一遍存量 secret
- [ ] Kubeflow Hub 客户端:适配 struct custom property 在 GET 时返回 base64(#3499)
- [ ] Training Operator V1 用户:按 2027-06-04 EOL 制定迁移到 TrainJob 的计划
