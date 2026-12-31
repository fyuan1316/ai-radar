# NVIDIA 算力栈 diff 雷达 2027-01-01

## 摘要

- KAI-Scheduler 新增 GPU Compute Fractions 设计，计划在 0.22 Alpha 引入按容器声明的 compute request/limit，并按 `sm-sharing` 或 `time-slicing` 进行调度记账。
- KAI 同期增强状态更新失败重试、拓扑 fit 判断和回滚恢复，提升分数 GPU 工作负载的调度稳定性。
- 其余 8 个 NVIDIA 算力栈仓库本期无实质代码变更。

## 当日重要改变

- kai-scheduler/KAI-Scheduler [架构方向] 新增 GPU Compute Fractions 设计，定义 compute request/limit、sharing mode 隔离和只对 request 记账的调度契约。证据文件 `docs/developer/designs/gpu-compute-fractions/README.md`，提交区间见 [compare](https://github.com/kai-scheduler/KAI-Scheduler/compare/a3e9b51a004ce2029c92463a81b46fb81c73b716...5bd7698fd655edc138ba7ff7aaeac750b8332d24)。

## NVIDIA/gpu-operator: e54aec53 -> e54aec53

- 比较: e54aec53 -> e54aec53 | Release: v26.7.3

## NVIDIA/nvidia-container-toolkit: ff29e97a -> ff29e97a

- 比较: ff29e97a -> ff29e97a | Release: v1.20.3

## NVIDIA/gpu-driver-container: 7f473201 -> 7f473201

- 比较: 7f473201 -> 7f473201 | Release: —

## NVIDIA/k8s-device-plugin: c1969123 -> c1969123

- 比较: c1969123 -> c1969123 | Release: v0.20.2

## kubernetes-sigs/dra-driver-nvidia-gpu: a624b6ac -> a624b6ac

- 比较: a624b6ac -> a624b6ac | Release: v0.5.1

## NVIDIA/dcgm-exporter: 517dd340 -> 517dd340

- 比较: 517dd340 -> 517dd340 | Release: 4.10.0

## NVIDIA/DCGM: 1af5aebc -> 1af5aebc

- 比较: 1af5aebc -> 1af5aebc | Release: —

## NVIDIA/mig-parted: c4993058 -> c4993058

- 比较: c4993058 -> c4993058 | Release: v0.15.2

## kai-scheduler/KAI-Scheduler: a3e9b51a -> 5bd7698f

- 比较: a3e9b51a004ce2029c92463a81b46fb81c73b716 -> 5bd7698f | ahead=9 | files=38 | Release: v0.18.13

### AI 总结重点(源码 diff 为据)

- 新增设计把 GPU 算力从隐含 sharing 行为提升为容器级 API。`sm-sharing` 使用整数 chunk，支持 `request` 与 `limit`，`time-slicing` 使用 0.01 到 0.99 的百分比且只支持 `request`。调度器只把 request 纳入 GPU capacity 账本，limit 仅用于空闲算力突发。

<details><summary>代码依据 docs/developer/designs/gpu-compute-fractions/README.md</summary>

```diff
+Two new per-container annotations, `.gpu-compute.request` and `.gpu-compute.limit`.
+Under `sm-sharing` the value is whole chunks ... Under `time-slicing` it is a share
+in whole percents (`0.01` to `0.99`) and only `request` is.
+KAI accounts only the `request`. The sum of requests on a GPU never exceeds its
+capacity ... Burst is never charged.
```

</details>

- 设计要求 admission 阶段拒绝静态非法提交，并将不同 sharing mode、memory-only pod 和 compute pod 分离到不同 GPU，表明算力分数功能先走显式声明和严格隔离，再交由 gpu-fractioning 负责 MPS 执行。

<details><summary>代码依据 docs/developer/designs/gpu-compute-fractions/README.md</summary>

```diff
+Admission rejects every statically invalid submission; the compute request and limit are immutable from pod creation.
+Memory-only and compute pods never share a GPU.
+gpu-fractioning owns enforcement. It publishes a compute node condition and the chunk count, and maps request and limit to MPS.
```

</details>

- 状态更新器把 Pod 和 PodGroup 的失败更新纳入有上限的重试队列，默认最多 5 次重试，达到上限后清理 in-flight 状态。拓扑 fit 计算则先返回布尔结果，仅在最终域不适配时构造详细错误，减少常规筛选阶段的错误构造成本。

<details><summary>代码依据 pkg/scheduler/cache/status_updater/concurrency.go</summary>

```diff
+su.retryUpdate(&updatePayload{key: key, objectType: podType}, updateData)
+if update.retries.Add(1) > int64(su.maxUpdateRetries) {
+    ... CompareAndDelete(payload.key, update)
+    ... Dropping %s update ... after exhausting %d retries
+}
```

</details>

### 后续发展方向 [AI]

- KAI 正在把 GPU 分数从单纯 memory fraction 推向可声明、可核算的 compute fraction，执行面依赖 gpu-fractioning 的 MPS 契约。证据只覆盖设计文档和调度器 diff，未见本区间内 device-plugin 或 DRA 实现变更。
- 调度器可靠性工作聚焦状态写入重试和拓扑筛选路径，说明分数 GPU 调度的控制面稳定性正在补齐。证据只覆盖上述函数 hunk，未覆盖线上重试退避或完整错误分类。

## 本期无实质改动(折叠)

- NVIDIA/gpu-operator
- NVIDIA/nvidia-container-toolkit
- NVIDIA/gpu-driver-container
- NVIDIA/k8s-device-plugin
- kubernetes-sigs/dra-driver-nvidia-gpu
- NVIDIA/dcgm-exporter
- NVIDIA/DCGM
- NVIDIA/mig-parted

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=NVIDIA/gpu-operator sha=e54aec53e2fce0e8958866ec5e282b8e6ded45b5 branch=main release=v26.7.3 scanned=2027-01-01 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=ff29e97a55e63ee3a8ac2775ef43ad0e7147f90b branch=main release=v1.20.3 scanned=2027-01-01 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2027-01-01 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c1969123a5d3b48578b2f624871eed5b0a2273a3 branch=main release=v0.20.2 scanned=2027-01-01 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e branch=main release=v0.5.1 scanned=2027-01-01 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2027-01-01 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2027-01-01 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=c4993058a795437d109fe7b0c50df7e423ab7eae branch=main release=v0.15.2 scanned=2027-01-01 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=5bd7698fd655edc138ba7ff7aaeac750b8332d24 branch=main release=v0.18.13 scanned=2027-01-01 -->
