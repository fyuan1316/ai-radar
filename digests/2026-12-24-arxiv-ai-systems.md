# AI 系统论文周报 2026-12-24

窗口:2026-12-17 -> 2026-12-24(7 天)

## 本周精选(4 篇)
- **[SluiceKV: Coordinating KV Cache I/O and GPU Admission in LLM Serving](https://arxiv.org/abs/2612.39579)** — 将 KV cache 的 SSD/DRAM prefetch、写回与 GPU admission 放进统一控制环，重点处理“读写竞争导致 prefetch 估计失真”。
  - 核心思路:根据 latency budget 决定 fetch 还是 recompute，并把 prefetch timeout 与 admission 联动，而不是盲目等待磁盘。
  - 对我们的启示:模型服务平台应把 KV cache 当作可调度资源，至少记录 tier、transfer latency、read amplification、eviction-before-use 与 recompute 原因。
  - 关键数据点:论文在 SSD 实验中观察到读写竞争显著改变可用带宽，p95 page write latency 可达 299.8 ms；这说明“按静态带宽估算 cache 命中收益”不可靠。
- **[SAGER: Fine-Grained and Dynamic GPU Scheduling for SLM-Agent Serving](https://arxiv.org/abs/2612.36498)** — 针对 agent 工作负载中短/长 invocation 比例随时间变化的问题，联合做细粒度请求路由与 GPU serving capacity 调整。
  - 核心思路:把 SLM agent invocation 按资源需求分层，动态分配 GPU partition，并用长度感知路由减少 head-of-line blocking。
  - 对我们的启示:面向 Agent 的平台不能只按模型副本扩缩容，应按 invocation 级 workload class、上下文长度和尾延迟 SLO 调整资源池。
  - 关键数据点:在 8-GPU B200 测试床上，p99 per-invocation response latency 相比静态粗粒度 baseline 最多降低 44.9×，且 p99 TTFT 基本保持平稳。
- **[Characterizing and Optimizing LLM Serving on Chiplet GPUs](https://arxiv.org/abs/2612.39729)** — 研究 chiplet GPU 上的跨 die 同步、I/O datapath 共享和 PD 配置不均衡对 serving 的影响。
  - 核心思路:用硬件计数器和细粒度 tracing 定位 chiplet 间同步 stall，并比较不同 prefill/decode placement 与 MoRIIO 传输方式。
  - 对我们的启示:节点/加速器画像不能只记录“GPU 型号和显存”，还要记录 chiplet、MEC/互联拓扑与 PD placement 约束，调度器需要支持硬件拓扑感知的 runtime profile。
  - 关键数据点:论文报告 device-wide synchronization 可放大到最高 7× 的同步 stall，并在合适 placement 下实现最高 2.1× throughput、16.3× 更低的 colocated serving tail latency，同时避免观察到的 TP runtime crash。
- **[Understanding and Preventing KV Capacity Driven Metastability in Agentic LLM Serving](https://arxiv.org/abs/2612.38927)** — 证明 agent session 的 KV 容量不足会形成“越拥塞越重算、越重算越拥塞”的 metastable collapse，并提出 RampMeter admission control。
  - 核心思路:根据 KV capacity 和 session lifetime 控制新 session 的 admission rate，避免系统超过可恢复负载点。
  - 对我们的启示:推理网关需要 admission control、session lifetime、KV pressure 和 TTFT SLO 的联合保护；仅依赖 autoscaling 往往在 collapse 发生后才扩容。
  - 关键数据点:在两条生产 agent trace 上，RampMeter 恢复了接近 90% 的调用 SLO；baseline 在突发负载下的 SLO attainment 可降到 0% 或 6%。

## 值得泛读(5 篇)
- [SAGER 相关的 agent serving 资源分区实验](https://arxiv.org/abs/2612.36498) — 重点看 invocation workload mix 变化下的 capacity mismatch 与路由策略。
- [ORBIT: Exact Symmetry Reduction for Distributed Training Simulation](https://arxiv.org/abs/2612.36121) — 用对称性削减 distributed training trace simulation 成本，适合评估大规模训练调度器的离线仿真工具链。
- [MINT: Online Monitoring of Model Internals During Distributed LLM Training](https://arxiv.org/abs/2612.29748) — 将模型内部状态纳入训练在线监控，关注故障定位是否能接入训练平台 observability。
- [StallRelay: Separating Stall Detection from Recovery in Distributed Training](https://arxiv.org/abs/2612.27823) — 将分布式训练 stall detection 与 recovery 解耦，适合对比 JobSet/Training Operator 的恢复语义。
- [AttuneKV: Receiver-Aware KV-Cache Handoff for Efficient Multi-Agent Inference](https://arxiv.org/abs/2612.37607) — 研究多 Agent 间 KV handoff 的 receiver-aware 选择，和跨请求 cache reuse/cache discovery 直接相关。

## 趋势观察
- 本周最强信号从“单 kernel 加速”转向 serving control plane：KV cache admission、agent invocation 分层、session admission 和 chiplet topology 都要求平台做跨请求、跨设备决策。
- KV cache 的容量与 I/O 已经成为稳定性问题，而不只是性能优化问题；产品侧应把 cache pressure、recompute、admission 和 SLO 放在同一套可观测/策略模型中。
- 多硬件时代的调度输入正在下沉到芯片封装、互联和 memory tier；只基于节点 label 或 GPU 数量的资源模型会越来越不够。
