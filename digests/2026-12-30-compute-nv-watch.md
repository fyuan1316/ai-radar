# NVIDIA 算力栈 diff 雷达 2026-12-30

## 摘要

- GPU Operator 扩展 NVIDIADriver 状态，新增匹配节点数，并细化 DCGM Exporter pod-label allowlist 的默认语义，ClusterPolicy/GPUCluster CRD 发生字段说明变更。
- NVIDIA DRA 驱动把动态 MIG 回滚的占用判断从“按设备名”改为“按 MIG spec”，同时仅在 Kubernetes <1.36 时要求 `gpuResourcesEnabledOverride`，显示 DRA extended resource 路径逐步取代并行 device-plugin 配置。
- KAI Scheduler 修正 GPU 显存分数的整数向上取整，并扩展 DRA claim 生命周期、pipelined reclaim 和 GPU 分配缓存逻辑，调度实现继续向 DRA 原生资源模型收敛。

## 当日重要改变

- NVIDIA/gpu-operator [API/CRD变更] `NVIDIADriverStatus` 新增 `assignedNodeCount`，并新增 `Nodes` print column，可观察匹配 GPU 节点数量。证据文件 `api/nvidia/v1alpha1/nvidiadriver_types.go`、CRD YAML。https://github.com/NVIDIA/gpu-operator/compare/f314cf5bdefdca6d13f3b0dba9a2d5a805f7f376...ade32539a2d52096820cb6be7d500b1d10bffb83
- NVIDIA/gpu-operator [API/CRD变更] `DCGMExporterSpec.podLabelAllowlistRegex` 的空列表语义改为受 exporter allowlist/config file 影响，避免把“空”一概解释为全量标签。证据文件 `api/nvidia/v1/clusterpolicy_types.go`。https://github.com/NVIDIA/gpu-operator/compare/f314cf5bdefdca6d13f3b0dba9a2d5a805f7f376...ade32539a2d52096820cb6be7d500b1d10bffb83
- kubernetes-sigs/dra-driver-nvidia-gpu [架构方向] Helm 校验按 Kubernetes 版本启用 `gpuResourcesEnabledOverride`，1.36+ 默认使用 DRA extended resources。证据文件 `deployments/helm/dra-driver-nvidia-gpu/templates/validation.yaml`。https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/a805ca59f4c16d3f44a2d9e85b620eb72799de0b...a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e
- kubernetes-sigs/dra-driver-nvidia-gpu [新能力] 动态 MIG 完成 claim 的匹配依据改为 MIG spec tuple，而不是 claim 持有的设备名。证据文件 `cmd/gpu-kubelet-plugin/device_state.go`。https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/a805ca59f4c16d3f44a2d9e85b620eb72799de0b...a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e

## NVIDIA/gpu-operator: f314cf5b -> ade32539

- 比较 / 最新 Release: ahead=23，files=79，v26.7.3。https://github.com/NVIDIA/gpu-operator/compare/f314cf5bdefdca6d13f3b0dba9a2d5a805f7f376...ade32539a2d52096820cb6be7d500b1d10bffb83

### AI 总结重点（源码 diff 为据）

- `NVIDIADriverStatus` 增加可选 `AssignedNodeCount *int32`，控制器在最近一次 reconcile 统计被 nodeSelector 匹配并分配给该 Driver 的 GPU 节点，统计不依赖 driver pod readiness，并暴露为 kubectl `Nodes` 列。

<details><summary>代码依据 api/nvidia/v1alpha1/nvidiadriver_types.go</summary>

```diff
+ // AssignedNodeCount is the number of GPU-present nodes matched by nodeSelector
+ // and assigned to this NVIDIADriver during the last reconciliation, regardless
+ // of driver pod readiness.
+ AssignedNodeCount *int32 `json:"assignedNodeCount,omitempty"`
+ //+kubebuilder:printcolumn:name="Nodes",type=integer,JSONPath=`.status.assignedNodeCount`
```
</details>

- `DCGMExporterSpec.podLabelAllowlistRegex` 的文档和 CRD 描述补充了 exporter allowlist/config file 的优先语义，空数组不再脱离配置上下文地代表“所有 pod labels”，这会影响指标标签基数控制。

<details><summary>代码依据 api/nvidia/v1/clusterpolicy_types.go</summary>

```diff
- // Empty means all pod labels are included.
+ // When pod labels are enabled, an empty list includes all labels unless an
+ // exporter allowlist or config file is supplied through env or args.
+ // With a custom config file, set the allowlist there or provide it explicitly.
```
</details>

### 后续发展方向 [AI]

- Operator 的状态面从 condition 扩展到节点覆盖范围，便于产品侧展示驱动部署对象的实际作用域。证据只覆盖状态字段与 CRD 展示列，未见更高层告警或容量策略改动。
- DCGM 指标标签配置开始显式处理多来源 allowlist，后续演进更可能围绕指标基数和自定义 exporter 配置兼容。证据只覆盖字段语义，未见指标名本身变化。

## kubernetes-sigs/dra-driver-nvidia-gpu: a805ca59 -> a624b6ac

- 比较 / 最新 Release: ahead=4，files=9，v0.5.1。https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/a805ca59f4c16d3f44a2d9e85b620eb72799de0b...a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e

### AI 总结重点（源码 diff 为据）

- `rollbackPartiallyPreparedMIGDevices` 先从 `perGPUAllocatable` 解析设备类型，只有动态 MIG 才进入销毁流程。`deleteMigDevIfExistsAndNotUsedByCompletedClaim` 遍历已完成 claim 的设备，将其解析为动态 MIG 后按 `MigSpecTuple` 比较，因此设备重命名或 canonical name 差异不会误删同规格 MIG。

