# OpenFuyao 周报 2026-12-28

窗口:2026-12-21 -> 2026-12-28(7 天)

## 摘要(3 条以内)
- **v26.12 LTS 进入 RC 发布前阶段**：官方运作报告披露 RC 已供体验验证，覆盖 Agent 沙箱调度、不可变 OS、NPU 950 软切分、AI 推理和超大规模集群，正式版计划 12 月 30 日发布。来源：https://www.openfuyao.cn/zh/monthly-bulletins/monthly/20261222
- **MindCluster 把 DPU 纳入 DRA 的通用设备路径**：新增通用设备接口、CDI spec 管理和 kubelet checkpoint 持久化，准备为 DPU 设备分配提供跨设备族的基础设施。相比 KServe/Kueue 的通用调度抽象，这是同一条“资源声明化”路线，但实现仍绑定 Ascend/DPU 设备插件。来源：https://gitcode.com/ascend/mind-cluster/-/commit/6475a8e84f47c46f3640f240ef9fe5de175b78c4
- **推理栈继续沿 PD/KV-aware 方向演进**：InferNex 新增 DeepSeek-V4.1-Flash-1017-w8a8 PD reference config、默认 vLLM-Ascend v0.30.0，并把 Mooncake store 默认切到 P2PHANDSHAKE；Hermes Router 升级 KV cache aware plugins v2。来源：https://gitcode.com/openFuyao/InferNex/-/commit/6f43338b1771cbf3b0b7896f4969beb350bf4220

