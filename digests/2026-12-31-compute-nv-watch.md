# NVIDIA 算力栈 diff 雷达 2026-12-31

## 摘要

- GPU Operator 将 GPUCluster DaemonSet 的 `podSecurityContext.runAsNonRoot` 约束写入 CRD 校验，明确 DRA kubelet plugin 及其 init container 需要 root。
- GPU Operator 调整自定义 DCGM 指标 ConfigMap 挂载路径，使 kubelet 投影更新可以被运行中的 exporter 重新加载。
- KAI Scheduler 的回收排序改为优先按运行状态和启动时间比较，并补充 PodGroup 运行态缓存。该仓库属于 NVIDIA 生态调度实现，本期未见 NVIDIA device-plugin、DRA 或驱动代码变化。

## 当日重要改变

- NVIDIA/gpu-operator [API/CRD变更] `GPUClusterSpec.Daemonsets` 新增 CEL 校验，禁止新配置将 `podSecurityContext.runAsNonRoot` 设为 true，以适配 DRA kubelet plugin。证据见 `api/nvidia/v1alpha1/gpucluster_types.go` 与生成 CRD。https://github.com/NVIDIA/gpu-operator/commit/e54aec53e2fce0e8958866ec5e282b8e6ded45b
- NVIDIA/gpu-operator [新能力] `TransformDCGMExporter` 同时挂载目录路径和旧的 `subPath` 路径，并把 `DCGM_EXPORTER_COLLECTORS` 指向目录中的文件，使 ConfigMap 更新投影到运行中的 exporter。https://github.com/NVIDIA/gpu-operator/commit/e54aec53e2fce0e8958866ec5e282b8e6ded45b

## NVIDIA/gpu-operator: ade32539 -> e54aec53

- 比较 / 最新 Release：`ade32539a2d52096820cb6be7d500b1d10bffb83 -> e54aec53e2fce0e8958866ec5e282b8e6ded45b`，ahead=4，Release=v26.7.3。https://github.com/NVIDIA/gpu-operator/compare/ade32539a2d52096820cb6be7d500b1d10bffb83...e54aec53e2fce0e8958866ec5e282b8e6ded45b

### AI 总结重点（源码 diff 为据）

- `GPUClusterSpec.Daemonsets` 增加 `XValidation`，当新对象把 `podSecurityContext.runAsNonRoot` 设为 true 时拒绝配置，同时允许旧对象保持原值以便迁移。注释说明 DRA kubelet plugin 和 init containers 必须以 root 运行，错误配置会使对象保持 NotReady。

<details><summary>代码依据 api/nvidia/v1alpha1/gpucluster_types.go</summary>

```diff
- // by the GPUCluster controller.
+ // by the GPUCluster controller. Leave podSecurityContext.runAsNonRoot unset or false.
+ // The DRA kubelet plugin and its init containers require root.
+ // Existing configurations with runAsNonRoot set to true stay NotReady until corrected.
+ // +kubebuilder:validation:XValidation:rule="!self.?podSecurityContext.?runAsNonRoot.orValue(false) || oldSelf.?podSecurityContext.?runAsNonRoot.orValue(false)",optionalOldSelf=true,message="podSecurityContext.runAsNonRoot must be false or unset because the DRA kubelet plugin and its init containers require root"
  Daemonsets nvidiav1.DaemonsetsSpec `json:"daemonsets,omitempty"`
```

</details>

- `TransformDCGMExporter` 不再只使用 `subPath` 挂载自定义 CSV。它新增目录挂载并把 exporter 的 collectors 环境变量指向目录文件，同时将用户仍配置旧路径的环境变量改写到新路径，利用 kubelet 的目录投影支持运行中重载。

<details><summary>代码依据 controllers/object_controls.go</summary>

```diff
- metricsConfigVolMount := corev1.VolumeMount{Name: "metrics-config", ReadOnly: true, MountPath: MetricsConfigMountPath, SubPath: MetricsConfigFileName}
- obj.Spec.Template.Spec.Containers[0].VolumeMounts = append(obj.Spec.Template.Spec.Containers[0].VolumeMounts, metricsConfigVolMount)
+ // The kubelet updates the CSV in the directory mount so the exporter can reload it.
+ obj.Spec.Template.Spec.Containers[0].VolumeMounts = append(obj.Spec.Template.Spec.Containers[0].VolumeMounts,
+   corev1.VolumeMount{Name: "metrics-config", ReadOnly: true, MountPath: consts.DCGMExporterMetricsConfigDir},
+   corev1.VolumeMount{Name: "metrics-config", ReadOnly: true, MountPath: consts.DCGMExporterOldMetricsConfigPath, SubPath: MetricsConfigFileName})
...
- setContainerEnv(&(obj.Spec.Template.Spec.Containers[0]), "DCGM_EXPORTER_COLLECTORS", MetricsConfigMountPath)
+ customCollectorsPath = filepath.Join(consts.DCGMExporterMetricsConfigDir, MetricsConfigFileName)
+ setContainerEnv(&(obj.Spec.Template.Spec.Containers[0]), "DCGM_EXPORTER_COLLECTORS", customCollectorsPath)
```

