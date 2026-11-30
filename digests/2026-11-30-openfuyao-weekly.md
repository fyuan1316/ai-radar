# OpenFuyao 周报 2026-11-30

窗口:2026-11-23 -> 2026-11-30(7 天;11-23 晚间合入、上期未收录的 hermes-router !110/!111/!112/!115 和 InferNex !290 计入本期)

> 取数说明:全部用 `git clone --bare --filter=blob:none` 本地读 `git log --since=2026-11-23`。仓库清单用 GitCode 组织首页(显示 128 个仓,页面只展示其中一部分)交叉核对,新补扫 `ofep`、`sig-numa-affinity`、`ubs-openstack-enable`、`log-parser`、`marketplace-service`、`tc`、`community` 七个仓。mind-cluster 与 openFuyao 昇腾侧 10 仓的逐 commit 细节已由 compute-ascend-watch 11-24~11-30 日报覆盖,本期只摘对标视角相关的部分。

## 摘要(3 条以内)
- **hermes-router 从「KV 感知打分」扩展到「容量与会话治理」**。本周合入四件:长短请求分桶,短池满时溢出到长池,并用 P2C 选点;按 endpoint 计算「未缓存 token 数」作为分桶依据,也就是扣掉该 endpoint 的 KV 命中之后剩下要 prefill 的长度;会话亲和 filter,提供服务端绑定表和无状态 token 两种模式;kv-conductor 全局索引作为 `kvCacheAware.backend: cache-indexer-enhancement` 正式进入 chart(默认值仍是旧 cache-indexer)。整体仍以 GIE EPP 插件为底座,与 llm-d 同路。按「未缓存 token」而不是原始 prompt 长度分桶,是上游还没有的做法。
- **新仓 `equivalent-compute-unit`(ECU)出了 v1.0 框架**,内容是按 SLO 反推推理资源形态的 operator。用户提交 `InferenceServiceRequest`,写明模型 digest、TTFT/TPOT P50、峰值 RPS 和 token 分桶占比;controller 从管理员发布的离线压测矩阵 `Profile` 里选出满足 SLO 的 Prefill/Decode 形态(副本数、TP、PP、DP),再用 Helm 部署 InferNex。KServe/OAI 没有对等能力;它对标的是 NVIDIA AIConfigurator / Dynamo Planner 这类 SLO 驱动的 PD 配比工具,但做成了 K8s 原生 CR。
- **v26.12 发版准备已在代码侧可见**:BKE 安装器把默认组件从 K8s v1.34.3 升到 **v1.37.1**,etcd 升到 3.7.2,containerd 升到 2.3.6,并新增 26.12 组件模板(calico v3.33.0 等)。昇腾侧本周补齐了 DRA 设备健康上报(对接 K8s DRA `WatchHealthStatus`)和 vNPU 软切分在线/离线优先级抢占。官方 CSDN 本窗口仍无发版公告,只有一篇 SandboxSched 技术讲堂和两篇合作方稿件。

## 新功能 / 能力