## 新功能 / 能力
- [DPU DRA 通用设备基础设施](https://gitcode.com/ascend/mind-cluster/-/commit/6475a8e84f47c46f3640f240ef9fe5de175b78c4) — 新增 `Device`/`Discovery`/`DeviceMgr` 等通用接口，将 ResourceSlice 构建、Prepare/Unprepare 和资源刷新从具体设备族抽出；同时接入 CDI spec 写删和带校验的 claim checkpoint。
  - 启示:这是可复用的“设备适配器 + DRA 生命周期 + CDI 注入 + claim 恢复”分层，方向上与 Kubernetes DRA/Kueue 的资源声明化一致；我们可把 GPU/NPU/DPU 的 Prepare/Unprepare 与重启恢复统一到同一适配器契约，避免各厂商各自实现状态持久化。
- [NPU+DPU 混合调度](https://gitcode.com/ascend/mind-cluster/-/commit/939bf83b88b6221a2736f60fe2b4c858a67bb2d2) — 在 Volcano 扩展中支持按资源分别建拓扑视图、联合 fit/score、DPU 与 NPU 绑定，以及绑定失败的跨资源回滚和恢复；阶段 1-3 分别见 [请求解析](https://gitcode.com/ascend/mind-cluster/-/commit/59e12697c6cde538715b98445951086fb2ba8b3e)、[拓扑重构](https://gitcode.com/ascend/mind-cluster/-/commit/9973b1af0064b869d895667fb3787cbd0abd0200)、[选卡记账](https://gitcode.com/ascend/mind-cluster/-/commit/41ddc75b1093c872ec7bdfafd651800b31b38cbf)。随后同日出现[回退提交](https://gitcode.com/ascend/mind-cluster/-/commit/debeed83801ea2d176a98af545953b4444a90c93)，因此只能视为实验性阶段代码，不能当作稳定能力。
  - 启示:相比 Kueue 主要做队列、配额和 admission，OpenFuyao 继续在 Volcano plugin 内做硬件拓扑和跨资源绑定；通用产品应将“队列准入”和“硬件 placement/binding”分开，但需要一个可回滚的多资源 allocation transaction。
- [新代际 RankTable](https://gitcode.com/ascend/mind-cluster/-/commit/0cd871d71c840546e4b8f7463ea924d04ce4e700) — 新增 RankTable 生成器和 Ascend960 PoD/Server 的 PG、UB/UBOE、RoCE 分层规则，按互联类型生成多级通信地址表。
  - 启示:这是昇腾通信拓扑专用能力，不应直接复制到通用 API；可借鉴的是把 accelerator topology 作为可插拔的分层模型，供分布式训练调度和 runtime 生成通信配置共同消费。
- [preset vNPU 库存异常修复](https://gitcode.com/ascend/mind-cluster/-/commit/dda92b8763ab38ba91e693cb39cf0cea4f53aaaf) — 对不支持 vNPU、库存快照撕裂和有效切片部分可解析等情况分别处理，不再因单卡库存异常静默摘除整卡。
  - 启示:资源发布应区分“硬件不支持”“暂时不可读”和“部分可恢复”，对 DRA ResourceSlice 做降级时要保留可用设备并给出可观测状态，而不是把整卡从库存中隐藏。
- [OFEP / Agent 平台工程化](https://gitcode.com/openFuyao/agent-sched-nex/-/commit/526a09f38bcdfef69ad9db73976424f4e92778be) — AgentSchedNex 将输入终态、自到期、Harness workspace、MCP 能力上报和 runtime binding CR 化纳入同一轮改造；另有 [OFEP CLI 新仓库](https://gitcode.com/openFuyao/ofep-cli) 迁入提案流水线 CLI。
  - 启示:这不是 Kueue 的 batch queue 替代品，而是 Agent 执行平台的生命周期、运行空间和治理层；通用产品可借鉴 workspace/PVC 声明化、能力如实上报和失败原因可诊断，但应与模型 serving API 解耦。

## AI 推理栈(InferNex / hermes-router / ...)
- [InferNex PD reference config](https://gitcode.com/openFuyao/InferNex/-/commit/6f43338b1771cbf3b0b7896f4969beb350bf4220) — 增加 DeepSeek-V4.1-Flash-1017-w8a8 的 PD 部署参考配置；同周 [同步 tokenizer 设置](https://gitcode.com/openFuyao/InferNex/-/commit/cfe975ad20fafe7b16fc0252821f2df62caeed2a)、[默认 vLLM-Ascend v0.30.0](https://gitcode.com/openFuyao/InferNex/-/commit/f640e8bf205cecf6aa488942eb7b258ec1eed809)。这与 vLLM/KServe 把 runtime 与 serving 配置组合的路线一致，但 OpenFuyao 更深地绑定 vLLM-Ascend 和 PD 拓扑。
- [Mooncake P2PHANDSHAKE 默认化](https://gitcode.com/openFuyao/InferNex/-/commit/7f27ad7a35b8918c8b182fab46a85569a13ebd27) — Helm 默认不再依赖 Redis 进行 store 握手，转向点对点发现/连接；通用价值在 KV cache store 的 discovery abstraction，昇腾相关的 runtime 参数仍是专用部分。
- [Hermes KV cache aware plugins v2](https://gitcode.com/openFuyao/hermes-router/-/commit/9b0e1391fb5e81fa454890144ca7b0719865d2da) — 路由模板和 profile 切换到 prefixcachev2/kv-aware v2，配套新增 aggregate/PD profile；[least-request picker](https://gitcode.com/openFuyao/hermes-router/-/commit/4b9b81db61e2dc0634b0123d86fa273c93f1892b) 则补充并发请求数信号。与 llm-d/KServe 的独立 router + runtime adapter 同路，分叉点是它把 prefix cache、PD 和昇腾部署 profile 绑定得更紧。

## 昇腾资源管理(NPU Operator / MindCluster / DRA)
- MindCluster 本周的重点不是新一代 NPU device-plugin，而是 DPU DRA 通用层、claim checkpoint/CDI 和混合资源调度；[新代际 RankTable](https://gitcode.com/ascend/mind-cluster/-/commit/0cd871d71c840546e4b8f7463ea924d04ce4e700) 是通信拓扑侧的新增能力。
- [npu-operator 修复 config.toml 只读升级问题](https://gitcode.com/openFuyao/npu-operator/-/commit/2d6f02d4730b79bee6752751a28b40d04a18b07a) — 通过 DaemonSet/values 补齐配置文件可写路径，属于升级可靠性修补，不是 DRA 模型变化。
  - 启示:驱动/运行时升级要把节点文件系统前置条件显式化，并把失败状态纳入可重试的声明式流程；这比在 operator 中假设宿主文件可写更适合企业集群。
- [DRA preset 模式修复](https://gitcode.com/ascend/mind-cluster/-/commit/dda92b8763ab38ba91e693cb39cf0cea4f53aaaf) 与 [DPU DRA 基础层](https://gitcode.com/ascend/mind-cluster/-/commit/6475a8e84f47c46f3640f240ef9fe5de175b78c4) 共同显示：OpenFuyao 正从“设备发现/分配”推进到“claim 生命周期和重启恢复”；另有 [节点重启 CDI 恢复](https://gitcode.com/ascend/mind-cluster/-/commit/1039fb83d0f7855da3b525793bee629ab8146a6b) 提交补齐恢复路径。

## 调度 & 集群(volcano-ext / 超大规模 / 在离线混部)
- [Volcano NPU+DPU 混合调度阶段 1-4](https://gitcode.com/ascend/mind-cluster/-/commit/939bf83b88b6221a2736f60fe2b4c858a67bb2d2) — 支持资源请求解析、每类资源独立拓扑、联合节点 fit/score、DPU 卡绑定与网络注解写入，以及失败回滚/恢复；当前提交信息仍标为“修改说明/阶段”，应视为演进中的实现而非稳定 release。
- [sig-installation LTS 升级文档](https://gitcode.com/openFuyao/sig-installation/-/commit/0cb1cc9770f02e57f233625fc5e5edc3b01af5d0) — LTS 升级时暂停 reconciliation 并按需同步 BKECluster 字段，另有 preflight/多跳检查文档更新；这是集群运维流程增强，与 Kueue 调度路线无直接对应。
- [UB network device plugin socket 修复](https://gitcode.com/openFuyao/ub-network-device-plugin/-/commit/b13b33d2c607ac152291848af9f7cf2362a55168) — 启动时忽略不存在的旧 socket 文件，属于启动可靠性修补。

## 官方动态
- [2026年10月-11月社区运作报告](https://www.openfuyao.cn/zh/monthly-bulletins/monthly/20261222)（12月22日）披露 v26.12 LTS RC 已发布候选构建，正在进行功能体验和联合验证；能力范围包括 Agent 沙箱调度、不可变 OS 部署、NPU 950 软切分、AI 推理增强和超大规模集群，正式版计划于 12月30日推出。注意：正式版日期超出本周窗口，不能当作已发布版本。
  - 报告还披露 InferNex 首次部署异构算力规格推荐：根据模型、SLO、RPS、请求长度分布和集群资源推荐 Prefill/Decode 配置；BKE preflight upgrade 覆盖 36 条升级前规则并输出 PASS/WARN/FAIL/SKIP；等效算力调度通过节点分组、历史候选复用、拓扑域分片和并行求解缩小搜索范围。
  - 报告中的通用能力还包括 CubeSandbox 的 NFSv3/v4 卷插件和以 PVC 持久化沙箱业务数据；这些是平台工程能力，不等同于昇腾专用设备能力。
- 官网活动页显示 12月21日至28日没有可核验的社区会议；官方 CSDN 12月页也未发现窗口内新文章。因此本周有官方运作报告，但未发现正式版已发布公告。活动页：https://www.openfuyao.cn/zh/events/ 官方博客：https://blog.csdn.net/openFuyao?type=blog&year=2026&month=12
- 报告中的 InferNex 异构算力规格推荐、BKE preflight 和等效算力调度，与 KServe/vLLM/Kueue 的部署、准入和调度目标部分同向，但分别落在 serving profile、升级治理和拓扑感知搜索层；不应合并成一个通用调度器能力。

## 跟我们产品的对比
- 同一路线:OpenFuyao 的 DPU DRA 通用接口、CDI 注入和 claim checkpoint 与 Kubernetes DRA 的声明式资源生命周期同向；InferNex/Hermes 的 router、KV cache、PD profile 则与 KServe/llm-d/vLLM serving stack 分层同向。
- OpenFuyao 独有/专用:Ascend960 RankTable、UB/UBOE/UB 网络、DPU-NPU 硬件亲和和 Volcano 拓扑插件依赖昇腾设备语义，不能作为通用 AI 平台 API 直接复用。
- 我们该补:一是统一 GPU/NPU/DPU 的 DRA adapter contract，覆盖 ResourceSlice、Prepare/Unprepare、CDI、checkpoint 和故障恢复；二是增加多资源 allocation transaction，支持 NPU+DPU 绑定的原子回滚；三是建立模型—硬件—runtime—PD/KV cache—路由策略的版本化 serving profile catalog。
- 与 Kueue 的边界:Kueue 适合做队列/配额/admission，硬件拓扑和跨设备绑定应保留在 placement layer；产品集成点应是 allocation transaction 与 Workload admission 的接口，而不是把厂商拓扑塞进队列控制器。

## 值得跟进
- [ ] 深读 DPU DRA 的 `Prepare/Unprepare + checkpoint + CDI` 接线，评估是否能抽成我们统一 accelerator adapter 的最小契约。
- [ ] 复现 NPU+DPU 混合调度的失败回滚与恢复路径，重点验证 DPU 网络注解、NPU 选卡和跨资源 rollback 是否真正原子。
- [ ] 对比 Hermes `kv-aware v2`、least-request 与 llm-d router 的 score/插件边界，形成通用路由策略接口草案。
- [ ] 试用 InferNex 的 DeepSeek PD profile 和 P2PHANDSHAKE 默认配置，检查多租户隔离、故障转移、网络策略和 vLLM-Ascend 版本耦合。
- [ ] 下周继续确认 MindCluster DPU DRA 是否进入 release/tag，避免将阶段性提交当成稳定版本能力。

## 原始材料
<details><summary>本次扫描清单</summary>

- 组织仓库清单：https://gitcode.com/openFuyao
- https://gitcode.com/ascend/mind-cluster/-/commit/6475a8e84f47c46f3640f240ef9fe5de175b78c4
- https://gitcode.com/ascend/mind-cluster/-/commit/939bf83b88b6221a2736f60fe2b4c858a67bb2d2
- https://gitcode.com/ascend/mind-cluster/-/commit/41ddc75b1093c872ec7bdfafd651800b31b38cbf
- https://gitcode.com/ascend/mind-cluster/-/commit/9973b1af0064b869d895667fb3787cbd0abd0200
- https://gitcode.com/ascend/mind-cluster/-/commit/59e12697c6cde538715b98445951086fb2ba8b3e
- https://gitcode.com/ascend/mind-cluster/-/commit/0cd871d71c840546e4b8f7463ea924d04ce4e700
- https://gitcode.com/ascend/mind-cluster/-/commit/dda92b8763ab38ba91e693cb39cf0cea4f53aaaf
- https://gitcode.com/ascend/mind-cluster/-/commit/debeed83801ea2d176a98af545953b4444a90c93
- https://gitcode.com/ascend/mind-cluster/-/commit/1039fb83d0f7855da3b525793bee629ab8146a6b
- https://gitcode.com/openFuyao/agent-sched-nex/-/commit/526a09f38bcdfef69ad9db73976424f4e92778be
- https://gitcode.com/openFuyao/ofep-cli
- https://www.openfuyao.cn/zh/monthly-bulletins/monthly/20261222
- https://gitcode.com/openFuyao/InferNex/-/commit/6f43338b1771cbf3b0b7896f4969beb350bf4220
- https://gitcode.com/openFuyao/InferNex/-/commit/cfe975ad20fafe7b16fc0252821f2df62caeed2a
- https://gitcode.com/openFuyao/InferNex/-/commit/7f27ad7a35b8918c8b182fab46a85569a13ebd27
- https://gitcode.com/openFuyao/InferNex/-/commit/f640e8bf205cecf6aa488942eb7b258ec1eed809
- https://gitcode.com/openFuyao/hermes-router/-/commit/9b0e1391fb5e81fa454890144ca7b0719865d2da
- https://gitcode.com/openFuyao/hermes-router/-/commit/2dcac30afc950c8d25939b1de900edb48bb3ca59
- https://gitcode.com/openFuyao/hermes-router/-/commit/4b9b81db61e2dc0634b0123d86fa273c93f1892b
- https://gitcode.com/openFuyao/npu-operator/-/commit/2d6f02d4730b79bee6752751a28b40d04a18b07a
- https://gitcode.com/openFuyao/sig-installation/-/commit/0cb1cc9770f02e57f233625fc5e5edc3b01af5d0
- https://gitcode.com/openFuyao/ub-network-device-plugin/-/commit/b13b33d2c607ac152291848af9f7cf2362a55168
- 官网：https://www.openfuyao.cn/zh/
- 文档：https://docs.openfuyao.cn/zh/
- 官方博客：https://blog.csdn.net/openFuyao
</details>
