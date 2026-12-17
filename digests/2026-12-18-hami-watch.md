# HAMi diff 雷达 2026-12-18

## 摘要
- **HAMi 集中清理"写了但不生效"的启动参数和 chart 值,三处会让旧部署启动失败**:NVIDIA device plugin 删掉 5 个 flag(#3714);scheduler 删掉 21 个厂商资源名 flag(#3791),flagset 是 `ExitOnError`,还传这些 flag 的 scheduler 起不来;chart 删除 `devicePlugin.numaRefit.tlsInsecure`,NUMA refit 改成必须校验 TLS(#3777),values 里还留着这一项时 `helm` 渲染直接 fail。同时 scheduler 启动时校验默认调度策略和 `--node-lock-timeout`(#3780/#3761)。升级前要检查 `extraArgs` 和 values。
- **调度器改为按"厂商+设备 ID"记账(#3743),superpod 容量估算连续补了 9 个口径**:引入 `deviceKey{vendor,id}` 和 `matchesDevice`,混合厂商节点上不同厂商的设备 ID 撞车时,不再互相扣用量。superpod 容量估算现在会排除不健康卡和被 cordon 的卡,并计入 ephemeral-storage、节点 Pod 数上限、sidecar、Job 剩余 completions、当前节点的 cordon 状态。Neuron 这类按核掩码记账的设备改为在设备副本上重放真实放置来计数(`countMaskDevicePods`)。
- **多厂商允许设备数为 0(`nvidia.com/gpu: 0` 之类)**:webhook 新增 `containerUsesDevice`,数量为 0 不再触发"已指定节点即拒绝",也不再注入 runtimeClass;8 个厂商在节点注册注解为空时不再报错,改为返回空列表,调度器得以清掉缓存里已不存在的卡(#3735)。webhook 另外把 3 个调度器专用注解加入防伪造名单(#3763)。HAMi-core 17 个提交(free 走哈希地址索引,Vulkan layer 做 NULL 防护、加锁快照、fork 安全)还没进 HAMi 镜像,HAMi 的 libvgpu 只升到 2e78e24(#493)。

## 当日重要改变
- Project-HAMi/HAMi [弃用/移除] NVIDIA device plugin 删掉 `--node-name`/`--device-split-count`/`--device-memory-scaling`/`--device-cores-scaling`/`--resource-name` 及对应 env,chart 文档写明再传会导致启动失败,应改用 `devices.nvidia.*`。证据:`cmd/device-plugin/nvidia/vgpucfg.go`(-32)、`charts/hami/values.yaml`。https://github.com/Project-HAMi/HAMi/pull/3714
- Project-HAMi/HAMi [弃用/移除] scheduler 删除 cambricon/mthreads/enflame/metax/kunlun 五家共 21 个资源名 flag(例如 `--mthreads-name`、`--sgpu-topology-aware`),默认值移到变量声明。通过 `scheduler.extraArgs` 传这些 flag 会报 unknown flag,启动失败。证据:`pkg/scheduler/config/config.go`、`pkg/device/*/config.go`。https://github.com/Project-HAMi/HAMi/pull/3791
- Project-HAMi/HAMi [弃用/移除] chart 删除 `devicePlugin.numaRefit.tlsInsecure`(原默认 true),它被加入 `$removedFields`,values 里还设着就渲染失败。开启 numaRefit 时必须提供 caFile、caSecret、schedulerEndpoint 三者之一,或者使用 chart 管理的 scheduler TLS;默认挂载 scheduler 的 TLS secret 作为 CA。证据:`charts/hami/templates/_helpers.tpl`、`daemonsetnvidia.yaml`。https://github.com/Project-HAMi/HAMi/pull/3777
- 未命中 `[API/CRD变更]`、`[架构方向]`、`[新能力]`(没有新增 package)、`[版本跨档]`(Release 仍为 v2.11.1)。

## Project-HAMi/HAMi: 8e4b75ae -> 44bc9527
- 比较:https://github.com/Project-HAMi/HAMi/compare/8e4b75ae6084c8831988361556264e6eb4478802...44bc95274fef60046d863e8a69f9dbbf027fa612 | ahead=49 | files=85 | Release: v2.11.1(未变)
- 取数说明:helper 的 patch 节选只给到 `superpod.go`。全部 48 个非测试源文件和 chart 文件的 patch 都用 compare API 补拉,逐文件读过。全部提交标题也用 compare API 核对过:被 helper 当依赖升级滤掉的 bump 中,值得一提的只有 libvgpu `f698bbe`→`2e78e24`(#3755),其余是 nvidia-container-toolkit 1.20.3、ginkgo 2.37.0、benchmark 镜像和 Actions 的版本升级。

### AI 总结重点(源码 diff 为据)
- **删除 NVIDIA device plugin 的 5 个死 flag(#3714)**。`addFlags()` 删除 `node-name`、`device-split-count`(默认 2)、`device-memory-scaling`、`device-cores-scaling`、`resource-name` 五个 flag,以及 env `NodeName`/`DEVICE_SPLIT_COUNT`/`DEVICE_MEMORY_SCALING`/`DEVICE_CORES_SCALING`。PR 说明讲明这些值早就由 device config 和 `NODE_NAME` 决定,flag 没有任何地方读取。`generateDeviceConfigFromNvidia` 读配置失败时,原来直接 `klog.Fatalf`(而且报错文案误写成 "ascend vnpu"),现在改为返回 error。**行为差异**:只设了 env `DEVICE_SPLIT_COUNT` 的部署不受影响,因为 env 本来就不生效;在 `extraArgs` 里写了这些 flag 的部署会启动失败。https://github.com/Project-HAMi/HAMi/pull/3714
  <details><summary>代码依据 cmd/device-plugin/nvidia/vgpucfg.go</summary>

  ```diff
  -		&cli.UintFlag{
  -			Name:    "device-split-count",
  -			Value:   2,
  -			Usage:   "the number for NVIDIA device split",
  -			EnvVars: []string{"DEVICE_SPLIT_COUNT"},
  -		},
  ...
  -		klog.Fatalf("failed to load ascend vnpu config file %s: %v", *plugin.ConfigFile, err)
  +		return devcfg, fmt.Errorf("failed to load device config file %s: %w", *plugin.ConfigFile, err)
  ```
  </details>
- **scheduler 的 `GlobalFlagSet()` 不再调用 cambricon/mthreads/enflame/metax/kunlun 的 `ParseConfig`(#3791)**。5 个包里的 `ParseConfig` 函数都已删除,资源名默认值移到 `var` 初始化(例如 `MthreadsResourceCount = "mthreads.com/vgpu"`),运行时仍由 `Init*Device(config)` 用 device config 覆盖。flagset 是 `flag.ExitOnError`,所以传旧 flag 会直接退出进程。ascend/hygon/iluvatar/nvidia 四家的 `ParseConfig` 保留。https://github.com/Project-HAMi/HAMi/pull/3791
  <details><summary>代码依据 pkg/scheduler/config/config.go / pkg/device/enflame/config.go</summary>

  ```diff
   	fs := flag.NewFlagSet(os.Args[0], flag.ExitOnError)
   	ascend.ParseConfig(fs)
  -	cambricon.ParseConfig(fs)
   	hygon.ParseConfig(fs)
   	iluvatar.ParseConfig(fs)
   	nvidia.ParseConfig(fs)
  -	mthreads.ParseConfig(fs)
  -	enflame.ParseConfig(fs)
  -	metax.ParseConfig(fs)
  -	kunlun.ParseConfig(fs)
  ...
  -	EnflameResourceNameDRSGCU         string
  +	EnflameResourceNameDRSGCU         = "enflame.com/drs-gcu"
  -	// Legacy flag alias for backward compatibility.
  -	fs.StringVar(&EnflameResourceNameDRSGCU, "enflame-vgcu-resource-name", "enflame.com/drs-gcu", ...)
  ```
  </details>
- **NUMA refit 回调 scheduler 时必须校验 TLS(#3777)**。values 删除 `numaRefit.tlsInsecure: true`,DaemonSet 不再注入 `HAMI_SCHEDULER_TLS_INSECURE`。新增 `$numaRefitCASecret` 推导:用户没给 caFile 或 caSecret 时,如果启用了 admissionWebhook,并且 scheduler 证书由 patch job 或 cert-manager 管理,就挂载 `hami-vgpu.scheduler.tls` secret。patch job 签发的证书用 `ca` 键,cert-manager 签发的用 `ca.crt` 键,secret 的 `items` 只投影这一个键。如果四种来源都没有,`_helpers.tpl` 直接 `fail`。https://github.com/Project-HAMi/HAMi/pull/3777
  <details><summary>代码依据 charts/hami/templates/device-plugin/daemonsetnvidia.yaml / _helpers.tpl</summary>

  ```diff
  -            {{- if .tlsInsecure }}
  -            - name: HAMI_SCHEDULER_TLS_INSECURE
  -              value: "true"
  -            {{- end }}
  ...
  +  {{- else if and (not .Values.devicePlugin.numaRefit.schedulerEndpoint) .Values.scheduler.admissionWebhook.enabled (or .Values.scheduler.patch.enabled .Values.scheduler.certManager.enabled) }}
  +    {{- $numaRefitCASecret = include "hami-vgpu.scheduler.tls" . }}
  +    {{- if and .Values.scheduler.patch.enabled (not .Values.scheduler.certManager.enabled) }}
  +      {{- $numaRefitCAKey = "ca" }}
  ...
  +  "devicePlugin.numaRefit.tlsInsecure" "caFile or caSecret"
  +    {{- fail "devicePlugin.numaRefit.enabled requires caFile, caSecret, schedulerEndpoint, or chart-managed scheduler TLS" -}}
  ```
  </details>
- **scheduler 启动时校验默认策略和节点锁超时(#3780/#3761)**。新增 `validateSchedulerPolicies`,用 `util.IsValidNodeSchedulerPolicy`/`IsValidGPUSchedulerPolicy` 检查 `--node-scheduler-policy` 和 `--gpu-scheduler-policy`。原来拼错的策略会被当作 binpack 或 spread,对所有 Pod 生效且没有任何提示;现在直接启动失败。`--node-lock-timeout <= 0` 也拒绝启动,原因是超时为 0 时锁一加上就算过期。另外 cobra 设置 `SilenceErrors`/`SilenceUsage`,启动报错时不再打印整页用法说明(#3684)。https://github.com/Project-HAMi/HAMi/pull/3780 https://github.com/Project-HAMi/HAMi/pull/3761
  <details><summary>代码依据 cmd/scheduler/scheduler_options.go</summary>

  ```diff
  +	if config.NodeLockTimeout <= 0 {
  +		return fmt.Errorf("--node-lock-timeout must be positive, got %v", config.NodeLockTimeout)
  +	}
  +	if err := validateSchedulerPolicies(config.NodeSchedulerPolicy, device.GPUSchedulerPolicy); err != nil {
  ...
  +		return fmt.Errorf("--gpu-scheduler-policy must be binpack, spread, numa, mutex, topology-aware, or a comma-separated chain of them, got %q", gpuPolicy)
  ```
  </details>
- **设备记账按厂商隔离(#3743)**。`score.go` 新增 `deviceKey{vendor,id}`、`keyForDevice`、`matchesDevice`:`DeviceVendor` 为空的旧记录退回到用 `deviceTypeMatches(Type)` 比对。`fitInDevices`、峰值用量快照(`snapshotPeakUsage`/`updatePeakUsage`/`applyPeakUsage`,map 的键从 `string` 改为 `deviceKey`)、`nodesUsageFrom` 里把 Pod 用量回填到设备、NUMA refit 的 `releaseContainerUsage`,原来都用 `d.Device.ID == uuid` 匹配,现在都带上厂商。`buildNodeUsage` 给缺 `DeviceVendor` 的设备补上所属 map 的厂商 key。MIG 相关分支(`allocationsByGPU`、把 MIG 设备标为不健康)只作用于 NVIDIA 设备。**行为差异**:同一节点上两家设备 ID 相同(新增测试 `vendor_id_collision_test.go`)时,原来会把 A 厂商的用量扣到 B 厂商卡上,甚至把 B 厂商卡误标为 MIG 不健康。https://github.com/Project-HAMi/HAMi/pull/3743
  <details><summary>代码依据 pkg/scheduler/score.go / scheduler.go</summary>

  ```diff
  +type deviceKey struct {
  +	vendor string
  +	id     string
  +}
  +func matchesDevice(d *device.DeviceUsage, vendor, id string) bool {
  +	if d.ID != id {
  +		return false
  +	}
  +	if d.DeviceVendor != "" {
  +		return d.DeviceVendor == vendor
  +	}
  +	return deviceTypeMatches(d.Type, vendor)
  +}
  ...
  -							if allocations := allocationsByGPU[udevice.UUID]; len(allocations) > 0 {
  +							if allocations := allocationsByGPU[udevice.UUID]; devType == nvidia.NvidiaGPUDevice && len(allocations) > 0 {
  ```
  </details>
- **superpod 容量估算 `countFittingPods`/`hostResourceFitLimits` 补齐口径(#3722/#3725/#3736/#3758/#3759/#3760/#3767/#3724)**:
  - 跳过 `!Health` 的设备,以及厂商后端 `CordonedDevices()` 返回的被 cordon 设备。为此 `devices.go` 新增接口 `device.CordonAware`,nvidia、amd、googletpu 三家实现。
  - 宿主资源上限新增 `allocatable[pods]` 减去已占 Pod 数;Pod 申请了 ephemeral-storage 时按剩余存储做除法。
  - `singleSuperpodPodRequest` 把 sidecar(restartable init)的设备数计入后续 init 和 app 阶段,不再简单取 app 总和与 init 最大值中的较大者。
  - Job 的副本数从 `Parallelism` 改为 `jobActivePods`,即 `min(parallelism, completions-succeeded)`。
  - `collectSuperpodCapacities` 用 `s.currentNode()` 读取节点最新的 `Unschedulable`,原来读的是缓存快照。
  - 实现 `CoreMaskAccounting` 的后端(Neuron)请求核时,改走 `countMaskDevicePods`:在设备 DeepCopy 上反复调用 `allocateInitContainers`/`allocateAppContainers` 模拟放置,直到第一次放不下为止,取代原来"总核数减已用核数再除"的算术估算。
  https://github.com/Project-HAMi/HAMi/pull/3724 https://github.com/Project-HAMi/HAMi/pull/3767
  <details><summary>代码依据 pkg/scheduler/superpod.go</summary>

  ```diff
  +		if backend, ok := device.GetDevices()[deviceType].(device.CordonAware); ok {
  +			cordoned = backend.CordonedDevices(node.Node.Annotations)
  +		}
  +		if _, ok := device.GetDevices()[deviceType].(device.CoreMaskAccounting); ok && demand.cores > 0 {
  +			fittingPods = min(fittingPods, countMaskDevicePods(node, pod, resourceRequests, deviceType, hostFitLimit))
  +			continue
  +		}
  ...
  -			if ds == nil || ds.Device == nil ||
  +			if ds == nil || ds.Device == nil || !ds.Device.Health ||
  ...
  +		if quantity, ok := allocatable[corev1.ResourcePods]; ok {
  +			limit = max(quantity.Value()-usedPodsByNode[nodeID], 0)
  +		}
  ...
  +	active := int64(*job.Spec.Parallelism)
  +	if job.Spec.Completions != nil {
  +		active = min(active, int64(*job.Spec.Completions)-int64(job.Status.Succeeded))
  +	}
  ```
  </details>
- **设备数为 0 时视为"不用设备"(#3738/#3764/#3778/#3782/#3785)**。webhook 新增 `containerUsesDevice`,调用后端的 `GenerateResourceRequests`,`Nums > 0` 才算用设备。原来只要 Pod 写了资源名,哪怕数量为 0,也会触发"已有 nodeName 就 Denied",并被计入 isolated(不允许 privileged);现在数量为 0 不触发这两条。nvidia 的 `requestsGPU`、amd 的 `requestsCard`、ascend 的 `count.IsZero()` 让数量为 0 的 Pod 不被注入 runtimeClass。ENPU 仍然要求每个容器恰好 1 个设备。metax sGPU、mthreads、awsneuron、enflame DRS 遇到数量为 0 也直接放行,不再报 "must be greater than 0"。https://github.com/Project-HAMi/HAMi/pull/3738 https://github.com/Project-HAMi/HAMi/pull/3785
  <details><summary>代码依据 pkg/scheduler/webhook.go / pkg/device/nvidia/device.go</summary>

  ```diff
  -		if pod.Spec.NodeName != "" {
  +		if pod.Spec.NodeName != "" && usesDevice {
  ...
  +func containerUsesDevice(dev device.Devices, ctr *corev1.Container) bool {
  +	request, err := dev.GenerateResourceRequests(ctr)
  +	return err != nil || request.Nums > 0
  +}
  ...
  -	if hasResource {
  +	if hasResource && dev.requestsGPU(ctr) {
  ```
  </details>
- **节点注册注解为空不再报错,调度器借此清掉过期设备(#3735)**。ascend、biren、hygon、iluvatar、kunlun vdevice、vastai 的 `GetNodeDevices` 在设备列表为空时,原来 `return ..., errors.New("no gpu found on node")`,现在返回 `nil` 错误。enflame 在没有卡、也没有 profile 时同样返回空列表,但只要上报了 profile,profile 无效时仍然拒绝。按 enflame 补丁里的注释("No cards is a valid report: it lets the scheduler drop the cached ones"),原来返回错误时,调度器会保留上一次缓存的卡。https://github.com/Project-HAMi/HAMi/pull/3735
  <details><summary>代码依据 pkg/device/enflame/device.go / pkg/device/biren/device.go</summary>

  ```diff
  +	// No cards is a valid report: it lets the scheduler drop the cached ones.
  +	if len(spec.Devices) == 0 && (len(spec.Profiles) == 0 || maxSlice > 0) {
  +		return []*device.DeviceInfo{}, nil
  +	}
  ...
  -		return []*device.DeviceInfo{}, errors.New("no gpu found on node")
  +		return []*device.DeviceInfo{}, nil
  ```
  </details>
- **webhook 防伪造名单再加 3 个注解(#3763,Fixes #3679)**。`schedulerOwnedAnnotationKeys()` 增加 `util.AssignedTimeAnnotations`、`util.AllocationIDAnnotation`、`nvidia.MigAllocationsAnnotation`。按提交说明,对应 vgpu-time、vgpu-allocation-id、vgpu-mig-allocations,用户原来可以在创建或更新 Pod 时手写这些注解。这是多租户安全修复:伪造 MIG 分配注解,可能影响调度器的 MIG 预留记账。https://github.com/Project-HAMi/HAMi/pull/3763
  <details><summary>代码依据 pkg/scheduler/webhook.go</summary>

  ```diff
   		util.DeviceBindPhase,
  +		util.AssignedTimeAnnotations,
  +		util.AllocationIDAnnotation,
  +		nvidia.MigAllocationsAnnotation,
  ```
  </details>
- **调度打分修正(#3723/#3788/#3740/#3747)**:
  - `devices.go` 新增接口 `ScoringResourceRequests`。`DeviceListsScore.ComputeScore` 调用 AMD 的 `ScoringResources`,打分时显存和 CU 按 `Fit` 真实预订的量计算。原来按请求的百分比计算,没有按 RDNA WGP 取整,不写显存时也不会按整卡计。
  - kunlun `ScoreNode` 遇到非昆仑设备时改为 `continue`,原来是 `return 0`,混合厂商节点上的拓扑打分会被清零。
  - chart 的 `ENABLE_TOPOLOGY_SCORE` 从 `eq "topology-aware"` 改为在逗号链里查找 topology-aware,`mutex,topology-aware` 这样的组合策略也能上报 GPU 拓扑分。
  - device plugin 新增 `topologyScoreCache`。`hami.io/node-nvidia-score` 注解被删除或改写后,即使设备清单没变,也会重新 patch。
  https://github.com/Project-HAMi/HAMi/pull/3723 https://github.com/Project-HAMi/HAMi/pull/3788 https://github.com/Project-HAMi/HAMi/pull/3740 https://github.com/Project-HAMi/HAMi/pull/3747
  <details><summary>代码依据 pkg/scheduler/policy/gpu_policy.go / charts daemonsetnvidia.yaml / kunlun/device.go</summary>

  ```diff
  +		if resolver, ok := device.GetDevices()[container.Type].(device.ScoringResourceRequests); ok {
  +			requestedMemory, requestedCores := resolver.ScoringResources(ds.Device, container)
  ...
  -            {{- if eq (.Values.scheduler.defaultSchedulerPolicy.gpuSchedulerPolicy | default "spread")  "topology-aware" }}
  +            {{- if has "topology-aware" (splitList "," (nospace (.Values.scheduler.defaultSchedulerPolicy.gpuSchedulerPolicy | default "spread"))) }}
  ...
   		if !strings.Contains(dev.Type, KunlunGPUDevice) {
  -			return 0
  +			continue
  ```
  </details>
- **NVIDIA device plugin 的零散修复(#3733/#3752/#3720)**:
  - GB10:NVML 报不出显存,`TotalMemory==0`。`registeredMemoryMB` 原来据此把所有百分比请求算成 0 MB 并拒绝,MPS 也拒绝所有容器;现在退回到用 `PreConfiguredDeviceMemory`。
  - env `REPORT_NODE_CAPACITY` 降级为默认值,只在 nodeconfig 的 `reportnodecapacity` 为 nil 时生效。
  - remotegpu:`CheckHealth` 对 lupine server 节点删除 `seenRev` 记录,节点从 server 模式退回 client 后会重新注册。
  https://github.com/Project-HAMi/HAMi/pull/3733 https://github.com/Project-HAMi/HAMi/pull/3752 https://github.com/Project-HAMi/HAMi/pull/3720
  <details><summary>代码依据 nvinternal/plugin/util.go / server.go</summary>

  ```diff
  +	if card.TotalMemory == 0 && plugin.schedulerConfig.PreConfiguredDeviceMemory != nil && *plugin.schedulerConfig.PreConfiguredDeviceMemory > 0 {
  +		total = *plugin.schedulerConfig.PreConfiguredDeviceMemory
  +	}
  ...
  -	if os.Getenv("REPORT_NODE_CAPACITY") == "true" || os.Getenv("REPORT_NODE_CAPACITY") == "1" {
  +	if sConfig.NvidiaConfig.ReportNodeCapacity == nil &&
  +		(os.Getenv("REPORT_NODE_CAPACITY") == "true" || os.Getenv("REPORT_NODE_CAPACITY") == "1") {
  ```
  </details>
- **libvgpu 子模块 `f698bbe` → `2e78e24`(#3755)**。这一步只带上 HAMi-core #493:加载 module 前采样显存失败时打印告警(详见下节)。HAMi-core 本期的其余修复(#497/#499/#500/#502/#504)都在 2e78e24 之后,还没进 HAMi 镜像。https://github.com/Project-HAMi/HAMi/pull/3755
  <details><summary>代码依据 libvgpu</summary>

  ```diff
  -Subproject commit f698bbeedb0687d02e14e7363f4d97c5741fc1b4
  +Subproject commit 2e78e24c32f23f9cad42a0ddaa9f957ba5fd3f08
  ```
  </details>

### 后续发展方向 [AI]
- **HAMi 正在把"配置唯一来源"收敛到 device config 和 chart values,为下一个 minor 版本的破坏性升级做准备**。本期删除了 26 个 flag 和 1 个 chart 值,并新增启动期校验,方向一致:不再容忍静默失效的配置。chart 的 `$removedFields` 表已经很长,包括 hygon、metax、kunlun、nvidia 等旧值。**对我们产品的启示**:基于 HAMi 二次封装的部署脚本,升级前要先 grep `extraArgs` 里的厂商 flag 和 `numaRefit.tlsInsecure`。证据只覆盖 master diff,v2.11.x 发布分支是否回合这些改动未核实。
- **superpod 已从"能用"进入"算准"阶段**:健康、cordon、存储、Pod 数、sidecar、Job completions、核掩码重放,都是针对 gang 容量估算偏高的修补。`CordonAware` 由 nvidia/amd/googletpu 三家实现,说明单卡 cordon 正从"某几家后端各自在 `Fit` 里判断"上升为调度器层面的通用接口。证据边界:没有看到 ascend 实现 `CordonAware`,而 superpod 的主要场景是昇腾超节点,昇腾的 cordon 在 superpod 容量里目前不生效。
- **混合厂商同节点正在从边缘场景转为正式支持**。#3743 设备键带上厂商、kunlun 混合节点打分修复、数量为 0 放行,三者叠加,说明社区在修"一台节点上同时有多家加速卡,或 chart 模板把某家的数量写成 0"的真实部署问题。证据只覆盖调度器和 webhook,device plugin 侧没有对应改动。
- **HAMi-core 修复进入镜像仍比上期慢一拍**:本期只带上了 #493。Vulkan 的稳定性修复(#502/#504)要等下一次 libvgpu bump;而且 HEAD 的 `docker/Dockerfile` 仍然只拷 `libvgpu.so`(第 85 行),没有 `libvgpu_vk.so` 或 implicit layer,Vulkan 软切分仍然没有交付给用户。

## Project-HAMi/HAMi-core: f698bbee -> 83002261
- 比较:https://github.com/Project-HAMi/HAMi-core/compare/f698bbeedb0687d02e14e7363f4d97c5741fc1b4...830022619bb9c98e30fe7c32149a0ba1c84f2555 | ahead=17 | files=14 | Release: —
- 涉及的 PR:#493、#497、#499、#500、#502、#504。区分:以下都是 **HAMi 软切分(CUDA/Vulkan hook)** 路径,与 DRA 无关。

### AI 总结重点(源码 diff 为据)
- **释放显存时用哈希地址索引代替链表遍历(#500)**。`allocated_list` 新增 `buckets`/`bucket_count`,`allocated_list_entry` 新增 `bucket_next`。哈希函数是 murmur3 finalizer,最少 64 个桶;条目数超过桶数时重建索引并扩容为 2 的幂。`LIST_ADD`/`LIST_REMOVE` 同步维护索引。`remove_chunk`、`remove_chunk_only`、`remove_chunk_async` 改用 `allocated_list_find`,复杂度从 O(n) 降到均摊 O(1)。`calloc` 失败时退回遍历链表,并保持"同一地址返回最老条目"的语义不变。**产品影响**:持有大量显存分配块的进程,释放显存的耗时不再随分配数线性增长。https://github.com/Project-HAMi/HAMi-core/pull/500
  <details><summary>代码依据 src/allocator/allocator.h / allocator.c</summary>

  ```diff
  +    allocated_list_entry **buckets;
  +    size_t bucket_count;
  ...
  +static inline allocated_list_entry *allocated_list_find(allocated_list *list, CUdeviceptr address) {
  +    if (list->buckets == NULL) {
  +        for (e = list->head; e != NULL; e = e->next) {
  ...
  -    for (val = a_list->head; val != NULL; val = val->next) {
  -        if (val->entry->address == dptr) {
  +    allocated_list_entry *val = allocated_list_find(a_list, dptr);
  +    if (val != NULL) {
  ```
  </details>
- **Vulkan dispatch 表从"返回指针"改为"在锁内拷贝快照",锁改为按 PID 持有的原子锁(#504,含 3 个后续修复提交)**:
  - `hami_instance_lookup`/`hami_device_lookup` 返回的是裸指针,另一线程 unregister 并 `free` 后会出现 use-after-free。它们被替换为 `hami_instance_snapshot`/`hami_device_snapshot`,在锁内把整个结构体拷到调用方的栈上;`vkAllocateMemory`、`vkFreeMemory`、`vkGetMemoryFdKHR`、`DestroyInstance`、`DestroyDevice`、GIPA/GDPA 全部改用快照。
  - `pthread_mutex` 换成 `g_lock_owner`(值为 0 或持有者 PID)上的 CAS 自旋锁。fork 时父进程持锁,子进程看到的 owner 不是自己的 PID,可以直接接管,避免子进程死锁,也绕开了 `pthread_atfork` 注册失败的问题。
  - 链表写入都改为 `__atomic_store_n`,`free` 移到锁外。
  https://github.com/Project-HAMi/HAMi-core/pull/504
  <details><summary>代码依据 src/vulkan/dispatch.c / dispatch.h</summary>

  ```diff
  -static pthread_mutex_t g_lock = PTHREAD_MUTEX_INITIALIZER;
  +static uint32_t g_lock_owner = 0;
  ...
  +        if (cur == self) {
  +            sched_yield();
  +            continue;
  +        }
  +        if (__atomic_compare_exchange_n(&g_lock_owner, &cur, self, 0,
  ...
  -hami_device_dispatch_t *hami_device_lookup(VkDevice dev);
  +int hami_device_snapshot(VkDevice dev, hami_device_dispatch_t *out);
  ```
  </details>
- **Vulkan layer 入口做 NULL 和 `VK_NULL_HANDLE` 防护(#502)**:
  - `hami_vkCreateInstance`/`CreateDevice` 遇到 `pCreateInfo`、`pInstance`/`pDevice`、`next_gipa`/`next_gdpa`/`next_create` 为空时,返回 `VK_ERROR_INITIALIZATION_FAILED`。
  - 扩展名数组为 NULL 或含 NULL 元素时跳过。
  - 拼接扩展名数组时检查 `n + n_extra` 是否溢出。
  - `set_first_gipa`/`gdpa` 挪到参数校验之后。
  - `DestroyInstance`/`DestroyDevice` 对空句柄直接返回。
  - `vkNegotiateLoaderLayerInterfaceVersion` 对空结构体也返回错误。
  https://github.com/Project-HAMi/HAMi-core/pull/502
  <details><summary>代码依据 src/vulkan/layer.c</summary>

  ```diff
  +    if (!pCreateInfo || !pInstance ||
  +        (pCreateInfo->enabledExtensionCount > 0 && !pCreateInfo->ppEnabledExtensionNames)) {
  +        return VK_ERROR_INITIALIZATION_FAILED;
  +    }
  ...
  +        if (n > UINT32_MAX - n_extra || (size_t)n + n_extra > SIZE_MAX / sizeof(*exts)) {
  +            return VK_ERROR_OUT_OF_HOST_MEMORY;
  +        }
  ```
  </details>
- **CUDA graph:capture ID 未知时也能找回所属的 capture(#497)**。`graph_capture_observe` 原来要求 `token != 0`,否则直接返回。现在 token 为 0 时,遍历 `capture_links` 里尚未绑定 ID 的条目,用 `graph_capture_info` 确认该 stream 正处于 ACTIVE 捕获、并且 origin ID 和 graph 都与当前一致,再把 ID 绑定上去;per-thread stream 还要额外核对线程和 ctx。按提交标题,目的是让"失效的 capture 在源 ID 未知时仍然保留扣费",避免 graph 显存漏记账。https://github.com/Project-HAMi/HAMi-core/pull/497
  <details><summary>代码依据 src/allocator/allocator.c</summary>

  ```diff
  -    if (res != CUDA_SUCCESS || token == 0 || cached != 0) return res;
  +    if (res != CUDA_SUCCESS || cached != 0 || id == 0) return res;
  ...
  -        if (l->token != token) continue;
  +        if (l->id != 0 || (token != 0 && l->token != token)) continue;
  +        if (token == 0) {
  ...
  +                status != CU_STREAM_CAPTURE_STATUS_ACTIVE || origin_id != id || origin_graph != graph) continue;
  ```
  </details>
- **module 加载前显存采样失败时告警(#493,已进 HAMi 镜像)**。`begin_module_load` 原来在 `sample_unaccounted_self_bytes` 失败时静默跳过 module 记账,现在 `LOG_WARN` 一次,按设备去重(`pre_load_failed[dev]`)。#499 只改构建:Makefile 用 `sh -c` 加单引号转义解析路径,应对路径中的空格、shell 元字符、`CDPATH`/`MAKEFILES` 和 make 4.3 以下版本,不影响运行时。https://github.com/Project-HAMi/HAMi-core/pull/493
  <details><summary>代码依据 src/cuda/event.c</summary>

  ```diff
  -        if (sample_unaccounted_self_bytes(scope->dev, &scope->before) == 0) {
  -            scope->sampled = 1;
  +        scope->sampled = sample_unaccounted_self_bytes(scope->dev, &scope->before) == 0;
  +        if (!scope->sampled && (!valid_dev || !pre_load_failed[scope->dev])) {
  +            LOG_WARN("failed to sample pre-load GPU memory on dev=%d, skipping module accounting", scope->dev);
  ```
  </details>

### 后续发展方向 [AI]
- **Vulkan layer 正从功能实现转入多线程和 fork 硬化**。12-04 到 12-05 完成了属性压限和强制记账,本期补上并发 unregister 的 use-after-free 和 fork 死锁,对应的测试 `test/vulkan/test_instance.c` 增加了 249 行。这是准备投入生产的信号,但 HAMi 仍没有打包 `libvgpu_vk.so`,见下面的跟踪项。证据只覆盖 HAMi-core 源码,没有看到 HAMi 的 chart 或 Dockerfile 改动。
- **CUDA 显存记账路径在处理性能和边界情况**:释放走哈希索引、graph capture ID 找回、module 采样失败告警。软切分的核心(显存配额)仍在补长尾。证据边界:本期没有新增 hook 类型,也没有算力(时分)侧的改动。

## 跟踪项
- **vGPUmonitor 的 hostPID 已闭环**:12-15 期 #3672 的 `ProcessInventory` 要求 host PID namespace。查 HEAD 44bc9527:`vgpu-monitor` 容器和 `device-plugin` 在同一个 DaemonSet(`daemonsetnvidia.yaml` 第 299 行),Pod 级 `hostPID: {{ .Values.devicePlugin.hostPID }}`(第 69 行),values 默认 `hostPID: true`(第 522 行)。所以默认安装下,剔除已退出进程槽位的逻辑会生效;手动设置 `hostPID: false` 时会退回旧口径。
- **Vulkan layer 仍未打包**:HEAD 的 `docker/Dockerfile` 只有 `COPY --from=nvbuild /libvgpu/build/libvgpu.so ...`(第 85 行),没有 `libvgpu_vk.so`/`implicit_layer`。
- **`last_kernel_time` 消费方**:本期 HAMi 的 patch 里没有出现 `last_kernel_time` 或空闲回收逻辑,仍然没有消费方。

## 本期无实质改动(折叠)
- Project-HAMi/volcano-vgpu-device-plugin:329d42cf → b70b5d4c,ahead=10,全部是 dependabot 升级(nvidia/cuda 13.5.1、nvidia-container-toolkit 1.20.3、k8s 依赖、x/mod、codeql)。已用 compare API 核对全量标题,没有夹带内容提交(Release volcano-vgpu-device-plugin-1.13.0 未变)
- Project-HAMi/ascend-device-plugin:11b04448 无新提交(Release ascend-device-plugin-0.2.2 未变)
- Project-HAMi/HAMi-WebUI:2758050b 无新提交(Release v2.0.0 未变)

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=44bc95274fef60046d863e8a69f9dbbf027fa612 branch=master release=v2.11.1 scanned=2026-12-18 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=830022619bb9c98e30fe7c32149a0ba1c84f2555 branch=main release=— scanned=2026-12-18 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=b70b5d4c0a1b881821f83682e30a84fdd3d26fb1 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-18 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-18 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=2758050b0b43a14adf79822ca2bd4c5847feb555 branch=main release=v2.0.0 scanned=2026-12-18 -->
