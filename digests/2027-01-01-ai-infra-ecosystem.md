# AI 推理 & MLOps 生态周报 2027-01-01

## 摘要（5 条以内）

- vLLM 本周持续集中优化 KV Cache Offload，从租约批处理、连续块写入到传输准备延迟指标，缓存分层已成为生产吞吐与可观测性的核心路径。[commit](https://github.com/vllm-project/vllm/commit/05aa931de1e7e56bccccb4e2290082c42f35f098)
- SGLang 增加 Ascend A2 DeepSeek v4.1 Prefill 索引分片，并继续推进 CUDA Graph、KV cache I/O 与序列并行，异构加速器适配速度保持领先。[commit](https://github.com/sgl-project/sglang/commit/1fac03e1959d81da17559f92f9417d9afb7be441)
- TensorRT-LLM 引入 Mooncake EGM 的 NVLink/GPU memory lending，同时强化 resident TP KV owner 校验，NVIDIA 栈正在把 KV 共享和内存借用下沉到运行时。[commit](https://github.com/NVIDIA/TensorRT-LLM/commit/82ec0f541ee2f68fc3053f30d47015cb7e6fa856)
- KServe 修复 KEDA HPA 行为兼容性并补充 AMD GPU 非 root 部署要求，企业多 GPU 厂商上线仍需把安全上下文和弹性策略作为产品能力。[commit](https://github.com/kserve/kserve/commit/a518b3dba75c89856ee69a8cb1a3fc0f1e7766b)
- MLflow 继续修复 GenAI evaluate、scorer 权限和 trace 并发写入问题，实验追踪正向在线评估与多租户治理延伸。[commit](https://github.com/mlflow/mlflow/commit/0246a9a87c8f4d7263bf277c9c7c410989b56ca)

## 推理引擎动态

### vLLM

- v0.36.0 于 12 月 25 日发布。本周主干重点是 KV Cache Offload：合并连续 chunk 的 `BlockStored` 事件、批量处理 retain lease、跳过空闲请求扫描，并新增 NIXL 传输请求准备延迟指标。对我们产品的启示是，分层 KV 缓存需要同时暴露租约、写入批次和跨设备传输时延，才能支撑容量与性能调优。[release](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) [commit](https://github.com/vllm-project/vllm/commit/7aa615db27a40ecf94b9fb9e6e9c82759bc898cb)

### SGLang

- 本周没有新 release。主干加入 Ascend A2 上 DeepSeek v4.1 的 Prefill indexer row 分片，CUDA Graph 后续 shape 默认只 warmup 一次，并修复零长度 KV cache I/O kernel launch。对我们产品的启示是，调度层应把 NPU/GPU 的并行切分和 graph capture 策略纳入后端能力矩阵。[commit](https://github.com/sgl-project/sglang/commit/1fac03e1959d81da17559f92f9417d9afb7be441) [commit](https://github.com/sgl-project/sglang/commit/0b1816356201e150beb24e0b855894f23c7d8b5c)

### TensorRT-LLM / TGI / Ollama

- TensorRT-LLM 本周围绕 Mooncake EGM、GPU memory lending、resident TP KV owner 校验继续演进，显示 NVIDIA 正在把 KV 共享和显存借用做成运行时原语。[commit](https://github.com/NVIDIA/TensorRT-LLM/commit/82ec0f541ee2f68fc3053f30d47015cb7e6fa856)
- TGI、Ollama 本周无面向云原生推理平台的重大更新。Ollama 有工具调用结果保留和流式回复代码复用修复，主要影响桌面端体验。[commit](https://github.com/ollama/ollama/commit/f612236ef1493d313f1b44c3107ce43fbf87407e)

## 模型服务 & 编排

### KServe 上游

- 修复 LLMInferenceService 对无 name 的 KEDA HPA behavior 配置处理，并补充 AMD 多 GPU 样例的非 root 设备组要求。另有 KernelCache PVC mountType、Pod Security restricted 兼容性等议题持续开放。对我们产品的启示是，多厂商 GPU 模板必须同时交付 device plugin 权限、supplementalGroups 和 HPA schema 校验。[commit](https://github.com/kserve/kserve/commit/77257b9194dbb7d3e2acb26c43cea77405f8d6) [commit](https://github.com/kserve/kserve/commit/a518b3dba75c89856ee69a8cb1a3fc0f1e7766b)

### Ray

- 本周无新 release。Ray Data 优化数值排序边界采样，百万样本基准中位耗时从 1.654s 降至 0.376s，并修复流式 generator 返回对象泄漏。对我们产品的启示是，数据面性能和对象生命周期会直接影响推理流水线的尾延迟与租户资源回收。[commit](https://github.com/ray-project/ray/commit/79ebf38ec384fef57ee73e5b5f080c4317b8b181) [commit](https://github.com/ray-project/ray/commit/b7c618bc8df1c19c2c31a242e3e2f1c85485d213)

## 训练 & 微调

- Kubeflow Training Operator、LLaMA-Factory 本周无重大更新。

## 模型生命周期（MLflow / Registry / Feast）

- MLflow 3.19.0 于 12 月 21 日发布，本周继续修复 `mlflow.genai.evaluate` 在 Unity Catalog trace storage 的结果处理、scorer 权限过滤、trace 并发写入丢 span 等问题。对我们产品的启示是，模型评估结果、trace 和 scorer 权限应共用租户隔离与审计模型。[release](https://github.com/mlflow/mlflow/releases/tag/v3.19.0) [commit](https://github.com/mlflow/mlflow/commit/8b1ca0831550aaed3c3223fbedee4f3c496efe8d)
- Kubeflow Model Registry、Feast 本周无重大更新。

## LLM 评估 & 安全

- EleutherAI/lm-evaluation-harness、NVIDIA/garak、Meta Llama Stack 本周无重大更新。

## 值得跟进

- [ ] 评估把 KV Cache Offload 的租约、传输时延和容量水位接入统一 GPU/模型服务观测面。[vLLM](https://github.com/vllm-project/vllm/commit/ee344acaa436a32837ca8703c023827330302f10e)
- [ ] 在多 GPU 厂商部署模板中补齐 AMD 非 root 设备权限、KEDA HPA schema 和 Pod Security restricted 预检。[KServe](https://github.com/kserve/kserve/commit/a518b3dba75c89856ee69a8cb1a3fc0f1e7766b)
- [ ] 跟踪 Mooncake EGM 与 GPU memory lending，评估跨节点 KV 共享对调度器资源模型的影响。[TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM/commit/82ec0f541ee2f68fc3053f30d47015cb7e6fa856)
