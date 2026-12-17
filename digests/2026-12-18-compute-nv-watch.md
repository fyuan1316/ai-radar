# NVIDIA 算力栈 diff 雷达 2026-12-18

## 摘要
- **dra-driver-nvidia-gpu 给每个节点固定发布一个 admin 设备 `gpu-admin`,并新增 DeviceClass `admin.gpu.nvidia.com`(#1673 / #1724)**。用途是让 DCGM Exporter 这类监控组件通过 DRA 拿到本节点全部 GPU:
  - 设备不消耗 counter,所以 MIG、VFIO 已占用的 GPU 不会挡住它。
  - CDI 为节点上每个 minor 号写一个 `/dev/nvidia<N>` 字符设备节点(major 195),绑到 vfio-pci 的 GPU 也包括在内。
  - 请求必须带 `adminAccess: true`。webhook 在创建 claim 时拒绝,kubelet plugin 在 Prepare 时再拒一次。
  - 同一区间删掉了 `PassthroughSupport` 与 `NVMLDeviceHealthCheck` 的互斥(#1681):NVML 健康监控在 VFIO 切驱动前后会 Suspend/Resume。另外,致命的整卡 XID 现在会给这张卡上所有 MIG 设备打 `NoSchedule`。
- **KAI-Scheduler 的 hami-core 模式在驱动 ≥ R615 的节点上改用驱动原生的 cgroup 显存限制(#2923)**:binder 读节点标签 `nvidia.com/cuda.driver-version.full`。major ≥ 615 时只注入 `NVIDIA_GPU_MEMORY_REQUEST/LIMIT`(单位 MiB),不再 `LD_PRELOAD` libvgpu.so。低版本驱动仍回退到 HAMi-core;Pod 注解 `kai-resource-isolator.io/cgroup-fallback: "false"` 可以禁止回退,让 bind 直接失败。同一区间还有三项改动:新增 `nodeaffinity` 打分插件,默认插件列表里暂时没有它;eviction 失败时回滚依赖它的 placement;CDI 探测改为读 ClusterPolicy CRD 的 schema 默认值,不再依赖版本标签。
- **k8s-device-plugin**:
  - Helm 新增 `mps.disableMPS`:置 true 时不部署 MPS control daemon,也不挂 MPS 目录。如果 `config.map` 里还有 `replicas > 1` 的 MPS 配置,模板渲染直接失败。
  - GFD 新增 `--node-feature-owner-refs`,默认值是 `daemonset,pod`(和旧行为一致)。设为 `node` 后,NodeFeature 跟随节点的生命周期,卸载 DaemonSet 不会清掉 GPU 标签。

## 当日重要改变
- kubernetes-sigs/dra-driver-nvidia-gpu [新能力] 新增 `cmd/gpu-kubelet-plugin/admin.go`。三条 ResourceSlice 生成路径(split、combined 和非 DynamicMIG 的 `publishResources`)都无条件追加 `type: admin` 设备 `gpu-admin`,没有 feature gate。Helm 新增 `templates/deviceclass-admin.yaml`(`admin.gpu.nvidia.com`)。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1673 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1724
- kubernetes-sigs/dra-driver-nvidia-gpu [弃用/移除] `pkg/featuregates/featuregates.go` 删除了 `ValidateFeatureGates` 中"PassthroughSupport 与 NVMLDeviceHealthCheck 互斥"的约束。至此,12-16 期 #1714 删掉的两条和本期这条加起来,VFIO 相关的 gate 互斥已全部移除。 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1681
- kai-scheduler/KAI-Scheduler [默认行为变化] hamicore binder 按节点驱动版本选择显存隔离方式。驱动 ≥ R615 时不再注入 `CUDA_DEVICE_MEMORY_LIMIT` 和 `LD_PRELOAD`,改为注入 `NVIDIA_GPU_MEMORY_REQUEST/LIMIT`。webhook 给 4 个 env 都挂上 optional ConfigMap 引用。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2923
- NVIDIA/k8s-device-plugin [新能力/配置面] 新增 `internal/lm/ownerrefs.go` 和 flag `--node-feature-owner-refs`(环境变量 `GFD_NODE_FEATURE_OWNER_REFS`,Helm 值 `gfd.nodeFeatureOwnerRefs`)。新增 Helm 值 `mps.disableMPS`,并配了渲染期校验。 https://github.com/NVIDIA/k8s-device-plugin/pull/2231 https://github.com/NVIDIA/k8s-device-plugin/pull/2237 https://github.com/NVIDIA/k8s-device-plugin/pull/1178

其他信号核对:
- `[API/CRD变更]`:helper 在 4 个仓都没有命中 API/CRD 路径。`api/nvidia/v1/clusterpolicy_types.go` 所在的 gpu-operator 本期没有新提交。KAI 只读取 ClusterPolicy CRD 的 `spec.cdi.enabled` 默认值,没有改 vendored 类型。
- `[版本跨档]`:未命中。9 个仓的 Release 与上期一致:gpu-operator v26.7.3、toolkit v1.20.3、device-plugin v0.20.2、dra-driver v0.5.1、dcgm-exporter 4.10.0、mig-parted v0.15.2。KAI 按 releases 列表取最大 semver 仍是 v0.19.2。

## kubernetes-sigs/dra-driver-nvidia-gpu: 86fdd414 -> a805ca59
- 比较: 86fdd414e2ad4cba6414fc47abd1d67feeab3f13 -> a805ca59 | ahead=24 | files=98 | Release: v0.5.1
- 主要 PR:https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1673 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1724 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1681 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1722 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1720 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1708 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1717 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1691 、https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1672
- 已核对 compare 的全部 24 个提交标题:被 helper 滤掉的只有 grpc 1.85.0→1.85.1、gomega 1.43→1.45 两个依赖 bump 及其 Merge。#1699 只修改 DRA orientation skill 文档。

### AI 总结重点(源码 diff 为据)
- **新增 admin 设备,是一个"节点级、不占资源"的 DRA 设备**:
  - `adminDevice()` 只带 `type=admin` 属性,没有 capacity,也没有 `ConsumesCounters`。三条 slice 生成路径都无条件追加它:`generateSplitResourceSlices` 从 G+1 个 slice 变为 G+2 个,`generateCombinedResourceSlices` 和 `publishResources` 也各加一个。
  - Prepare 时由 `getAdminDevices` 从 allocation 结果重建。这个设备不写进 checkpoint,所以重启后的重复 Prepare 也会重新附加。
  - CDI 侧由 `getAdminDeviceSpec`(cdi.go)为 `nvpci.GetGPUs()` 数出的每个 minor 写一个字符设备节点(`Type: "c", Major: 195, FileMode 0666`)。`CreateClaimSpecFile` 在有 admin 设备时也生成 common edits(驱动库挂载);#1724 把这部分 common edits 移到 spec 级别。
  - 注释说明了设计意图:这些设备节点"不需要在宿主机上存在",所以绑到 vfio-pci 的 GPU 换回 nvidia 驱动后,容器无需重建就能用上。文档另说明,admin 设备不含 `/dev/nvidia-caps`,非特权容器里看不到 MIG 设备。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/admin.go / driver.go / cdi.go</summary>

  ```diff
  +const AdminDeviceName = "gpu-admin"
  +const nvidiaGPUDeviceMajor = 195
  +// adminDevice returns the admin device for the ResourceSlice. It does not
  +// consume counters.
  +func adminDevice() resourceapi.Device {
  +	return resourceapi.Device{
  +		Name: AdminDeviceName,
  +		Attributes: map[resourceapi.QualifiedName]resourceapi.DeviceAttribute{
  +			"type": {StringValue: ptr.To(AdminDeviceType)},
  +		},
  +	}
  +}
  ...
  +	for minor := range len(gpus) {
  +		path := fmt.Sprintf("/dev/nvidia%d", minor)
  +		dspec.ContainerEdits.DeviceNodes = append(dspec.ContainerEdits.DeviceNodes, &cdispec.DeviceNode{
  +			Path:     path,
  +			HostPath: filepath.Join(cdi.devRoot, path),
  +			Type:     "c",
  +			Major:    nvidiaGPUDeviceMajor,
  +			Minor:    int64(minor),
  ...
  +	gpuslices = append(gpuslices, resourceslice.Slice{Devices: []resourceapi.Device{adminDevice()}})
  ...
  +	resourceSlice.Devices = append(resourceSlice.Devices, adminDevice())
  ...
  -	if requiresNVIDIADeviceNodes(preparedDevices) {
  +	if requiresNVIDIADeviceNodes(preparedDevices) || len(adminDevices) > 0 {
  ```
  </details>
- **admin 设备有两层准入**。DeviceClass 无法强制 `adminAccess`,所以做了两处拦截:
  - webhook 新增 `validateAdminDeviceClassRequests`:`exactly` 请求用到 `admin.gpu.nvidia.com` 却没有 `adminAccess` 时拒绝;`firstAvailable` 子请求一律不能用这个 class。
  - kubelet 侧 `validateAdminAccessRequest` 在 allocation 结果里看到 `gpu-admin` 而没有 admin access 时报错。
  - Kubernetes 本身还要求命名空间带 `resource.kubernetes.io/admin-access: "true"` 标签,这一点来自文档。
  <details><summary>代码依据 cmd/webhook/main.go / cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  +		if request.Exactly != nil && request.Exactly.DeviceClassName == AdminDeviceClassName && !ptr.Deref(request.Exactly.AdminAccess, false) {
  +			errs = append(errs, fmt.Errorf("request %q at %s uses DeviceClass %s without adminAccess", ...))
  +		}
  +		for j, subRequest := range request.FirstAvailable {
  +			if subRequest.DeviceClassName == AdminDeviceClassName {
  ...
   		if r.AdminAccess == nil || !*r.AdminAccess {
  +			if r.Device == AdminDeviceName {
  +				return fmt.Errorf("claim %s requests device %s without admin access, which is not supported", ...)
  +			}
  ```
  </details>
- **admin claim 不再触发 time-slicing reset(#1722)**:
  - `unprepareDevices` 原来按 `GpuUUIDs()` 遍历;现在改为按 `Gpus()` 遍历,先用 `preparedClaimDeviceHasAdminAccess` 跳过 admin access 持有的 GPU,理由是 admin access 不能带 config。
  - "GPU 仍被其他 claim 占用就跳过 reset"的判断原来只在 `isConsumableSharesEnabled` 时生效,现在无条件执行。原因是没开 consumable shares 时,一块 GPU 也可能同时被普通 claim 和 admin claim 持有。
  - 修复前,DCGM Exporter 的 claim 释放时会把业务 Pod 正在用的 GPU 的 time-slice 重置为默认值。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
  -			for _, gpuUUID := range group.Devices.GpuUUIDs() {
  -				if isConsumableSharesEnabled(s.config) && isGpuUUIDInUseByOtherClaims(checkpoint, claimUID, gpuUUID) {
  +			for _, device := range group.Devices.Gpus() {
  +				gpuUUID := device.Gpu.Info.UUID
  +				// Admin access cannot carry a config, so it never changed the GPU.
  +				if preparedClaimDeviceHasAdminAccess(pc, device.Gpu.Device.DeviceName) {
  +					continue
  +				}
  +				if isGpuUUIDInUseByOtherClaims(checkpoint, claimUID, gpuUUID) {
  ```
  </details>
- **NVML 健康监控与 VFIO 直通可以同时开启(#1681)**:
  - `ValidateFeatureGates` 删除了互斥检查。
  - 新增 `device_health_session.go`,把 NVML 会话生命周期拆成 `RegisterEvents / Start / Suspend / Resume / Stop`,event set 放在 `sessionMu` 下。`DeviceState.withNVMLHealthSuspended` 在 VFIO 切驱动前 Suspend,用 defer 保证 Resume。
  - `NewDriver` 给 monitor 注入了 `shouldRegisterGPU`:正在切驱动、或当前没绑在 nvidia 驱动上的 GPU 不注册。
  - 原来 `deviceHealthMonitor` 接口上的 `IsEventNonFatal` 改为入队前算好的 `DeviceHealthEvent.NonFatal`,接口新增 `IsMonitored(PCIBusID)`。
  - 文档说明了一个代价:暂停期间的 XID 不会被 NVML 回放,这期间相关设备报 `Unknown`。
  <details><summary>代码依据 pkg/featuregates/featuregates.go / cmd/gpu-kubelet-plugin/driver.go / device_state.go</summary>

  ```diff
  -	if Enabled(PassthroughSupport) && Enabled(NVMLDeviceHealthCheck) {
  -		return fmt.Errorf("feature gate %s is currently mutually exclusive with %s", PassthroughSupport, NVMLDeviceHealthCheck)
  -	}
  ...
  -	IsEventNonFatal(event *DeviceHealthEvent) bool
  +	IsMonitored(PCIBusID) bool
  ...
  +			deviceHealthMonitor.shouldRegisterGPU = func(busID PCIBusID) bool {
  +				if manager.isDriverSwitchInflight(busID) {
  +					return false
  +				}
  +				boundDriver, err := getDriver(pciDevicesPath, busID)
  ...
  +				return boundDriver == nvidiaDriver
  ...
  +func (s *DeviceState) withNVMLHealthSuspended(runGroup func() error) error {
  +	if monitor := s.nvmlHealthMonitor; monitor != nil {
  +		if err := monitor.Suspend(); err != nil {
  +			return err
  +		}
  +		defer monitor.Resume()
  +	}
  +	return runGroup()
  +}
  ```
  </details>
- **整卡致命 XID 会传播到 MIG 设备**。
  - 之前:整卡 XID 只给 full-GPU 设备打 taint;只发布 MIG 的 GPU 上,这个 XID 被直接忽略(旧文档的 Limitations 写明了这一点)。
  - 现在:`DeviceHealthEvent` 新增 `ParentXID = !NonFatal`,致命的整卡 XID 把这张卡上的 static/dynamic MIG 设备一并收进同一批事件。`AllocatableDevice` 新增独立字段 `parentXID`,销毁 dynamic MIG 实例时只清除实例级 XID,父级故障保留。
  - 非致命的整卡 XID 仍只影响 full-GPU 设备。VFIO 设备不受影响,因为 XID 来自 nvidia 驱动。(device_health.go 的 hunk 被截断,未覆盖全部。)
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_health.go / allocatable.go</summary>

  ```diff
  +	// ParentXID distinguishes a fatal full-GPU fault from a fault that
  +	// can be cleared when a concrete Dynamic MIG device is destroyed.
  +	ParentXID bool
  ...
  +		healthEvent.ParentXID = !healthEvent.NonFatal
  +		for _, device := range devices {
  +			switch device.Type() {
  +			case GpuDeviceType:
  +				if device.Gpu.UUID != parentUUID {
  +					continue
  +				}
  +			case MigStaticDeviceType, MigDynamicDeviceType:
  +				if !healthEvent.ParentXID {
  +					continue
  +				}
  +			default:
  +				// XIDs are errors of the nvidia driver, which a
  +				// passthrough device does not use.
  +				continue
  ...
  +	// parentXID holds the first fatal XID from the whole GPU. Keep it
  +	// separate so clearing an instance-local XID during Dynamic MIG
  +	// teardown does not clear the parent fault.
  +	parentXID *resourceapi.DeviceTaint
  ```
  </details>
- **ComputeDomain 的三处修复**:
  - **#1720**:`initCheckpoint` 发现 checkpoint 里的 bootID 与当前不一致(节点重启过)时,如果 IMEX 不是 host-managed,会先 `deleteNodeLabel(computeDomainLabelKey)`(超时 20s,失败即启动失败、靠重启重试),然后才重写 checkpoint。修复前,节点重启后会残留旧 ComputeDomain 标签。
  - **#1708**:`updateStatus` 原来把 `ProgressDeadlineExceeded` 放在 switch 分支里,只有存在 outdated 守护进程时才会判到;现在移到 switch 之外。即使最后一批 Pod 都已经是新 revision,只要超了 deadline 仍会报出。
  - **#1717**:两个 IMEX daemon 模板加了 `GRPC_DNS_RESOLVER=native`,`/etc/hosts` 有记录时不再持续发 A/AAAA 查询。
  <details><summary>代码依据 cmd/compute-domain-kubelet-plugin/device_state.go / cmd/compute-domain-controller/computedomaindaemonset.go / templates/compute-domain-daemon.tmpl.yaml</summary>

  ```diff
  +				if !s.config.imexConfig.EffectiveHostManaged() {
  +					patchCtx, cancel := context.WithTimeout(ctx, 20*time.Second)
  +					err := s.computeDomainManager.deleteNodeLabel(patchCtx, computeDomainLabelKey)
  ...
  -		case len(plan.stalled) > 0:
  -			rollout.Reason, rollout.Message = "ProgressDeadlineExceeded", ...
  +	// The last batch can miss the deadline after every pod has picked up the revision.
  +	if len(plan.stalled) > 0 {
  +		rollout.Reason, rollout.Message = "ProgressDeadlineExceeded", ...
  ...
  +        - name: GRPC_DNS_RESOLVER
  +          value: native
  ```
  </details>
- **Helm(#1691)**:kubelet plugin 的 init container 原来把 `privileged: true` 硬编码在模板里,现在改为读 `kubeletPlugin.containers.init.securityContext`(默认值仍是 `privileged: true`),并接上 `resources`。默认行为不变,但可以收紧权限了。
  <details><summary>代码依据 deployments/helm/dra-driver-nvidia-gpu/templates/kubeletplugin.yaml / values.yaml</summary>

  ```diff
         securityContext:
  -          privileged: true
  +          {{- if .Values.kubeletPlugin.containers.init.securityContext }}
  +          {{- toYaml .Values.kubeletPlugin.containers.init.securityContext | nindent 10 }}
  +          {{- end }}
  +        resources:
  +          {{- toYaml .Values.kubeletPlugin.containers.init.resources | nindent 10 }}
  ...
  -      securityContext: {}
  +      securityContext:
  +        privileged: true
  ```
  </details>

### 后续发展方向 [AI]
- DRA driver 在补齐"device-plugin 时代节点级监控组件"的迁移路径。以前 DCGM Exporter 靠特权容器加 hostPath 访问 GPU。现在多了一种方式:通过 `adminAccess` claim 拿到节点上全部 GPU,并且不会被 DynamicMIG(不再发布 full GPU)或 VFIO 占用挡住。mig.md 的文档改动也点名了 "monitoring or validation components use the admin device"。证据边界:gpu-operator 和 dcgm-exporter 的 GitHub 代码搜索都没有命中 `admin.gpu.nvidia.com`(搜索索引可能滞后),消费方尚未落地。
- 12-16 的 #1714 加上本期的 #1681,VFIO、DynamicMIG、健康检查三个 gate 之间的互斥已全部移除。0.6 的定位很明确:同一节点上混跑虚机直通、MIG 和容器,同时保留健康 taint。本期证据只覆盖代码和文档,还没有 e2e(#1672 的 bats 只把 Healthy 用例改成在真实 GPU 上跑)。

## kai-scheduler/KAI-Scheduler: c9e7442e -> 99b45246
- 比较: c9e7442e1a11e40cb64921c868ab509c36808525 -> 99b45246 | ahead=4 | files=25 | Release: v0.19.2
- 提交:https://github.com/kai-scheduler/KAI-Scheduler/pull/2923 、https://github.com/kai-scheduler/KAI-Scheduler/pull/2825 、https://github.com/kai-scheduler/KAI-Scheduler/pull/2650 、https://github.com/kai-scheduler/KAI-Scheduler/pull/2843 (4 条 `.changes` fragment 均已与 patch 对上)

### AI 总结重点(源码 diff 为据)
- **hamicore binder 按驱动版本二选一隔离方式(#2923)**:
  - `PreBind` 里原来的 `calculateCudaDeviceMemoryLimit` 改为 `calculateAllocatedMemoryMib`,返回 int64。
  - 新增 `nodeSupportsDriverMemoryLimit`:取节点标签 `nvidia.com/cuda.driver-version.full` 的 major 版本,和 `minDriverMemoryLimitMajor = 615` 比较。
  - 满足条件时只写 `NVIDIA_GPU_MEMORY_REQUEST` 和 `NVIDIA_GPU_MEMORY_LIMIT`(相等,单位 MiB)后直接返回;否则走 HAMi-core 路径,写 `CUDA_DEVICE_MEMORY_LIMIT=<N>m` 和 `LD_PRELOAD=/usr/local/vgpu/libvgpu.so`。
  - 旧代码只写 `CUDA_DEVICE_MEMORY_LIMIT`,不写 `LD_PRELOAD`,由 webhook 注入的 ConfigMap 引用补齐。
  - 节点标签缺失时视为不支持,回退 HAMi-core;标签值无法解析时 bind 直接报错。
  - Pod 注解 `kai-resource-isolator.io/cgroup-fallback=false` 让本该回退的 bind 失败。
  - 注释写明:R615 是 NVIDIA 驱动对 cgroup GPU 显存限制(CUDA 13.4 / NVML SetMemoryLimits_v1)的要求,参考 toolkit 1.20.1 的 release notes。
  <details><summary>代码依据 pkg/binder/plugins/hamicore/hami_core.go</summary>

  ```diff
  +	minDriverMemoryLimitMajor = 615
  +	libvgpuPath               = "/usr/local/vgpu/libvgpu.so"
  +	cgroupFallbackAnnotation  = "kai-resource-isolator.io/cgroup-fallback"
  ...
  -	fractionalData.EnvVars[common.CudaDeviceMemoryLimit] = cudaDeviceMemoryLimit
  +	if useDriverLimit {
  +		limit := strconv.FormatInt(allocatedMemoryMib, 10)
  +		fractionalData.EnvVars[common.NvidiaGPUMemoryRequest] = limit
  +		fractionalData.EnvVars[common.NvidiaGPUMemoryLimit] = limit
  +		return nil
  +	}
  ...
  +	if !allowed {
  +		return fmt.Errorf("node %q cannot enforce NVIDIA cgroup GPU memory limits (%s=%s, requires major >= %d) and %s=false", ...)
  +	}
  +	fractionalData.EnvVars[common.CudaDeviceMemoryLimit] = fmt.Sprintf("%dm", allocatedMemoryMib)
  +	fractionalData.EnvVars[common.LDPreload] = libvgpuPath
  ...
  +	major, err := strconv.Atoi(majorStr)
  +	if err != nil {
  +		return false, fmt.Errorf("invalid %s label value %q", cudaDriverVersionFullLabel, raw)
  +	}
  +	return major >= minDriverMemoryLimitMajor, nil
  ```
  </details>
- webhook `HamiCore.Mutate` 原来只注入 `CUDA_DEVICE_MEMORY_LIMIT` 一个 env。现在 `CUDA_DEVICE_MEMORY_LIMIT`、`NVIDIA_GPU_MEMORY_REQUEST`、`NVIDIA_GPU_MEMORY_LIMIT`、`LD_PRELOAD` 都以 `Optional: true` 的 ConfigMapKeyRef 注入,由 binder 填哪个就生效哪个。
  <details><summary>代码依据 pkg/admission/webhook/v1alpha2/hamicore/hamicore.go</summary>

  ```diff
  -	common.AddEnvVarToContainer(containerRef.Container, v1.EnvVar{
  -		Name: common.CudaDeviceMemoryLimit,
  +	for _, name := range []string{
  +		common.CudaDeviceMemoryLimit,
  +		common.NvidiaGPUMemoryRequest,
  +		common.NvidiaGPUMemoryLimit,
  +		common.LDPreload,
  +	} {
  +		common.AddEnvVarToContainer(containerRef.Container, optionalConfigMapEnv(name, capabilitiesConfigMapName))
  +	}
  ```
  </details>
- **CDI 自动探测不再读版本标签(#2650)**:
  - `IsGPUOperatorCDIEnabled` 原来要求 ClusterPolicy 的 `app.kubernetes.io/version` 标签 ≥ v25.10.0,并且 `spec.cdi.enabled` 显式为 true。
  - 现在由 `clusterPolicyCDIEnabledByDefault` 读 `clusterpolicies.nvidia.com` CRD storage 版本里 `spec.cdi.enabled` 的 schema default。未设置的 `enabled` 取这个默认值。默认值为 false(旧 operator)时,还要求 `spec.cdi.default=true`。
  - CRD 读取失败时按"默认关"处理。operator 的 ClusterRole 已有 CRD 的 get/list 权限(`deployments/kai-scheduler/templates/rbac/operator.yaml`,HEAD 核对),不需要额外 RBAC。
  <details><summary>代码依据 pkg/operator/operands/common/gpu_operator.go</summary>

  ```diff
  -	if nvidiaClusterPolicy.Spec.CDI.Enabled != nil && *nvidiaClusterPolicy.Spec.CDI.Enabled {
  -		gpuOperatorVersion, found := nvidiaClusterPolicy.Labels[gpuOperatorVersionLabelName]
  -		if found && semver.Compare(gpuOperatorVersion, gpuOperatorVersionDefaultCDIDeprecated) >= 0 {
  +	enabledByDefault := clusterPolicyCDIEnabledByDefault(ctx, readerClient)
  +	enabled := ptr.Deref(nvidiaClusterPolicy.Spec.CDI.Enabled, enabledByDefault)
  +	if enabledByDefault {
  +		return enabled, nil
  +	}
  +	return enabled && ptr.Deref(nvidiaClusterPolicy.Spec.CDI.Default, false), nil
  ...
  +		enabled := version.Schema.OpenAPIV3Schema.Properties["spec"].Properties["cdi"].Properties["enabled"]
  ```
  </details>
- **新增 `nodeaffinity` 打分插件(#2825)**:
  - 复用 upstream `nodeaffinity.NodeAffinity` 的 PreScore/Score。`scalePreferredScore` 先把原始得分按 preferred 权重总和映射到 `0..MaxHighDensity` 的整数档,用 ceil,保证任何匹配都至少有 1 档、高于 Topology;再乘以 `scores.K8sPlugins`。
  - 插件已在 `InitDefaultPlugins` 注册,但 e2e 注释说明默认插件列表在 `kai-scheduler/api` 模块里,目前只有在 SchedulingShard 的 `spec.plugins` 里显式开启才会生效(e2e 用的 priority 是 1350)。
  <details><summary>代码依据 pkg/scheduler/plugins/nodeaffinity/nodeaffinity.go / test/e2e/.../preferred_node_affinity_specs.go</summary>

  ```diff
  +	tiers := math.Ceil(float64(scores.MaxHighDensity) * float64(raw) / float64(total))
  +	if tiers > float64(scores.MaxHighDensity) {
  +		tiers = float64(scores.MaxHighDensity)
  +	}
  +	return tiers * scores.K8sPlugins
  ...
  +			// The default plugin list lives in kai-scheduler/api. Until that module is bumped,
  +			// the scheduler only scores preferred node affinity when the shard lists the plugin.
  +			Expect(feature_flags.EnableNodeAffinity(ctx, testCtx)).To(Succeed())
  ```
  </details>
- **eviction 失败后的回滚(#2843)**:
  - 之前:`commitEvict` 失败时只 unevict 本任务;`Commit` 把错误存进 `err` 后继续执行,后面依赖被驱逐节点空出资源的 allocate/pipeline 照样提交。
  - 现在:失败的错误用 `errors.Join` 累积。新增 `rollbackFailedEviction`,把落在 `eviction.previousNode` 上的后续 pipeline/allocate 操作逐个 `undoOperation`,再撤销这次 eviction;更早已成功的 eviction 保持 `IsVirtualStatus=false`。`defer s.clearOperations()` 保证每条退出路径都会清理。
  <details><summary>代码依据 pkg/scheduler/framework/statement.go</summary>

  ```diff
  -			if err = s.commitEvict(taskInfo, evictOp); err != nil {
  +			if err := s.commitEvict(taskInfo, evictOp); err != nil {
  +				commitErr = errors.Join(commitErr, err)
  +				if err := s.rollbackFailedEviction(i, evictOp); err != nil {
  +					return errors.Join(commitErr, err)
  +				}
  ...
  +		case allocateOperation:
  +			dependsOnEviction = dependsOnEviction || placement.nextNode == eviction.previousNode.Name
  ...
  +		if dependsOnEviction {
  +			if err := s.undoOperation(i); err != nil {
  ```
  </details>

### 后续发展方向 [AI]
- KAI 的 GPU 分数共享在把显存隔离从"用户态 CUDA hook(HAMi-core libvgpu)"迁到"驱动原生 cgroup 限制"。R615 以上的节点完全绕开 LD_PRELOAD,HAMi-core 退为老驱动的兼容路径。这和 hami-watch 跟踪的 HAMi-core 路线是此消彼长的关系。证据边界:只看了 binder/webhook 的 diff,没有核实 toolkit 侧如何消费 `NVIDIA_GPU_MEMORY_LIMIT`(KAI 代码注释引用了 toolkit 1.20.1 release notes)。
- CDI 探测改为读 CRD schema,说明 KAI 不想再跟着 gpu-operator 的版本标签走,改为按"能力是否存在"判断,对 OpenShift 这类自带版本标签策略的发行版更稳。

## NVIDIA/k8s-device-plugin: 8c016868 -> d13ca272
- 比较: 8c0168688f50333f8216c9a878a790ce8c256720 -> d13ca272 | ahead=9 | files=18 | Release: v0.20.2
- PR:https://github.com/NVIDIA/k8s-device-plugin/pull/2231 、https://github.com/NVIDIA/k8s-device-plugin/pull/2236 、https://github.com/NVIDIA/k8s-device-plugin/pull/2237 、https://github.com/NVIDIA/k8s-device-plugin/pull/1178 、https://github.com/NVIDIA/k8s-device-plugin/commit/b9945f2808

### AI 总结重点(源码 diff 为据)
- **GFD 的 NodeFeature owner 改为可配置**:
  - `NodeConfig` 新增 `OwnerRefs cli.StringSlice`(flag `--node-feature-owner-refs`,环境变量 `GFD_NODE_FEATURE_OWNER_REFS`,默认 `daemonset,pod`),可选值为 `node`、`daemonset`/`ds`、`pod`。
  - 原来写死在 `NewOutputer` 里的 `getOwnerReferences`(DaemonSet + Pod)被删除,新增 `lm.ResolveOwnerReferences`,在 `start()` 中先解析好再传给 `NewOutputer`。
  - 行为差异:如果来源里含 `node`,任何一个 owner 解析失败都会让 GFD 启动失败(避免节点删除后 NodeFeature 变成孤儿);不含 `node` 时沿用旧行为,只打 Warning。
  - 只配 `node` 时,卸载或重装 DaemonSet 不会触发 NodeFeature 的 GC,节点上的 GPU 标签会保留。
  - RBAC:HEAD 上 `role.yml` 的 ClusterRole 本来就有 nodes get。
  <details><summary>代码依据 internal/flags/node.go / internal/lm/ownerrefs.go / internal/lm/output.go</summary>

  ```diff
  +		&cli.StringSliceFlag{
  +			Name:        "node-feature-owner-refs",
  +			Value:       cli.NewStringSlice("daemonset", "pod"),
  +			EnvVars:     []string{"GFD_NODE_FEATURE_OWNER_REFS"},
  +		},
  ...
  +		ownerRef, err := resolveOwnerReference(ctx, client, nodeConfig, source)
  +		if err != nil {
  +			// Without the node owner the NodeFeature would be orphaned when the node is deleted.
  +			if slices.Contains(sources, ownerRefNode) {
  +				return nil, err
  +			}
  +			klog.Warningf("Failed to resolve owner references: %v", err)
  ...
  +	return &metav1.OwnerReference{APIVersion: "v1", Kind: "Node", Name: node.Name, UID: node.UID}, nil
  ...
  -	ownerRefs, err := getOwnerReferences(context.TODO(), clientSets.Core, nodeConfig.Namespace, nodeConfig.PodName)
  -	if err != nil {
  -		// Log the error but continue without owner references.
  -		klog.Warningf("Failed to resolve owner references: %v", err)
  -	}
  ```
  </details>
- **Helm 新增 `mps.disableMPS`(默认 false)**:
  - 为 true 时,`daemonset-mps-control-daemon.yml` 整体不渲染;device-plugin 容器去掉 `MPS_ROOT` env,也不挂 `mps-shm`、`mps-root` 两个卷。
  - 新增 helper `configMapRequestsMPS`,判断逻辑与 device-plugin 一致:任一 `sharing.mps.resources[].replicas > 1` 即视为请求 MPS。`validation.yml` 在 disableMPS 与 MPS 配置同时出现时 `fail`。
  - 注释强调 false 并不会主动开启 MPS。
  <details><summary>代码依据 deployments/helm/nvidia-device-plugin/templates/*.yml</summary>

  ```diff
  -{{- if .Values.devicePlugin.enabled }}
  +{{- if and .Values.devicePlugin.enabled (not .Values.mps.disableMPS) }}
  ...
  +        {{- if not .Values.mps.disableMPS }}
             - name: mps-shm
               mountPath: /dev/shm
             - name: mps-root
               mountPath: /mps
  +        {{- end }}
  ...
  +{{- if and .Values.devicePlugin.enabled .Values.mps.disableMPS (eq (include "nvidia-device-plugin.configMapRequestsMPS" . | trim) "true") }}
  +{{- $error = printf "%s\n'mps.disableMPS' is set to true, but at least one entry in 'config.map' enables MPS sharing." $error }}
  ```
  </details>
- README 补充了一条说明:`volume-mounts` 策略在 `hostUsers: false` 的 Pod 中不可用(源设备 `/dev/null` 无法做 ID 映射),建议改用 `cdi-cri`(issue 2193)。这与 12-16 期 toolkit v1.20.3 修复 userns CDI 是同一条线。
  <details><summary>代码依据 README.md</summary>

  ```diff
  +  **NOTE**: This strategy does not work in pods that use a user namespace (`hostUsers: false`):
  +  ... we recommend using the
  +  `cdi-cri` strategy.
  ```
  </details>

### 后续发展方向 [AI]
- device-plugin 栈在增加可裁剪项:关掉 MPS 可以减少一个特权 DaemonSet 和 hostPath,NodeFeature 跟随节点则让标签不受 DaemonSet 重装影响。这些都偏向"与 DRA 栈共存、按节点切换"的运维场景,呼应 12-16 期 gpu-operator 的按节点选栈。证据边界:没有看到 gpu-operator 侧把这两个值接进 ClusterPolicy。

## NVIDIA/nvidia-container-toolkit: 9e546dbd -> ff29e97a
- 比较: 9e546dbd9b909f516a4d9b0760c49c88fe1206c3 -> ff29e97a | ahead=2 | files=2 | Release: v1.20.3
- 提交:https://github.com/NVIDIA/nvidia-container-toolkit/compare/9e546dbd9b909f516a4d9b0760c49c88fe1206c3...ff29e97a55e63ee3a8ac2775ef43ad0e7147f90b

### AI 总结重点(源码 diff 为据)
- `internal/lookup/root.New` 现在对非空的 `o.Root` 先做 `filepath.Clean`,再派生 `DevRoot`。修复的问题是:driver root 带尾部 `/`(例如 `/run/nvidia/driver/`)时,`GetDriverLibDirectories` 会返回相对路径。新增的测试用例断言,带 `/` 后缀时仍返回 `/usr/lib64` 这样的绝对路径。
  <details><summary>代码依据 internal/lookup/root/root.go</summary>

  ```diff
  +	if o.Root != "" {
  +		o.Root = filepath.Clean(o.Root)
  +	}
   	if o.DevRoot == "" {
   		o.DevRoot = o.Root
   	}
  ```
  </details>

## 本期无实质改动(折叠)
- NVIDIA/gpu-operator:f314cf5b,无新提交
- NVIDIA/gpu-driver-container:7f473201,无新提交
- NVIDIA/dcgm-exporter:517dd340,无新提交
- NVIDIA/DCGM:1af5aebc,无新提交
- NVIDIA/mig-parted:d360ee8e -> 63604ab0,只有 2 个提交(go-nvlib 0.13.0→0.14.0 的 dependabot bump 及其 Merge),非 vendor 改动只有 go.mod/go.sum,已逐条核对标题

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/DCGM sha=1af5aebcfd6ba86c99088ef3d3cb3c8041b36c54 branch=master release=— scanned=2026-12-18 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-18 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=7f473201285335081cb2e5f06a616b3619a37630 branch=main release=— scanned=2026-12-18 -->
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=f314cf5bdefdca6d13f3b0dba9a2d5a805f7f376 branch=main release=v26.7.3 scanned=2026-12-18 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=d13ca27205b553c90918cf781df6b2d14802996f branch=main release=v0.20.2 scanned=2026-12-18 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=63604ab08282e905f78c0e5ea10b575da1065d3f branch=main release=v0.15.2 scanned=2026-12-18 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=ff29e97a55e63ee3a8ac2775ef43ad0e7147f90b branch=main release=v1.20.3 scanned=2026-12-18 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=99b4524625d2d0ddd25991f58ac826be5585e725 branch=main release=v0.19.2 scanned=2026-12-18 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=a805ca59f4c16d3f44a2d9e85b620eb72799de0b branch=main release=v0.5.1 scanned=2026-12-18 -->