</details>

### 后续发展方向 [AI]

- GPU Operator 正把 DRA 运行前提直接固化到 GPUCluster API 的可验证约束中，DRA operand 的安全上下文将成为集群配置兼容性的一部分。证据只覆盖本期 GPUCluster CRD hunk，未见 DRA 资源模型或分片策略变化。
- DCGM 自定义指标从一次性文件挂载转向可热更新的目录投影，监控配置变更不再必然触发 exporter Pod 重建。证据只覆盖 Operator 的挂载与环境变量重写，未见 dcgm-exporter 端指标语义变化。

## kai-scheduler/KAI-Scheduler: e8d834cf -> a3e9b51a

- 比较 / 最新 Release：`e8d834cf4f407a9f452a163094076fe7c2256d14 -> a3e9b51a004ce2029c92463a81b46fb81c73b716`，ahead=8，Release=v0.18.13。https://github.com/kai-scheduler/KAI-scheduler/compare/e8d834cf4f407a9f452a163094076fe7c2256d14...a3e9b51a004ce2029c92463a81b46fb81c73b716

### AI 总结重点（源码 diff 为据）

- `PodGroupInfo` 新增 `hasRunningPod` 缓存和 `HasRunningPod()`，按 Pod phase 判断是否存在 Running Pod。`JobOrderFn` 与 `VictimOrderFn` 的兜底比较改用 `jobAgeFallback`，先区分运行中任务，再按 `LastStartTimestamp` 比较，最后回退创建时间排序。

<details><summary>代码依据 pkg/scheduler/framework/session_plugins.go</summary>

```diff
- return jobOrderCreationFallback(l, r)
+ return jobAgeFallback(l, r)
...
+func jobAgeFallback(l, r interface{}) bool {
+ lv, rv := l.(*podgroup_info.PodGroupInfo), r.(*podgroup_info.PodGroupInfo)
+ lStarted, rStarted := lv.HasRunningPod(), rv.HasRunningPod()
+ if lStarted != rStarted { return lStarted }
+ if lStarted {
+   lStart, rStart := startedAt(lv), startedAt(rv)
+   if !lStart.Equal(rStart) { return lStart.Before(rStart) }
+ }
+ return jobOrderCreationFallback(l, r)
+}
```

</details>

### 后续发展方向 [AI]

- 回收决策正在从单纯创建时间排序转向结合运行状态和最近启动时间，代码证据只覆盖 KAI 的通用调度回收路径，未见 NVIDIA GPU 资源模型或 DRA API 改动。

## 本期无实质改动（折叠）

- NVIDIA/nvidia-container-toolkit
- NVIDIA/gpu-driver-container
- NVIDIA/k8s-device-plugin
- kubernetes-sigs/dra-driver-nvidia-gpu
- NVIDIA/dcgm-exporter
- NVIDIA/DCGM
- NVIDIA/mig-parted

## 扫描锚点（机器可读，勿手改）

<!-- ANCHOR repo=NVIDIA/gpu-operator sha=e54aec53e2fce0e8958866ec5e282b8e6ded45b branch=main release=v26.7.3 scanned=2026-12-31 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=ff29e97a55e63ee3a8ac2775ef43ad0e7147f90b branch=main release=v1.20.3 scanned=2026-12-31 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-31 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c1969123a5d3b48578b2f624871eed5b0a2273a3 branch=main release=v0.20.2 scanned=2026-12-31 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=a624b6ac73a97dfb4a2fc9fab2b5aa19967f3b7e branch=main release=v0.5.1 scanned=2026-12-31 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-31 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2026-12-31 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=c4993058a795437d109fe7b0c50df7e423ab7eae branch=main release=v0.15.2 scanned=2026-12-31 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=a3e9b51a004ce2029c92463a81b46fb81c73b716 branch=main release=v0.18.13 scanned=2026-12-31 -->
