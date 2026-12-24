# AI 推理 & MLOps 生态周报 2026-12-24

窗口:2026-12-17 -> 2026-12-24(7 天)

## 摘要(5 条以内)
- vLLM 本周的高价值变化集中在 KV offload、分层缓存指标、speculative decoding 和多硬件 recipe；KV cache 已从 runtime 优化点变成平台资源治理对象。来源：https://github.com/vllm-project/vllm/commit/82b5942db880abf1fd35c972430a595aee493556
- SGLang 在 AMD/NPU/多模态后端持续做 kernel 与内存池优化，并加入 sglang-npu wheel 发布流；多硬件支持正在从“能跑”转为“可分发、可回归”。来源：https://github.com/sgl-project/sglang/commit/ec69c20498cf16775f63dcb844cde3094e0f9b09
- KServe 上游新增 InferenceService/LLMInferenceService suspend API，并修复 llm-d-router、metrics port、TLS scheduler config 和共享 PVC cache 选择；服务控制面开始显式管理暂停与恢复。来源：https://github.com/kserve/kserve/commit/c74ec189e552bb8c72831df938abe22b338b9711
- Ray/部分大仓本周受 GitHub API 限流影响，未把无法交叉验证的变更写入本期；本期重点放在可由 shallow clone 或 API 明确确认的 runtime/KServe 信号。

## 推理引擎动态
### vLLM
- [KV offload 可观测性](https://github.com/vllm-project/vllm/commit/82b5942db880abf1fd35c972430a595aee493556) — 文档补充 transfer、lookup、tiering metrics，并新增 CPU hint retention、TTL 与 eviction order 修复。
  - 启示:我们的 serving 平台要把 HBM/DRAM/SSD 分层 cache 的命中率、迁移时间、TTL、promotion/eviction reason 暴露为租户级指标，而不是只显示 GPU utilization。
- [多硬件与新模型 recipe](https://github.com/vllm-project/vllm/commit/0fc44d360bcc328d05c89d66ec79cff14f48c1a0) — 本周持续加入 GB200、HY4、ROCm、FP8/INT8 以及多模态模型 recipe，同时修复 KV offload admission/retention。
  - 启示:runtime image catalog 需要按硬件、量化格式、模型架构和 cache backend 建兼容矩阵；单一 vLLM tag 不足以表达可运营性。
- [speculative decoding](https://github.com/vllm-project/vllm/commit/4e9325cc73eb375287dc20f57a026072841bc12a) — 增加 local argmax 等路径，并继续处理 draft model 与 KV cache 的边界。

### SGLang
- [异构后端工程化](https://github.com/sgl-project/sglang/commit/ec69c20498cf16775f63dcb844cde3094e0f9b09) — 增加 sglang-npu PyPI wheel build/verify/release workflow；AMD/NPU 侧同步推进 fused MoE、DSA、KV pool 与多模态内存边界。
  - 启示:多加速器支持必须同时覆盖构建产物、发布校验、kernel 性能和内存上限；平台验收不能只看服务 readiness。
- [KV pool 固定 FABRIC allocation](https://github.com/sgl-project/sglang/commit/4c9a921eedaef34bc669aaa88d75ecb2d0d8765d) — DSA/plain MHA KV pools 使用固定 FABRIC allocations。
  - 启示:跨卡/跨节点 KV cache 的地址与容量管理正在接近基础设施层，后续可与 cache discovery、节点拓扑和调度 claim 联动。

### TensorRT-LLM / TGI / Ollama
- 本周受 GitHub API 限流影响，未发现可独立核验的 TensorRT-LLM/TGI/Ollama 高价值 release；不把依赖更新写成产品信号。

## 模型服务 & 编排
### KServe 上游
- [可暂停的服务 API](https://github.com/kserve/kserve/commit/c74ec189e552bb8c72831df938abe22b338b9711) — InferenceService 与 LLMInferenceService 都增加 spec.suspend。
  - 启示:平台需要把“停止接流量但保留声明/状态”和“删除部署”区分开，支持成本控制、维护窗口和租户自助操作。
- [llm-d-router 兼容性](https://github.com/kserve/kserve/commit/6ce15d84d4c3d27e8be9055543a93430c1bafc1e) — 保持 model server metrics port，并跳过 Rust frontend 不接受的 vLLM 参数；同时修复 scheduler TLS config reconciliation。
  - 启示:LLMInferenceService 的 runtime adapter 需要版本化参数过滤和 metrics contract，不应把 vLLM CLI 直接透传给用户。
- [共享 PVC cache 安全性](https://github.com/kserve/kserve/commit/3638f67e2530a8a5bdce3c98f6ee9e4a3eaf5e9d) — shared-PVC local model cache selection 改为 deterministic and fail-closed。
  - 启示:模型缓存要有确定性选择、租户隔离和失败关闭策略，避免“命中错误模型/错误 revision”成为隐蔽安全问题。

### Ray
- 本周未形成可可靠核验的 Ray 重点条目；继续观察 ray-serve/ray-llm 的 autoscaling reservation 和多租户 placement 变化。

## 训练 & 微调
- 本周没有足够可验证的 Kubeflow Training Operator 或 LLaMA-Factory 产品级能力变化；不凑条目。

## 模型生命周期(MLflow / Registry / Feast)
- 本周没有足够可验证的新 release/架构变化；建议下周优先补抓 MLflow evaluation、model registry lineage 与 Feast online store 的变更。

## LLM 评估 & 安全
- 本周没有足够可验证的 lm-evaluation-harness、garak、Llama Stack 实质增量；本期安全信号主要来自 KServe fail-closed cache 选择和 runtime 参数边界。

## 值得跟进
- [ ] 给模型服务平台增加 KV cache tier metrics、TTL、eviction reason 与跨节点 transfer latency。
- [ ] 评估 KServe suspend 语义，设计 ServingEndpoint 的 suspend/resume 与流量 drain 状态机。
- [ ] 建立 vLLM/SGLang 多硬件 runtime catalog，至少覆盖 GPU/NPU、量化、模型架构、cache backend 和构建产物。
- [ ] 复盘 KServe shared PVC cache 的 fail-closed 选择，补到我们的模型缓存安全基线。

## 原始材料
<details><summary>本次扫描清单</summary>

- https://github.com/vllm-project/vllm/commit/82b5942db880abf1fd35c972430a595aee493556
- https://github.com/vllm-project/vllm/commit/0fc44d360bcc328d05c89d66ec79cff14f48c1a0
- https://github.com/sgl-project/sglang/commit/ec69c20498cf16775f63dcb844cde3094e0f9b09
- https://github.com/sgl-project/sglang/commit/4c9a921eedaef34bc669aaa88d75ecb2d0d8765d
- https://github.com/kserve/kserve/commit/c74ec189e552bb8c72831df938abe22b338b9711
- https://github.com/kserve/kserve/commit/6ce15d84d4c3d27e8be9055543a93430c1bafc1e
- https://github.com/kserve/kserve/commit/3638f67e2530a8a5bdce3c98f6ee9e4a3eaf5e9d
</details>