<details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

```diff
- ms, err := NewMigSpecTupleFromCanonicalName(devname)
+ device := s.perGPUAllocatable.GetAllocatableDevice(devname)
+ if device == nil { ... continue }
+ if device.Type() != MigDynamicDeviceType { continue }
+ if err := s.deleteMigDevIfExistsAndNotUsedByCompletedClaim(device.MigDynamic.Tuple(), devname, completedClaims); err != nil {
```
</details>

```diff
- if slices.Contains(names, dname) { return nil }
+ held := s.perGPUAllocatable.GetAllocatableDevice(name)
+ if held != nil && held.Type() == MigDynamicDeviceType && *held.MigDynamic.Tuple() == *ms { return nil }
```

- Helm validation 将版本条件写入模板，仅在 `<1.36.0-0` 且启用 GPU 资源时阻止默认配置。Kubernetes 1.36+ 的 DRA extended resource 默认开启，旧版本仍可通过 feature gate 或 override 使用。

<details><summary>代码依据 deployments/helm/dra-driver-nvidia-gpu/templates/validation.yaml</summary>

```diff
- if and .Values.resources.gpus.enabled (not .Values.gpuResourcesEnabledOverride)
+ if and .Values.resources.gpus.enabled (not .Values.gpuResourcesEnabledOverride) (semverCompare "<1.36.0-0" .Capabilities.KubeVersion.Version)
```
</details>

### 后续发展方向 [AI]

- DRA 驱动正在把 extended resource 兼容层变成按 Kubernetes 版本自动启用的默认路径，device-plugin 并行部署的必要性下降。证据只覆盖 Helm gate 与 MIG 回滚，未见 device-plugin 仓代码删除。
- MIG 回滚从字符串身份转向规格身份，表明动态切分状态管理更依赖资源对象语义。证据只覆盖回滚和 completed claim 检查，未见分配算法变化。

## kai-scheduler/KAI-Scheduler: 99b45246 -> e8d834cf

- 比较 / 最新 Release: ahead=43，files=205，v0.18.13。https://github.com/kai-scheduler/KAI-Scheduler/compare/99b4524625d2d0ddd25991f58ac826be5585e725...e8d834cf4f407a9f452a163094076fe7c2256d14

### AI 总结重点（源码 diff 为据）

- `getGpuMemoryFractionalOnNode` 由浮点 `math.Ceil` 改为整数 `(memory*100+total-1)/total`，并对未知 GPU 总显存返回 0，消除 0.55 在部分显存规格上的浮点误差导致的 0.56 取整。

<details><summary>代码依据 pkg/scheduler/api/node_info/gpu_sharing_node_info.go</summary>

```diff
- exactFraction := float64(memory) / float64(ni.MemoryOfEveryGpuOnNode)
- return math.Ceil(exactFraction*100) / 100
+ if total <= 0 { return 0 }
+ return float64((memory*100+total-1)/total) / 100
```
</details>

- `draPlugin` 新增按 Pod UID 记录 extended claims、按 tracker generation 复用 allocator 的状态，配合 pending claim assume/rollback，减少每次 filter 重新构造 DRA allocator 的成本，并让隐式 claim 的生命周期进入调度会话状态。

<details><summary>代码依据 pkg/scheduler/plugins/dynamicresources/dynamicresources.go</summary>

```diff
+ existingExtendedClaimsByPod map[types.UID]types.NamespacedName
+ allocator structured.Allocator
+ allocatorTask common_info.PodID
+ allocatorGeneration uint64
```
</details>

### 后续发展方向 [AI]

- GPU 共享调度同时强化数值稳定性和 DRA claim 缓存，方向是把 GPU fractional allocation 与原生 DRA 生命周期放入同一套调度状态机。证据只覆盖 scheduler 内部实现，未见 Kubernetes API schema 变化。
- reclaim 逻辑新增 pipelined 与 non-pipelined 资源分批建模，说明抢占边界开始区分已进入 pipeline 的任务。证据只覆盖实现文件和测试提交，未展开完整 reclaim 策略。

## NVIDIA/nvidia-container-toolkit: ff29e97a -> ff29e97a

- 无新实质改动，Release v1.20.3。

## NVIDIA/gpu-driver-container: 7f473201 -> 7f473201

- 无新实质改动。

## NVIDIA/k8s-device-plugin: d13ca272 -> c1969123

- 本期无实质改动（仅 bump/CI/merge）。

## NVIDIA/dcgm-exporter: 517dd340 -> 517dd340

- 无新实质改动，Release 4.10.0。

## NVIDIA/DCGM: 1af5aebc -> 1af5aebc

- 无新实质改动。

## NVIDIA/mig-parted: 63604ab0 -> c4993058

- 本期无实质改动（仅 bump/CI/merge）。

## 扫描锚点

<!-- ANCHOR repo=NVIDIA/gpu-operator sha=ade32539a2d52096820cb6be7d500b1d10bffb83 branch=main release=v26.7.3 scanned=2026-12-30 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=ff29e97a55e63ee3a8ac2775ef43ad0e7147f90b branch=main release=v1.20.3 scanned=2026-12-30 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-30 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c1969123a5d3b48578b2f624871eed5b0a2273a3 branch=main release=v0.20.2 scanned=2026-12-30 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e branch=main release=v0.5.1 scanned=2026-12-30 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-30 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2026-12-30 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=c4993058a795437d109fe7b0c50df7e423ab7eae branch=main release=v0.15.2 scanned=2026-12-30 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=e8d834cf4f407a9f452a163094076fe7c2256d14 branch=main release=v0.18.13 scanned=2026-12-30 -->