- [hermes-router:长短请求分桶 + 溢出 + P2C !112](https://gitcode.com/openFuyao/hermes-router/commit/a2bdc08e8dc9314ea7252c0f27b7ad6166fea244)(11-23)+ [未缓存 token 成本 !111](https://gitcode.com/openFuyao/hermes-router/commit/04479be4d01b60fdfa2d8e53cd0b92f791ae3fd1)(11-23)+ [固定成本在途账本 !110](https://gitcode.com/openFuyao/hermes-router/commit/c3e998feee0e04a141bb00bbcbb6bf32adaa0481)+ [到达 maxConcurrent 即判过载 !120](https://gitcode.com/openFuyao/hermes-router/commit/63532fb79736c35eaca9762e7003ddeb49574447)(11-30):新 profile `length-bucket`。通过 Pod label(示例为 `openfuyao.com/request-bucket=short|long`)把后端分成短池和长池,两个池各自配置**单 Pod** 的 `maxConcurrent`(README 给出的 vLLM 取法是 `max_num_seqs × DP`,不乘 TP)。`request-cost` producer 对每个候选 endpoint 计算 `uncachedTokens`(输入 token 数减去该 endpoint 的 KV 命中)。只要有一个短池候选满足 `uncachedTokens <= shortLimit`(示例 2048),请求就归为短请求,候选顺序依次是:就绪的短池 → 就绪的长池(正常溢出)→ 过载的短池(软兜底);长请求**永远不进短池**。最终候选集内用 `load-scorer`(Requests、Tokens 两项归一化)加 `p2c-picker` 选点。!120 把「Requests ≥ maxConcurrent」判为过载,修复了满载的短池不触发溢出的问题。
  - 对比:与 GIE/llm-d 的思路是**同一条路的变体**。llm-d 的 PD 分离同样会按「未命中前缀长度」决定是否走 prefill;hermes-router 把同一个信号用在聚合部署的**池分流**上,也就是让同一个长 prompt 在已有缓存的 endpoint 上算作「短请求」。上游 GIE 目前没有按长度分池的内置插件。另需注意:在途计数是路由器本地账本,README 明确写了它「不是后端队列的精确值」,多副本 EPP 下各副本互相看不到。
  - 启示:我们的推理网关如果做长短请求隔离(防止长 prompt 拖高短请求 TTFT),分类依据应该用「该候选上真正需要 prefill 的 token 数」,而不是原始 prompt 长度,否则 agent 多轮场景会被大量误判为长请求。「单 Pod 并发上限 = max_num_seqs × DP」这条容量换算可以直接写进我们的部署默认值。

- [hermes-router:session-affinity 路由 !115](https://gitcode.com/openFuyao/hermes-router/commit/a78ba00945d18cc49e280f4f5bb8bc2129ba56d6)(11-23,+1642 行):上期 session-foundation 的落地版本。`session-affinity-filter` 在候选 endpoint 内做硬亲和,支持两种模式。一是 `session_id`:按 `x-session-id` 查进程内绑定表(idleTTL 300s),**要求 EPP 单副本**。二是 `encoded_endpoint_header`:无服务端状态,响应头 `x-session-token` 回写所选 endpoint 的 base64 编码(默认用 podName,也可以换成某个 label 值),客户端下一轮带回。绑定目标不可用时,只有通过 `CanRebind` 保守判定的「自包含生成请求」(字段白名单 + tool-call 配对校验)才允许改绑,其余 fail-closed。只作用于 `/v1/completions` 和 `/v1/chat/completions`。
  - 对比:llm-d 以前缀命中**隐式**实现会话粘性,这里是**显式**绑定加「能不能安全改绑」的语义判定,思路更接近有状态 API(Responses API / 带后端状态引用的 agent 会话)的需求。token 模式只是 base64,没有签名,客户端可以自行指定候选内的任意 endpoint。它只做候选内过滤,不会越过其他 filter,但不能把它当成隔离手段。
  - 启示:我们支持有状态推理会话(服务端存历史、工具调用中间态)时,网关层需要「绑定不可用时能否改绑」的判定,不能简单退回负载均衡。「无状态 token 回写」可以绕开 EPP 多副本共享状态的问题,但我们实现时应加 HMAC 签名。

- [equivalent-compute-unit(ECU)v1.0 框架 + 资源推荐模块 !1](https://gitcode.com/openFuyao/equivalent-compute-unit/commit/25666bcf1e221fb9449b031c5956a1976a8214f9)(11-26,11-18 建仓后首个功能 MR):kubebuilder operator,API 组为 `inference.openfuyao.org/v1alpha1`。
  - `InferenceServiceRequest`(namespace 级)由用户填写:模型 ID、revision、**digest**,SLO(`ttftP50Ms`、`tpotP50Ms`、`requestSuccessRateMin`),需求(`peakRps`,以及按输入/输出 token 和 `shareBps` 占比描述的请求分桶),拓扑偏好(Off/SameRack/SameZone,属于软偏好)。status 依次经过 `Accepted/NeedsInput` → `Pending/Recommending/Deploying/Ready/Failed`,推荐结果给出 Prefill/Decode 两组 `ResourceShape{device, replicas, tp, pp, dataLocal}`。
  - `Profile`(集群级,**只应由可信管理员发布**,因为其中的 values 会直接传给 Helm)以 `modelDigest + connectorDigest + sloVersion` 为键,存放离线压测矩阵:多个候选 PD 形态,每个形态在每个 token 桶下的 `safeRps`、TTFT/TPOT P50、`availabilityLower95`,可选 `costPerHour`,以及 InferNex chart 引用和 values。
  - 求解器注释写的是「oFEP-0078 优先级有序模板优化器」,先 best-fit,再回退到 backtracking。部署走 Helm 安装 InferNex;候选失败时记入 `excludedCandidateIds`(重启后保留),然后换下一个候选。oFEP-0078 正文在 `openFuyao/ofep` 主干上尚未找到。
  - 对比:**KServe/OAI 没有这一层**,用户需要自己决定 PD 副本数和 TP 大小。对标对象是 NVIDIA AIConfigurator(离线压测出 PD 配比)和 Dynamo Planner(在线按 SLO 调 PD 比例)。ECU 选的是「离线矩阵 + 声明式 CR + 一次性推荐部署」,目前不含在线再平衡。名字里的「等效算力单元」目前只体现为跨形态的容量矩阵,还没看到跨芯片的算力换算。
  - 启示:这是「从 SLO 到资源」的产品化入口,和我们 PM 视角最相关。可直接借鉴的设计有:用「模型 digest + 连接器 digest + SLO 版本」做压测矩阵的键,避免矩阵与实际部署脱节;用请求分桶占比描述负载形状;Profile 与 Request 分开,前者归管理员、后者归租户。我们若做「推理服务向导/容量规划」,可以先复用同样的 CR 形态,压测矩阵由我们的基准测试流水线产出。

- [npu-dra-plugin:DRA 设备健康上报 !56](https://gitcode.com/openFuyao/npu-dra-plugin/commit/4f20ad9bd8a6d248315d32f42fbd706c6e241713)(11-25,+2438 行):实现 kubelet DRA 插件的 `WatchHealthStatus`。按周期(默认 10s,可设 1~25s)调用 DCMI `dcmi_get_device_health`,向 kubelet 上报全量 `DeviceHealthReport`,每个周期都重发,以满足 kubelet 的 `HealthCheckTimeout` 租约。健康码 ≥ 阈值(默认 2)判为 Unhealthy;带滞回,连续 2 次判坏、连续 3 次判好;`manualIsolation` 用于手动下线坏卡;故障码**只写进 Message,不参与判定**。ResourceSlice 设备新增 `cardID` 属性。
  - 对比:**与上游同路**。这是 K8s DRA 设备健康状态(KEP-4680,设备健康写入 Pod status 的 `allocatedResourcesStatus`)的标准接入,NVIDIA 的 DRA driver 在做同一件事。「故障码不参与判定、只用芯片自身健康码」是降误报取舍,与上期 mind-cluster 的 DCMI 错误分类同一思路。
  - 启示:我们的 GPU DRA driver 如果还没实现 `WatchHealthStatus`,应排进计划,否则 Pod 无法从 status 看到所分配设备的故障。滞回参数(2 坏 3 好)、手动隔离清单、「探测失败报 Unknown 而不是 Unhealthy」这三点可以照搬。
  - 同期 [!58 软切分强制加载 vCANN-RT](https://gitcode.com/openFuyao/npu-dra-plugin/commit/d54baf0ae90ce3b3f8a7fce9fdbe505e606ff417):CDI edits 生成并挂载 `/etc/ld.so.preload`,强制加载劫持库 `libvruntime.so`。代码注释写明,不加载该库时配额会静默失效;并且该挂载**会覆盖镜像自带的 `/etc/ld.so.preload`**。属昇腾专用。软切分由此在 DRA 路径上回到「容器内劫持库」路线,与 HAMi-core 同类,和上期 mind-cluster 的 enpu-manager 节点守护进程路线并存。

- [vNPU:软切分在线/离线优先级抢占 !99](https://gitcode.com/openFuyao/vNPU/commit/21a52631996530ae84da9ca97eb469d9cab436f3)(11-25)+ [纳管 A5 !97](https://gitcode.com/openFuyao/vNPU/commit/4414d35e61e85fc8eb501b68e70b8ba04b4816e0)(11-24):新增 Pod 注解 `huawei.com/vnpu-priority: "0"|"1"`。高优先级 vNPU 在调度侧不占算力配额、跳过 cores 校验,运行时固定为 best-effort。流量峰值时,它抢占同卡**所有**低优先级 vNPU 的 AICore 时间片(包括 fixed-share 的保底配额),最高可用到整卡 100%;vCANN 侧有防饿死兜底。xpu-exporter 新增 `xpu_vnpu_priority` 指标。A5 纳管方面,A5(Ascend950)不支持硬切分,hard 模式会被强制降为 soft。
  - 对比:语义上对应 HAMi 的 `nvidia.com/priority`(高优先级任务压制同卡低优先级任务),以及 NVIDIA MPS 的 active thread percentage 动态调整,属于**同类路线**。区别在于这里打通了调度器、device-plugin、运行时三层,并且明确允许跨优先级超卖。
  - 启示:「在线推理 + 离线批处理」共卡是我们 GPU 共享产品的核心场景。这里的产品语义可以直接对齐:高优先级不计配额、低优先级的保底配额也可以被抢占、有防饿死兜底、提供优先级指标。区分昇腾专用与通用:实现(vCANN)是昇腾专用,产品语义是通用的。

- [cluster-api-provider-bke !533:支持 26.12 组件 + cgroup 兼容](https://gitcode.com/openFuyao/cluster-api-provider-bke/commit/9eb985f7563a1abb390567db0e72d0b463c55066)(11-30)+ [bke-manifests !194:26.12 组件模板](https://gitcode.com/openFuyao/bke-manifests/commit/b37d28f658d401c95bc839d072fe6994dfc81b05)(11-30):默认版本 kubernetes `v1.34.3-of.1 → v1.37.1-of.1`,etcd `3.6.7 → 3.7.2-of.1`,containerd `2.1.1 → 2.3.6-of.1`;新增 calico v3.33.0、coredns v1.14.7、kube-proxy v1.37.1 模板。kubelet 按节点实际 cgroup 文件系统设置 `failCgroupV1`:K8s 1.31+ 上 cgroup2fs 设为 true,tmpfs 设为 false;检测失败则直接中止安装。
  - 对比:跨越三个 K8s 小版本,v26.12 LTS 会直接以 1.37 为底座。OpenShift 的节奏通常落后上游 1~2 个小版本,所以 openFuyao 26.12 在 K8s 版本上会领先同期 OCP。这意味着 DRA 等 1.3x 新 GA 特性(如 DRA 设备健康、分区设备)在 openFuyao 上可以默认开启。
  - 启示:我们对外兼容矩阵里要加入「K8s 1.37 + containerd 2.3」组合。在 openFuyao 客户环境中部署我们的组件时,cgroup v1 节点会被 kubelet 直接拒绝启动(1.35+ 起 `failCgroupV1` 默认 true),需要提前确认客户节点的 cgroup 模式。

## AI 推理栈(InferNex / hermes-router / eagle-eye / ECU)
- **kv-conductor 进入 chart**:[hermes-router !118](https://gitcode.com/openFuyao/hermes-router/commit/c10588309f4185c766c0c3650e32d59fa4858e0c)(11-26)在 `kv-cache-aware` profile 下新增 `kvCacheAware.backend: cache-indexer | cache-indexer-enhancement`。选 enhancement 时,chart 渲染上期的整条链路:`kv-conductor-producer`、聚合/PD 两个 scorer、`kv-conductor-dp-rank-header`;选旧 backend 时仍必须填 `cacheIndexer.address`。默认值没变,说明 kv-conductor 在 26.12 中大概率是可选增强,而不是默认路径。[InferNex !290](https://gitcode.com/openFuyao/InferNex/commit/4bd46e19d2c2d0c34a9fd68a09f688595c915b2a)(11-23)在 proxy-server 中把 EPP 写入的 dp-rank 头转发给 prefill 引擎,把上期的 DP rank 钉选补成闭环。[!116](https://gitcode.com/openFuyao/hermes-router/commit/6673df6a3bfb1f92dea4a1974dad5d3fe3139d74) 把 pd/decode/auto 三个 kvaware scorer 的 Category 改为 `Affinity`,以符合 GIE 的 scorer 分类契约。
- [eagle-eye !47](https://gitcode.com/openFuyao/eagle-eye/commit/7a599fddda9145b039f205615954e5677b3e7357)(11-30):tracing 补丁适配 **vLLM-Ascend 0.30.0**,并改进 prefill/decode 阶段识别(调整 scheduler、kv_cache_manager 补丁)。eagle-eye 的可观测性靠 monkey-patch 引擎内部实现,每次 vLLM-Ascend 升级都要跟进,这是它相对 vLLM 原生 OTel tracing 的维护代价。
- [InferNex !279 infernex-deploy skill 支持规格](https://gitcode.com/openFuyao/InferNex/commit/87932c52fe4050cbfd747d24e873f477c99b8eed)(11-25):给「用 Agent 部署 InferNex」的 skill 写明支持的 chart 版本、硬件、模型矩阵、默认值和预检清单。与 ECU 合在一起看,OpenFuyao 在推「自然语言/SLO → 推理部署」这条入口。
- [elastic-scaler !79](https://gitcode.com/openFuyao/elastic-scaler/commit/3be21f337be74df50099745f3ac51aa2ee93b45d):chart 默认镜像域名改为 `cr.openfuyao.cn`,没有功能变化。`cache-indexer`、`weight-dispatcher` 本窗口零提交。

## 昇腾资源管理(NPU Operator / MindCluster / DRA)
> 以下均为昇腾专用;mind-cluster 的逐 commit 细节见 compute-ascend-watch 11-24~11-30 日报。

- DRA 健康上报、软切分 ld.so.preload、vNPU 优先级抢占与 A5 纳管,见上一节。vNPU 有一个升级顺序的坑(11-25 日报推断):新 device-plugin 写出 10 字段的 annotation,旧版 volcano-xpu-plugin 要求严格 9 字段,所以**必须先升级调度插件,再升级 device-plugin**。
- [mind-cluster:npu-exporter `npu_chip_info_health_status` 新增 `status` label(Healthy/Warning/Alarm/Critical)](https://gitcode.com/Ascend/mind-cluster/commit/4478aca94015334b362172cdbee5962abbdfed84)(11-27):健康码从二值改为四档。这是**已有指标的 label schema 变更**,按 label 集精确匹配的面板和录制规则会受影响。
- [mind-cluster:ascend-device-plugin 重复设备检测支持 CRI-O](https://gitcode.com/Ascend/mind-cluster/commit/3491c063e506498f57ebb17df2116795c90f2bdd)(11-27):昇腾 device-plugin 首次走标准 CRI v1 读取容器 env。这对 OpenShift(CRI-O)上跑昇腾是前置条件,值得记一笔。
- mind-cluster 其余改动:device-plugin 删除「优雅容错」配置面(11-24)、`faultCode.json` 新增 19 条分级(11-29)、infer-operator 校验前移到 CRD 并补 Event 上报(11-25 / 11-27)、rdma-shared-dev-plugin 的 NAD 拆出并按 Multus 能力条件渲染(11-28)。11-29~30 只有文档修正。tag 仍为 `v26.3.0-beta.2`。
- `npu-operator`、`npu-container-toolkit`、`npu-feature-discovery`、`kae-operator`、`npu-driver-installer`、`npu-node-provision`、`ub-network-bandwidth-operator` 零提交;`ub-network-device-plugin` 只有 11-23 一次 otel 的 CVE 升级。

## 调度 & 集群(Agent 沙箱 / 集群生命周期)
- [SandboxSched](https://gitcode.com/openFuyao/SandboxSched)(本窗口 61 个提交,含 merge):
  - [!178 北向组件由 `e2b-face` 改名为 `flux-sandbox-face`](https://gitcode.com/openFuyao/SandboxSched/commit/1a06373b586782eafaeda5da7a5775e8ef45c313)(11-24)。与 11-30 CSDN 技术讲堂的描述一致:SandboxSched 定位为 **OpenSandbox 的 `flux` runtime 后端**,调用链是 OpenSandbox Server → FluxSandbox Controller → Scheduler → Agent Pod,E2B 降为默认的底层运行时(microVM)之一。上期写的「北向直接兼容 E2B SDK」需要修正:E2B 兼容 API 仍然保留,但官方主推的北向入口是 OpenSandbox SDK/REST。
  - [!189 / !209 对接 cube 与 AgentENV 运行时](https://gitcode.com/openFuyao/SandboxSched/commit/891f67c0f1edaa0fc5db04c07737e81e9865ab97)(11-26 / 11-28,代码量小,主要是运行时注册和测试),[sig-agent-sandbox !27](https://gitcode.com/openFuyao/sig-agent-sandbox/commit/ab76c00bf9c5e927542f0afde4bdcd886a7d122b) 补上 Kata 运行时接入文档,与 CSDN 文中「E2B/Kata/agentENV/CubeSandbox 多运行时」的路线图对应。
  - [!183 镜像预热 + 任务镜像亲和](https://gitcode.com/openFuyao/SandboxSched/commit/95a7d4819d8e4515b005e59638c038087045ab31)(11-26,提交标题带 `meituan` 前缀,看起来是客户需求驱动):ARM 镜像库存服务,按 SuperPod 分块下发预热任务(新增 `image-warm-node` DaemonSet),预热模式分 off/readonly/execute 三档;Harbor 来源的任务镜像改为**硬亲和**,普通请求镜像保持软亲和,并由独立开关控制。
  - [!208 watcher 在 Agent Pod 状态无法确认时绝不清理沙箱](https://gitcode.com/openFuyao/SandboxSched/commit/0382e42d57fb33f7e3fa09822b00daa049cd6f40)(11-28):修复前,apiserver 超时被当作「Pod 不存在」,孤儿宽限期一过就会**误删存活沙箱**;现在只有 NotFound、UID 不匹配或 Pod 正在终止才允许清理,状态未知时 30s 后重新入队。另有 [!181 按 Pod UID 隔离槽位容量](https://gitcode.com/openFuyao/SandboxSched/commit/905a4d5a0fea58ec34711fe7095ef136e80dc567)、HA 与平滑升级 e2e 用例 18 条。
  - 对比/启示:上游 kubernetes-sigs/agent-sandbox 走 CRD,OpenSandbox 走「统一 SDK + 可插拔 runtime」,SandboxSched 选择挂在后者下面做调度后端。「状态不可确认就不删」是所有二级调度器(在 kube-scheduler 之外自管槽位)都必须坚持的不变量,我们做沙箱或推理实例回收时应写进设计评审清单。
- [agent-sched-nex(ASN)](https://gitcode.com/openFuyao/agent-sched-nex)(35 个提交):[!39 ACP/A2A 双协议,拆分正式控制服务](https://gitcode.com/openFuyao/agent-sched-nex/commit/9cc2191bfd392b18ab2a456c4ca5561e7ebaaf40)(11-24),Gateway 和 Harness 同时暴露 **ACP v1(Zed 的 Agent Client Protocol)** 与 A2A,两者共用执行、日志、账本和清理边界;[!41 支持 Zed 远程 ACP 会话接入](https://gitcode.com/openFuyao/agent-sched-nex/commit/0b70cacd3d0ce45329152a9b04c468adc3f8b883);[!43](https://gitcode.com/openFuyao/agent-sched-nex/commit/c79af64f0d1236a4a3a7ac1d7b69bd065e1e9913) / [!45](https://gitcode.com/openFuyao/agent-sched-nex/commit/ce09df1728e34d1112264334040759f59f0a208b) 让 claude、dsh、opencode 三家 Harness 的审批模式都接通为 native(其中 claude 经 ACP `session/set_mode` 设置,设置失败就拒绝开工),TCK 增加审批 allow/reject 与 resume 用例;HarnessProfile 退役,改为「Harness 名 + imageDigest」绑定;平台 MCP 只保留 remote 形态。
  - 对比/启示:ASN 的北向从「仅 A2A」扩展为「ACP + A2A」,意味着 IDE(Zed)可以把远端集群里的托管 agent 当作本地 agent 使用。这和 OAI 的方向不在同一赛道,OAI 目前没有 agent 托管运行面。值得借鉴的是「审批能力按 Harness 声明 native/非 native,设置失败 fail-closed」,以及「MCP 只允许 remote」这两条安全收口。
- [cluster-api-provider-bke](https://gitcode.com/openFuyao/cluster-api-provider-bke):除 26.12 组件外,还有 loki-stack addon 默认参数(!518)、无 owner Cluster 时清理孤儿 BKECluster(!536)。[sig-installation](https://gitcode.com/openFuyao/sig-installation) 补了状态机 phase 2/3 的重试策略文档。
- [ubs-k8s-enable](https://gitcode.com/openFuyao/ubs-k8s-enable):[superpod-exporter 改用官方 UBS Engine Go SDK](https://gitcode.com/openFuyao/ubs-k8s-enable/commit/6f5f5f5c74d9d90aabd75b9311679862200a3665);[共享内存 attach 只按 UID 校验 Pod 访问,不再查 apiserver](https://gitcode.com/openFuyao/ubs-k8s-enable/commit/6c1139cba4c7f8850fba09581f4584595116278d)。属 UB 专用。
- `volcano-ext` 零提交;`sig-numa-affinity` 只有文档质检;`log-parser`(首次纳入)新增 [日志分析 skill](https://gitcode.com/openFuyao/log-parser/commit/e650b513e77364b43f3ad483cab9ee9aff1a69ca) 和窗口化日志压缩 RFC,属运维工具,与本 task 关注面关系不大。

## 官方动态
- **本窗口无版本发布,也无社区运作报告**。CSDN 最新版本公告仍是 v26.09。代码侧的 26.12 组件升级(见上)说明 v26.12 已进入集成阶段;各仓 tag 仍停在 `v26.9.0`。
- 11-30 [技术讲堂:SandboxSched 沙箱调度引擎](https://blog.csdn.net/openFuyao/article/details/171652155),技术要点:作为 OpenSandbox 的 flux runtime 后端;四个组件 controller/scheduler/watcher/agent;运行时为 E2B(默认,microVM,支持 pause/resume/snapshot)和 containerd(不支持快照);容量用 SandboxGroup CRD 声明,由 controller 切成 SubSandboxGroup 分片(例如 agentPodMax 200 × 每 Pod 5 个沙箱 = 1000 个沙箱);CPU 1:4 超卖时单节点可放 48 个 Agent Pod(不超卖时 13 个);快照预热在 Controller 内完成。文中路线图(尚未交付):吞吐提升到 5000 沙箱/s 以上,支持 Kata/agentENV/CubeSandbox。
- 合作方稿件(抓取返回 521,只列标题):[华鲲振宇基于 openFuyao 容器底座落地司法智能体一体化方案](https://blog.csdn.net/openFuyao/article/details/171651947)、[openFuyao 亮相 CEIC2026](https://blog.csdn.net/openFuyao/article/details/171649702)。下游发行/方案商名单继续变长(上期 4 家 + 本期华鲲振宇)。
- 官网 www.openfuyao.cn 新闻/博客/活动三个板块仍显示「暂无内容」。

## 跟我们产品的对比
- **同一路线(应对齐)**:
  - DRA 设备健康上报(KEP-4680):上游标准能力,昇腾已落地,我们的 GPU DRA driver 应跟上。
  - 推理网关继续以 GIE EPP 插件为底座;会话亲和、长度分桶、KV 感知都以插件组合成 profile。
  - 软切分优先级抢占:与 HAMi 和 MPS 的产品语义一致。
- **OpenFuyao 独有 / 分叉(可借鉴的通用部分)**:
  - **SLO → PD 资源形态的声明式推荐(ECU)**:KServe/OAI 没有对等能力,是本周最值得关注的新方向。
  - **按「未缓存 token」做长短池分流**,以及**显式会话绑定 + 安全改绑判定**。
  - Agent 运行面支持 ACP + A2A 双北向、多 Harness 原生审批;沙箱调度挂到 OpenSandbox 生态。
  - 平台底座直接上 K8s 1.37,版本节奏比 OCP 激进。
- **昇腾/UB 专用(记录,不照抄)**:vCANN-RT ld.so.preload 注入(并且会覆盖镜像自带文件)、A5 不支持硬切分、DCMI 健康四档、UB 共享内存、superpod-exporter。
- **我们该补的**:
  1. GPU DRA driver 实现 `WatchHealthStatus`(滞回 + 手动隔离 + 探测失败报 Unknown)。
  2. 评估「推理服务 SLO 向导」:Profile(压测矩阵,管理员维护)+ Request(租户填 SLO)双 CR,输出 PD 副本数和 TP/PP/DP。
  3. 推理网关的长短请求隔离改用「每个候选上的未缓存 token 数」作为分类依据;有状态会话路由要定义改绑规则。
  4. 兼容矩阵加入 K8s 1.37 + containerd 2.3,并准备 cgroup v1 节点的告警与文档。

## 值得跟进
- [ ] 读 ECU 的 `internal/optimizer/template/solver.go` 和 `internal/benchmark/benchmark.go`,搞清「满足 SLO」的判定口径(按桶加权的 safeRps 与峰值 RPS 怎么比、availabilityLower95 怎么用)。在 ofep 仓或 MR 列表里找 oFEP-0078 正文。
- [ ] 对照 NVIDIA AIConfigurator / Dynamo Planner,评估我们做「SLO → PD 配比」时选离线矩阵还是在线规划。
- [ ] 读 hermes-router `filter/bucket/plugin.go` 的溢出逻辑和 `requestcost`,评估移植到我们网关的改造量;关注它在多副本 EPP 下怎么处理本地在途账本。
- [ ] 跟踪 hermes-router session-affinity 的 token 模式是否补签名。
- [ ] 在 1.3x 集群上验证我们的 GPU DRA driver 能否接入 `WatchHealthStatus`(kubelet 侧需要哪个 feature gate、什么时候 GA)。
- [ ] 盯 CSDN 上 v26.12 发版公告,预计 12 月下旬;发版后核对 kv-conductor 是否仍为可选项,以及 ECU 是否随版本发布。
- [ ] 上期遗留:kv-conductor 服务端本体所在的仓仍未确认。

## 原始材料

<details>
<summary>本次扫描清单(2026-11-23 -> 2026-11-30)</summary>

取数方式:`git clone --bare --filter=blob:none` 后本地执行 `git log --since=2026-11-23`;组织清单来自 https://gitcode.com/openFuyao 首页(显示 128 个仓,只展示部分),新补扫 ofep / sig-numa-affinity / ubs-openstack-enable / log-parser / marketplace-service / tc / community。

有信息量:
- https://gitcode.com/openFuyao/hermes-router(12 个提交,含 bot merge)
  - 11-23 !115 522678c session-affinity-filter(session_id / encoded_endpoint_header)
  - 11-23 !110 c3e998f 固定成本在途账本;!111 c1d2038 request-cost(uncachedTokens);!112 ee57490 length-bucket + load-scorer + p2c-picker
  - 11-25 !116 6673df6 kvaware scorer Category → Affinity
  - 11-26 !118 f421f07 kv-cache-aware profile 新增 cache-indexer-enhancement backend
  - 11-27 !120 9b723ed 到达 maxConcurrent 即判过载(#70)
- https://gitcode.com/openFuyao/InferNex:11-23 !290 proxy-server 转发 dp-rank 头;11-25 !279 infernex-deploy skill 规格
- https://gitcode.com/openFuyao/eagle-eye:11-30 !47 vLLM-Ascend 0.30.0 兼容
- https://gitcode.com/openFuyao/elastic-scaler:11-30 !79 镜像域名
- https://gitcode.com/openFuyao/sig-ai-inference:!232 eagle-eye 文档结构 / InferNex 健康检查英文版;!233 InferNex 端口与安装后检查
- https://gitcode.com/openFuyao/equivalent-compute-unit:11-23~26 共 10 个提交,11-26 !1 25666bc ECU v1.0 框架 + 资源推荐
- https://gitcode.com/openFuyao/npu-dra-plugin:11-25 !56 dc00ce2 WatchHealthStatus;!58 8347399 软切分 ld.so.preload
- https://gitcode.com/openFuyao/vNPU:11-24 !97 404f8b4 A5;11-25 !99 63935ae vnpu-priority
- https://gitcode.com/Ascend/mind-cluster(11-23 起 96 个提交,含 merge;HEAD eb85a379 11-30 文档;tag v26.3.0-beta.2)
  - 见 compute-ascend-watch 2026-11-24 / 25 / 27 / 28 / 29 / 30 日报
- https://gitcode.com/openFuyao/SandboxSched(61 个提交)
  - 11-24 !178 e2b → flux-sandbox 改名;!171/!172 sandboxlet 清理宽限可配置
  - 11-25 !181 槽位容量按 Pod UID 隔离;!182 HA / 平滑升级用例
  - 11-26 !183 镜像预热 + 任务镜像亲和;!188 删除路径清理 E2B pause 快照;!189 cube/AgentENV
  - 11-28 !208 watcher 状态未知不清理;!209 cube/AgentENV 测试;11-30 !210 e2e
- https://gitcode.com/openFuyao/sig-agent-sandbox:!22 混合架构调度说明、!23/!26 可观测指标、!24/!28 镜像亲和、!27 Kata 运行时接入、!29 resource 说明
- https://gitcode.com/openFuyao/agent-sched-nex(35 个提交):!39 ACP/A2A 双协议;!40 DSH 审批与运行恢复;!41 Zed 远程 ACP;!42 资源上限编译修复;!43 harness 装配与准入事实 + TCK;!45 Harness 运行时与 dsh 审批;!46 workspace 文件浏览
- https://gitcode.com/openFuyao/cluster-api-provider-bke:!518 loki-stack addon;!535 etcd group;!536 孤儿 BKECluster;!537 镜像域名大小写;!533 26.12 组件 + cgroup
- https://gitcode.com/openFuyao/bke-manifests:!190 自管理 overlay 精简;!194 26.12 组件模板
- https://gitcode.com/openFuyao/sig-installation:!279 loki-stack 指南;!280 KubeOS 升级;!286/!288 状态机文档;!287 FAQ 16-18
- https://gitcode.com/openFuyao/ubs-k8s-enable:!102 cgroupv2 设计文档;!108 superpod-exporter UBS SDK;!109 attach 按 UID 校验;!112 文档
- https://gitcode.com/openFuyao/openfuyao-powers:!109 test-report-reviewer skill
- https://gitcode.com/openFuyao/log-parser(首次纳入):日志分析 skill、logcompress / piplup RFC 与修复
- https://gitcode.com/openFuyao/docs:!1513、!1519 文档修正
- https://gitcode.com/openFuyao/sig-orchestration-engine:!164 KubeVirt MemoryDump 说明
- https://gitcode.com/openFuyao/sig-numa-affinity:11-25 文档质检
- https://gitcode.com/openFuyao/ubs-openstack-enable:仅 Dockerfile 更新
- https://gitcode.com/openFuyao/ub-network-device-plugin:11-23 !65 otel CVE

官方源:
- https://blog.csdn.net/openFuyao:11-30 171652155 SandboxSched 技术讲堂;171651947 华鲲振宇、171649702 CEIC2026(返回 521,日期未确认);无发版、无运作报告;列表第 2 页未翻
- https://www.openfuyao.cn/zh/:新闻/博客/活动「暂无内容」

本窗口零提交:cache-indexer(11-20)、weight-dispatcher、npu-operator、npu-container-toolkit、npu-feature-discovery、kae-operator、volcano-ext、npu-driver-installer、npu-node-provision、ub-network-bandwidth-operator、ofep(11-19)、community(11-18)、marketplace-service、tc

tag:openFuyao 各仓最大 tag 仍为 v26.9.0;mind-cluster v26.3.0-beta.2。
</details>
