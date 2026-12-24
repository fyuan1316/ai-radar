# OpenFuyao 周报 2026-12-24

窗口:2026-12-17 -> 2026-12-24(7 天)

## 摘要(3 条以内)
- InferNex 本周补齐 DeepSeek-V4.1-Flash-1017-w8a8 PD reference config，并将默认 vLLM-Ascend 升到 v0.30.0；工程重点继续放在 PD serving 与硬件适配矩阵。来源：https://gitcode.com/openFuyao/infernex/-/commit/2d6c11d7b8169d8ad51a99af266dd404d273a713
- Hermes Router 新增 least-request picker、升级 KV cache aware plugins v2，并修复 EPP 命名；路由层继续沿着插件化 score + KV-aware 的方向演进。来源：https://gitcode.com/openFuyao/hermes-router/-/commit/62d01d861e2b0c12ff34754dd0bae604d9404bd9
- npu-operator 修复 config.toml 只读导致的集群升级问题；资源层本周没有 DRA 新能力，但有运维可靠性修补。来源：https://gitcode.com/openFuyao/npu-operator/-/commit/df463280fe8f4977416aecc29012cbf36404c8a2

## 新功能 / 能力
- [InferNex PD reference config](https://gitcode.com/openFuyao/infernex/-/commit/2d6c11d7b8169d8ad51a99af266dd404d273a713) — 新增 DeepSeek-V4.1-Flash-1017-w8a8 的 PD 部署参考配置，并默认 vLLM-Ascend v0.30.0。
  - 启示:OpenFuyao 的通用价值不在具体昇腾型号，而在“模型 recipe + PD topology + runtime version”绑定成可复现配置；我们也应建立跨 GPU/NPU 的 serving profile catalog。
- [Mooncake P2P handshake 默认化](https://gitcode.com/openFuyao/infernex/-/commit/8732a165021cb0a2f7864210bcd0094a764a0383) — Helm 默认使用 P2PHANDSHAKE，减少对 Redis 的依赖。
  - 启示:KV cache store 的发现/握手正在从中心化依赖转向点对点能力；我们可以借鉴 discovery abstraction，但要保留租户隔离、故障转移和可观测性。
- [Hermes least-request picker](https://gitcode.com/openFuyao/hermes-router/-/commit/62d01d861e2b0c12ff34754dd0bae604d9404bd9) — 路由器新增 least-request 选择器，并升级 KV cache aware plugins v2。
  - 启示:OpenFuyao 与 Kthena/llm-d 同一条路是把 serving routing 独立出来；分叉点在于它更强调 PD/KV 拓扑和昇腾 runtime，通用平台应把这些做成可插拔 profile。
- [npu-operator upgrade fix](https://gitcode.com/openFuyao/npu-operator/-/commit/df463280fe8f4977416aecc29012cbf36404c8a2) — 修复 config.toml 只读影响集群升级。
  - 启示:NPU operator 的驱动/运行时配置变更需要声明式升级和回滚，不能依赖节点上可写的隐式配置文件。

## AI 推理栈(InferNex / hermes-router / ...)
- InferNex 同步 tokenizer 设置、vLLM-Ascend 版本和 PD reference config，说明其交付单元是完整 serving stack，而不是单独一个 proxy。来源：https://gitcode.com/openFuyao/infernex/-/commit/e7c08f2e7172614132f09a62e4dea8ee466652f5
- Hermes Router 通过 least-request + KV-aware plugin v2 组合路由信号；这与 KServe/Kthena 的“独立 router + runtime adapter”方向一致，但 OpenFuyao 的实现更贴近 PD/昇腾语义。来源：https://gitcode.com/openFuyao/hermes-router/-/commit/f4307b0cad334568dde354ea87fe1bb456a05053

## 昇腾资源管理(NPU Operator / MindCluster / DRA)
- npu-operator 本周只有升级配置可靠性修补，未观察到 npu-dra-plugin 的新提交；本周不把它解读为 DRA 路线有实质跃迁。
- 对通用云原生 AI 平台而言，值得借鉴的是配置升级的可回滚性；vNPU、CANN、device plugin 等仍应隔离在 accelerator adapter 层。

## 调度 & 集群(volcano-ext / 超大规模 / 在离线混部)
- 本轮未发现 volcano-ext、npu-dra-plugin、UB network device plugin 的实质新提交；没有足够依据写新的 NPU 拓扑/网络能力。

## 官方动态
- 本轮代码侧有 InferNex/Hermes Router 的实质增量，但没有单独确认的官网版本公告；按代码变更归档，不解读为官方 release。

## 跟我们产品的对比
- 同一路线:OpenFuyao、KServe/Kthena、vLLM 生态都在把模型 serving 拆成 runtime、router、cache discovery、PD orchestration 几层。
- 分叉路线:OpenFuyao 将 vLLM-Ascend、Mooncake、PD topology 与 NPU 配置绑定更深；我们应把这些保留在 accelerator/runtime profile，不污染通用 ServingEndpoint API。
- 我们该补:建立“模型—硬件—runtime—PD/KV cache—路由策略”的版本化 profile，并将 least-request、KV-aware、cache discovery 做成策略插件。

## 值得跟进
- [ ] 深读 Hermes Router KV-aware plugin v2，确认 score、EPP 和 least-request 的配置边界。
- [ ] 评估 InferNex P2PHANDSHAKE 默认化对多租户 KV cache store、故障转移和网络策略的影响。
- [ ] 建立 vLLM-Ascend/NPU operator/InferNex 的兼容矩阵，并验证升级/回滚时 config.toml 的声明式管理。
- [ ] 下轮继续观察 npu-dra-plugin 与 volcano-ext，避免把本周的运维修补误判成资源模型创新。

## 原始材料
<details><summary>本次扫描清单</summary>

- https://gitcode.com/openFuyao/infernex/-/commit/2d6c11d7b8169d8ad51a99af266dd404d273a713
- https://gitcode.com/openFuyao/infernex/-/commit/e7c08f2e7172614132f09a62e4dea8ee466652f5
- https://gitcode.com/openFuyao/infernex/-/commit/8732a165021cb0a2f7864210bcd0094a764a0383
- https://gitcode.com/openFuyao/infernex/-/commit/33bc24856f2d9d4e8de4670ec6d3df95f397ba3d
- https://gitcode.com/openFuyao/hermes-router/-/commit/62d01d861e2b0c12ff34754dd0bae604d9404bd9
- https://gitcode.com/openFuyao/hermes-router/-/commit/f4307b0cad334568dde354ea87fe1bb456a05053
- https://gitcode.com/openFuyao/npu-operator/-/commit/df463280fe8f4977416aecc29012cbf36404c8a2
</details>
