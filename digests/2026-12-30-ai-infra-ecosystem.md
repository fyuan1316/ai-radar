# AI 推理 & MLOps 生态周报 2026-12-30

## 摘要(5 条以内)
- KServe 发布 v0.22.0-rc1，LLMInferenceService（LLMISVC）围绕 Gateway、KEDA/HPA 与 agent 健康检查持续修正，Kubernetes 原生 LLM 服务的生产化边界正在收敛。来源：https://github.com/kserve/kserve/releases/tag/v0.22.0-rc1
- vLLM 的热点工作集中在分层并行组合、KV Offload 批量查找和 KV 事件状态快照，重点从单卡吞吐转向大规模、可观测的 KV 生命周期管理。来源：https://github.com/vllm-project/vllm/pull/71466
- SGLang 与 TensorRT-LLM 同时推进 API 生命周期控制和 disaggregated KV cache，推理平台需要把取消、休眠、迁移等状态纳入调度语义。来源：https://github.com/sgl-project/sglang/pull/50042
- Ray 发布 2.61.0，MLflow 增加 OpenAI Responses API judge 与实验性 scorer 工作流，评测、追踪和分布式运行时的接口正在对齐。来源：https://github.com/ray-project/ray/releases/tag/ray-2.61.0
- Feast 0.69.0 与 garak 0.18.0 分别强化特征服务和红队探针能力，企业平台的在线数据与安全门禁仍是差异化重点。来源：https://github.com/feast-dev/feast/releases/tag/v0.69.0

## 推理引擎动态
### vLLM
- 热点 PR 提出按层配置 TP、PCP、DCP 并行组，可覆盖更复杂的并行拓扑。对产品启示：调度器和部署 CRD 应允许分层并行参数，而不是只暴露一个 tensor-parallel-size。来源：https://github.com/vllm-project/vllm/pull/71466
- KV Offload 开始批量化 ordered key slices 的 manager lookup，另有 KVEvents 状态快照提案。对产品启示：应把 KV cache 的 offload、恢复和可观测事件纳入容量与故障演练。来源：https://github.com/vllm-project/vllm/pull/74370

### SGLang
- api.v1 增加可选的 gRPC cancellation retirement receipts，用于确认取消请求已经完成回收。对产品启示：网关、队列和计费系统需要可验证的请求终止状态。来源：https://github.com/sgl-project/sglang/pull/50042
- 另有 CUDA coredump 跟踪议题，本周无可纳入产品路线的稳定版本发布。来源：https://github.com/sgl-project/sglang/issues/26340

### TensorRT-LLM / TGI / Ollama
- TensorRT-LLM 讨论 bounded asynchronous KV cache write-behind，以及 disaggregated KV sleep 与 NIXL registration refresh。对产品启示：GPU 池化和推理弹性需要支持 KV 写回限流、休眠和跨节点注册刷新。来源：https://github.com/NVIDIA/TensorRT-LLM/pull/24536
- TGI 本周无重大更新。Ollama 主要是 Gemma 4 解析和桌面 UI 修复，对云原生产品无直接架构影响。来源：https://github.com/ollama/ollama/commit/16d307bab08134bb7c56d7b13aee7c225b4172b7

## 模型服务 & 编排
### KServe 上游
- v0.22.0-rc1 发布，近期提交修复 LLMISVC 的 Gateway 引用 readiness 范围、KEDA HPA 行为兼容和 queue-proxy agent 探针。对产品启示：LLM 服务编排应把 Gateway、KEDA 和 readiness 作为同一条发布链路验收。来源：https://github.com/kserve/kserve/pull/5972

### Ray
- Ray 2.61.0 发布，近期核心修复覆盖 Podman worker 注册超时和对象 pinning 失败场景。对产品启示：多租户运行时需把 worker 生命周期和对象存储异常纳入可观测性。来源：https://github.com/ray-project/ray/releases/tag/ray-2.61.0

### 其他
- Substratus Lingo 本周无重大更新。

## 训练 & 微调
- Kubeflow Training Operator、LLaMA-Factory 本周无重大更新。

## 模型生命周期(MLflow / Registry / Feast)
- MLflow 3.19.0 增加 `make_judge` 对 OpenAI Responses API 和 Pydantic BaseModel feedback 类型的支持，并将 scorer align/evaluate 标为实验性。对产品启示：实验追踪平台可提供统一 judge 接口，同时应明确实验性能力的兼容边界。来源：https://github.com/mlflow/mlflow/commit/8d121ca2a9c79f20434a84b99857af31f67b33c
- Feast 0.69.0 改进 Milvus online read 返回完整特征、FeatureView tiling 和 Ray 历史检索字节类型。对产品启示：Feature Store 集成测试要覆盖向量库、批流一致性和类型保真。来源：https://github.com/feast-dev/feast/releases/tag/v0.69.0
- Kubeflow Model Registry 本周无重大更新。

## LLM 评估 & 安全
- garak 0.18.0 修复 attempt 的内存消息数据保留，并改进 BadCharacters 探针分类保留。对产品启示：红队测试结果应保留完整请求上下文，并支持按风险类别聚合门禁。来源：https://github.com/NVIDIA/garak/releases/tag/v0.18.0
- lm-evaluation-harness 0.4.13 本周无可确认的重大架构变化。Llama Stack 本周无重大更新。

## 值得跟进
- [ ] 评估 KServe v0.22 LLMISVC 与 Gateway API、KEDA 的组合部署，并补齐 readiness 回归测试。
- [ ] 在推理平台原型中验证 vLLM 分层并行与 KV Offload 的配置模型，设计 KV 事件和容量告警。
- [ ] 跟踪 TensorRT-LLM disaggregated KV sleep/NIXL，评估 GPU 休眠与跨节点恢复对调度器的要求。
- [ ] 将 MLflow judge/scorer 与 garak 探针接入模型发布门禁，保留可审计的输入输出上下文。
