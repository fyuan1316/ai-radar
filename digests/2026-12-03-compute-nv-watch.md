# NVIDIA 算力栈 diff 雷达 2026-12-03

## 摘要
- **dra-driver-nvidia-gpu 开始向 kubelet 上报设备健康(KEP-4680)**:GPU kubelet plugin 实现了 `WatchHealthStatus`,健康状态由 NVML 监控器打的 DRA 设备 taint 推导(GPU lost / 致命 XID 判为 Unhealthy;unmonitored 判为 Unknown;非致命 XID 仍算 Healthy),结果出现在 `pod.status.containerStatuses[].allocatedResourcesStatus`。推送时机:订阅时一次、taint 变化时一次、平时每 10s 一次。NVML 监控器 30s 没心跳时,没有故障记录的设备降级报 Unknown。前提是同时开 `NVMLDeviceHealthCheck` 和 kubelet 的 `ResourceHealthStatus` 门控(K8s ≤1.35 默认关)。同一区间还新增 alpha 门控 `NodeLocalFabricIPC`(标注 v0.6):没有 MNNVL clique 的单机 NVSwitch 节点(如 HGX A100)也能拿到 IMEX channel,在节点内跨 Pod 共享 CUDA fabric handle。
- **KAI-Scheduler 给 consolidation(碎片整理迁移)加了两道闸**:① Queue CRD 新增 `spec.consolidationMinRuntime`,SchedulingShard 新增 `minRuntime.consolidationMinRuntime`,沿父队列继承,未设置时取 preempt/reclaim 两者的较大值;② 新增 `kai.scheduler/safe-to-disrupt` 注解,设为 `"false"` 的 PodGroup 不会被 consolidation 选为 victim。另外 PodGroup status 写入从整对象 UpdateStatus 改为带 `test` 前置条件的 JSON Patch;binder 改成所有 PreBind 跑完后统一写一次分数 GPU ConfigMap,遇到 owner 不符的已有 ConfigMap 不再覆盖,而是报错。
- **其余 L1/L2 小改动**:gpu-operator 在渲染阶段拒绝两个 DRA kubelet-plugin 容器健康端口相同的 GPUCluster,也拒绝在 `kubeletPlugin.env` 里手写 `HEALTHCHECK_PORT`;container-toolkit 在 iGPU+dGPU 混合机上不再写死 `/dev/nvidia1`,改按 NVML minor 注入;gpu-driver-container 的 RHEL9/10 支持 `+64k` 页大小内核(安装 `kernel-64k-devel`)。dcgm-exporter、DCGM 本期无新提交;gpu-operator 仍默认 exporter 4.9.0,上期提到的 `/health` 探针适配还没落地。

## 当日重要改变
- kubernetes-sigs/dra-driver-nvidia-gpu [新能力] 新增 `cmd/gpu-kubelet-plugin/device_health_status.go`(+227),用 `HealthService(driver.deviceHealthMonitor != nil)` 替代原来写死的 `HealthService(false)`,开始向 kubelet 报告 DRA 设备健康。https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1525
- kubernetes-sigs/dra-driver-nvidia-gpu [新能力] 新增 alpha 门控 `NodeLocalFabricIPC`(默认关,`version.MajorMinor(0, 6)`),compute-domain daemon 新增 `runNodeLocalIMEX`,在无 clique 的节点上起单机 nvidia-imex。https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1449
- kai-scheduler/KAI-Scheduler [API/CRD变更] `scheduling.run.ai_queues.yaml` 新增 `consolidationMinRuntime`,`kai.scheduler_schedulingshards.yaml` 的 `minRuntime` 下新增 `consolidationMinRuntime`。https://github.com/kai-scheduler/KAI-Scheduler/pull/2774
- kai-scheduler/KAI-Scheduler [新能力] 新增 package `pkg/common/safe_to_disrupt`(注解 `kai.scheduler/safe-to-disrupt`),consolidation 的 victim 过滤会跳过 `IsSafeToDisrupt()==false` 的作业。https://github.com/kai-scheduler/KAI-Scheduler/pull/2284

## NVIDIA/gpu-operator: a3a7be2b -> e830d685
- 比较: a3a7be2b64dd1cfb9665475d25a8dc6fc9ee9091 -> e830d685 | ahead=1 | files=2 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/a3a7be2b64dd1cfb9665475d25a8dc6fc9ee9091...e830d6853b0cdaa27fd9ced162adc3049e0cc1ea
- 唯一提交 #3029:https://github.com/NVIDIA/gpu-operator/pull/3029 (全量标题已用 compare API 核对,没有被过滤的 Bump 行)

### AI 总结重点(源码 diff 为据)
- **`stateDRADriver.getManifestObjects` 在渲染前新增两道校验,不合法的 GPUCluster 直接返回错误、不产出任何对象。** 其一 `validateHealthcheckPorts`:computeDomains 启用时,两个 kubelet-plugin 容器解析后的 gRPC 健康端口相同就拒绝。比较的是**解析后**的端口(默认 gpus 51516、computeDomains 51515),所以只把一边改成另一边的默认值也会被拦下;端口 ≤0(健康服务关闭)不参与比较。两个容器共享 Pod 网络命名空间,原来的后果是后绑定的那个 EADDRINUSE 崩溃重启,哪个输是启动竞态。
  <details><summary>代码依据 internal/state/dra_driver.go</summary>

  ```diff
  +func validateHealthcheckPorts(computeDomainsEnabled bool, gpusPort, computeDomainsPort int32) error {
  +	if !computeDomainsEnabled || gpusPort <= 0 || gpusPort != computeDomainsPort {
  +		return nil
  +	}
  +	return fmt.Errorf("spec.draDriver.gpus.kubeletPlugin.healthcheck.port and "+
  +		"spec.draDriver.computeDomains.kubeletPlugin.healthcheck.port must differ "+
  +		"when computeDomains is enabled; both resolve to %d", gpusPort)
  +}
  ...
  +	gpusHealthcheckPort := resolveHealthcheckPort(
  +		cr.Spec.DRADriver.GPUs.KubeletPlugin.Healthcheck, defaultGPUsHealthcheckPort)
  +	computeDomainsHealthcheckPort := resolveHealthcheckPort(
  +		cr.Spec.DRADriver.ComputeDomains.KubeletPlugin.Healthcheck, defaultComputeDomainsHealthcheckPort)
  +	if err := validateHealthcheckPorts(cr.Spec.DRADriver.IsComputeDomainsEnabled(),
  +		gpusHealthcheckPort, computeDomainsHealthcheckPort); err != nil {
  +		return nil, fmt.Errorf("invalid DRA driver healthcheck configuration: %w", err)
  +	}
  ```
  </details>
- **其二 `validateKubeletPluginEnv`:`kubeletPlugin.env` 里出现 `HEALTHCHECK_PORT` 就拒绝**(gpus 容器总是检查;computeDomains 只在启用时检查)。原因写在新常量的注释里:operator 先按 `healthcheck.port` 渲染这个 env,用户 env 追加在后面且"后者胜出",这样健康服务会被挪到别的端口,而端口校验和探针仍按 spec 端口走,探针必然失败。现有 GPUCluster 若在 env 里手写了这个变量,升级后会直接渲染失败。
  <details><summary>代码依据 internal/state/dra_driver.go</summary>

  ```diff
  +	healthcheckPortEnvName = "HEALTHCHECK_PORT"
  ...
  +	for _, l := range lists {
  +		for _, e := range l.env {
  +			if e.Name == healthcheckPortEnvName {
  +				return fmt.Errorf("%s must not set %s; it is managed by the operator "+
  +					"(use the healthcheck.port field for the health service port)", l.field, healthcheckPortEnvName)
  +			}
  +		}
  +	}
  ```
  </details>
- 没有改 CRD 字段(`api/nvidia/v1/clusterpolicy_types.go` 未动,GPUCluster 也只加了校验逻辑)。dcgm-exporter 相关的 `manifests/state-dcgm-exporter/` 和 `values.yaml` 本期都没动。

### 后续发展方向 [AI]
- operator 的 DRA 路径(GPUCluster → dra-driver)在把"渲染出来也跑不起来"的配置提前到 reconcile 阶段报错,方向是给 DRA driver 的托管配置做强约束,而不是透传。证据只覆盖健康端口和 env 这两项,没看到 status condition 怎样呈现这个错误。
- dcgm-exporter 4.10.0 的探针适配(上期发现 operator 探针仍打 `:9400/health`)本期仍未出现,继续跟踪 `0700_daemonset.yaml`。

## NVIDIA/nvidia-container-toolkit: 8abf9478 -> 5ab14296
- 比较: 8abf947869fd1f97019c267e9f02397c3ce4dc97 -> 5ab14296 | ahead=2 | files=2 | Release: v1.20.2
- https://github.com/NVIDIA/nvidia-container-toolkit/compare/8abf947869fd1f97019c267e9f02397c3ce4dc97...5ab1429630c4eeeea3a7482a2634e699691f7a35
- PR #2237:https://github.com/NVIDIA/nvidia-container-toolkit/pull/2237

### AI 总结重点(源码 diff 为据)
- **混合 CSV 模式(Tegra iGPU + 独立 dGPU,如 Thor/IGX)下,iGPU 的 CDI 设备规格不再假设 dGPU 一定是 `/dev/nvidia1`。** 原来 `deviceNodeMountSpecs` 只是从 CSV 硬编码的节点里剔掉 `/dev/nvidia1`。现在用 `tegra.WithoutRegularDeviceNodes()` 剔掉所有常规 `/dev/nvidiaN`,再按 iGPU 自己的 minor 补回 `/dev/nvidia<minor>`。minor 由 `csvDeviceSpecGenerator` 调 NVML `device.GetMinorNumber()` 取,失败时(注释说 Orin 不报 minor)回退为 NVML index,并打 warning。新单测覆盖了 "dGPU 在 PCI 上先枚举,iGPU index=0 但 minor=1" 的场景:iGPU 设备拿到 `/dev/nvidia1`,dGPU 拿到 `/dev/nvidia0`。修复前这种机器上,iGPU 容器会拿到 dGPU 的设备节点。
  <details><summary>代码依据 pkg/nvcdi/lib-csv.go</summary>

  ```diff
  -				// We remove the /dev/nvidia1 device node.
  -				// TODO: This assumes that the dGPU has the index 1 and remove
  -				// it from the set of device nodes.
  -				tegra.Without(tegra.DeviceNodes("/dev/nvidia1")),
  +				tegra.WithoutRegularDeviceNodes(),
   			),
  +			tegra.DeviceNodes(fmt.Sprintf("/dev/nvidia%d", l.minor)),
  ...
   	if isIntegrated {
  -		return l.iGPUDeviceSpecGenerator(index, uuid)
  +		minor, ret := device.GetMinorNumber()
  +		if ret != nvml.SUCCESS {
  +			// Not all iGPUs (e.g. Orin) report a minor number.
  +			l.logger.Warningf("Failed to get minor number for device (index=%v,uuid=%v), assuming it matches the index: %v", index, uuid, ret)
  +			minor = index
  +		}
  +		return l.iGPUDeviceSpecGenerator(index, uuid, minor)
  ```
  </details>

### 后续发展方向 [AI]
- toolkit 在补 Jetson Thor / IGX 这类 iGPU+dGPU 异构边缘平台的 CDI 正确性。证据只覆盖设备节点选择,`/dev/nvidia2`(显示设备)仍是写死的,没看到对应改动。对数据中心 GPU 节点没有影响。

## NVIDIA/gpu-driver-container: 24e26a1a -> 9747c55b
- 比较: 24e26a1ab32df265a298e95a4ec9116789d0b140 -> 9747c55b | ahead=2 | files=2 | Release: —
- https://github.com/NVIDIA/gpu-driver-container/compare/24e26a1ab32df265a298e95a4ec9116789d0b140...9747c55b03d85700074b8052c9119a637bbbe1df
- PR #1101:https://github.com/NVIDIA/gpu-driver-container/pull/1101

### AI 总结重点(源码 diff 为据)
- **RHEL9/RHEL10 驱动容器支持 64K 页大小内核(`uname -r` 以 `+64k` 结尾,常见于 aarch64,如 Grace)。** `_resolve_kernel_version` 先剥掉 `+64k` 后缀,用剩下的部分去匹配 `kernel-headers` 版本,解析完再把后缀接回 `KERNEL_VERSION`。新增 `_kernel_package_prefix`,对 64k 内核返回 `kernel-64k`,于是 `_install_prerequisites`/`_remove_prerequisites` 安装和卸载的是 `kernel-64k-devel-<ver>` / `kernel-64k-<ver>`(headers 包名不带 64k)。原来会去装 `kernel-devel-<ver>+64k`,包不存在,驱动编译直接失败。两个目录的改动完全相同。
  <details><summary>代码依据 rhel9/nvidia-driver(rhel10 同)</summary>

  ```diff
  +    local page_size_suffix=""
  +    if [[ "${KERNEL_VERSION}" == *+64k ]]; then
  +        page_size_suffix="+64k"
  +    fi
  +    local package_version="${KERNEL_VERSION%+64k}"
  ...
  -    KERNEL_VERSION="${version}"
  +    KERNEL_VERSION="${version}${page_size_suffix}"
  ...
  -    dnf -q -y --releasever=${DNF_RELEASEVER} install kernel-headers-${KERNEL_VERSION} kernel-devel-${KERNEL_VERSION} > /dev/null
  +    dnf -q -y --releasever="${DNF_RELEASEVER}" install "kernel-headers-${KERNEL_VERSION%+64k}" "$(_kernel_package_prefix)-devel-${KERNEL_VERSION%+64k}" > /dev/null
  ```
  </details>

### 后续发展方向 [AI]
- OS 矩阵在向 ARM64 服务器(Grace 系)的 RHEL 64K 内核扩展。证据只覆盖 rhel9/rhel10 脚本,Ubuntu、SLES 目录本期没有类似改动,预编译驱动镜像矩阵也没看到变化。

## NVIDIA/k8s-device-plugin: c22b0c89 -> d3d228e5
- 比较: c22b0c894ebfdb779b6285ee980377032f28de3c -> d3d228e5 | ahead=2 | files=2 | Release: v0.20.2
- https://github.com/NVIDIA/k8s-device-plugin/compare/c22b0c894ebfdb779b6285ee980377032f28de3c...d3d228e55ef653f97e8ad49d2e746c42fa54385c
- PR #2180:https://github.com/NVIDIA/k8s-device-plugin/pull/2180

### AI 总结重点(源码 diff 为据)
- **只涉及构建供应链**:Dockerfile 里的 `golang:1.27.4`、`busybox:1.37.0-musl`、`nvcr.io/nvidia/distroless/go:v4.2.2` 三个基础镜像都钉到了 `@sha256` digest。`hack/golang-version.sh` 原来用 `grep -oE "[0-9\.]+"` 取版本号,现在 tag 后面带了 digest,里面的数字会被一起抓出来,所以改成 `sed` 只截 `golang:` 后面的版本号。运行时行为没有变化,time-slicing/MPS 配置面也没动。
  <details><summary>代码依据 deployments/container/Dockerfile / hack/golang-version.sh</summary>

  ```diff
  -FROM golang:1.27.4 AS base
  +FROM golang:1.27.4@sha256:205c7636d74e0ffbe3d007162df7d74f859f5a8c8322dfb9f907977686c126cf AS base
  ...
  -GOLANG_VERSION=$(grep -E "^FROM golang:.* AS base$" ${DOCKERFILE_ROOT}/Dockerfile | grep -oE "[0-9\.]+")
  +GOLANG_VERSION=$(grep -E "^FROM golang:.* AS base$" "${DOCKERFILE_ROOT}/Dockerfile" | sed -E 's/^FROM golang:([0-9.]+).*/\1/')
  ```
  </details>

### 后续发展方向 [AI]
- 同一作者在 gpu-driver-container 也有提交,NVIDIA 在给 K8s 组件统一做镜像可复现性加固。本期只看到这一个仓的 digest pinning,其他仓有没有跟进,证据覆盖不到。

## kubernetes-sigs/dra-driver-nvidia-gpu: 5da6f625 -> 4e5fbc45
- 比较: 5da6f62540fe3f807ba7023cc5b0690451072b3d -> 4e5fbc45 | ahead=23 | files=154 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/compare/5da6f62540fe3f807ba7023cc5b0690451072b3d...4e5fbc450f0114547333f3564793ee7399d4b0c7
- **取数说明**:helper 首轮把这个仓报成 `__EMPTY__`,但 `ahead=`、`files=` 都是空串,属于 compare 半失败。单独重跑后恢复为 ahead=23、files=154,锚点 sha 两次一致。实质 PR:#1525 KEP-4680 健康上报 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1525 ,#1449 node-local fabric IPC https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1449 ,#1655 pending claim 报错 https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1655 ,#1509 mock-NVML 健康 e2e。其余是 dependabot(ubuntu base、otel、toolkit 1.20.2、golang 1.27.4)。

### AI 总结重点(源码 diff 为据)
- **KEP-4680 设备健康上报:`WatchHealthStatus` 原来固定返回 `ErrHealthNotSupported`,现在有了真实实现,`DRAResourceHealth` 服务只在 NVML 健康监控器存在(`NVMLDeviceHealthCheck` 开启)时才向 kubelet 注册。** 没有引入单独的健康状态:`deviceHealthReport` 在 `taintsMu` 读锁下,把每个 allocatable 设备的现有 DRA taint 用 `deviceHealthFromTaints` 映射成健康状态。优先级为 gpu-lost > 带调度效果的 XID > 其他带 NoSchedule/NoExecute 的 taint(这三类都是 Unhealthy)> unmonitored(Unknown)> 非致命 XID(Healthy 但带消息)。所以 ResourceSlice 里给调度器看的健康和 Pod status 里给用户看的健康来自同一份内存 taint。文档明确说:外部 `DeviceTaintRule`(比如基于 DCGM 的修复控制器打的)不会进入这份报告。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/driver.go / device_health_status.go</summary>

  ```diff
  -	// This plugin does not report device health (KEP-4680), so don't
  -	// advertise the DRAResourceHealth service to the kubelet.
  -	opts = append(opts, kubeletplugin.HealthService(false))
  +	opts = append(opts, kubeletplugin.HealthService(driver.deviceHealthMonitor != nil))
  ...
  -func (d *driver) WatchHealthStatus(context.Context, chan<- kubeletplugin.DeviceHealthReport) error {
  -	return kubeletplugin.ErrHealthNotSupported
  -}
  ```
  ```go
  	switch {
  	case gpuLost != nil:
  		return kubeletplugin.HealthStatusUnhealthy, "GPU is lost"
  	case fatalXID != nil:
  		return kubeletplugin.HealthStatusUnhealthy, fmt.Sprintf("fatal XID %s reported by NVML", fatalXID.Value)
  	case other != nil:
  		return kubeletplugin.HealthStatusUnhealthy, fmt.Sprintf("device is tainted with %s", other.Key)
  	case unmonitored != nil:
  		return kubeletplugin.HealthStatusUnknown, "device health is not monitored by NVML"
  	case nonFatalXID != nil:
  		return kubeletplugin.HealthStatusHealthy, fmt.Sprintf("non-fatal XID %s reported by NVML", nonFatalXID.Value)
  ```
  </details>
- **推送节奏和"监控器失联"降级**:`WatchHealthStatus` 订阅时立即发一次全量,之后在 taint 变化(`state.onTaintsChanged = driver.notifyHealthWatchers`,用容量为 1 的 channel 合并多次通知)或每 `defaultDeviceHealthReportInterval = 10s` 时重发,保持在 kubelet 默认 30s 的过期阈值以内。健康监控器新增 `LastHeartbeat()`:NVML `eventSet.Wait` 返回 SUCCESS、TIMEOUT 或 GPU_IS_LOST 时都会刷新心跳。超过 `deviceHealthMonitorStaleAfter = 30s` 没刷新时,原本 Healthy 的设备降为 Unknown,已经 Unhealthy 的保持不变。这样监控 goroutine 卡死时不会继续报"健康"。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_health_status.go / device_health.go</summary>

  ```diff
  +const defaultDeviceHealthReportInterval = 10 * time.Second
  +const deviceHealthMonitorStaleAfter = 30 * time.Second
  ...
  +		if heartbeat := d.deviceHealthMonitor.LastHeartbeat(); now.Sub(heartbeat) > deviceHealthMonitorStaleAfter {
  +			monitorStaleMessage = fmt.Sprintf("NVML health monitor has not heard from NVML since %s", ...)
  ...
  +		if monitorStaleMessage != "" && health == kubeletplugin.HealthStatusHealthy {
  +			health, message = kubeletplugin.HealthStatusUnknown, monitorStaleMessage
  ...
   			event, ret := m.eventSet.Wait(5000) // timeout in 5000 ms.
  +			if ret == nvml.SUCCESS || ret == nvml.ERROR_TIMEOUT || ret == nvml.ERROR_GPU_IS_LOST {
  +				m.markHeartbeat()
  +			}
  ```
  </details>
- **把 taint 锁从 DeviceState 大锁里拆出来**:`AddDeviceTaint` 原来要拿 `s.Lock()`,而 Prepare/Unprepare 整个过程都持有这把锁,所以一个卡住的 Prepare(文档举例:设置 time-slicing 时 `nvidia-smi` 挂住)会让 XID 故障根本记不进去。现在改为独立的叶子锁 `taintsMu`(RWMutex),ResourceSlice 发布和健康报告都用 `RLockTaints` 读。`Unprepare` 先 defer `notifyTaintsChanged`,保证解锁后、包括出错路径在内,taint 清除都会通知到。
  <details><summary>代码依据 cmd/gpu-kubelet-plugin/device_state.go</summary>

  ```diff
   func (s *DeviceState) AddDeviceTaint(d *AllocatableDevice, taint *resourceapi.DeviceTaint) bool {
  -	s.Lock()
  -	defer s.Unlock()
  -	return d.AddOrUpdateTaint(taint)
  +	s.taintsMu.Lock()
  +	modified := d.AddOrUpdateTaint(taint)
  +	if modified {
  +		s.taintsChanged.Store(true)
  +	}
  +	s.taintsMu.Unlock()
  +	s.notifyTaintsChanged()
  +	return modified
   }
  ```
  </details>
- **`NodeLocalFabricIPC`(alpha,默认关,v0.6 引入):原来没有 MNNVL clique(`CliqueID()==""`)的节点一律不注入 IMEX channel,现在可以在单节点上运行 IMEX。** `newDeviceLib` 把原来只在 `FabricManagerPartitioning` 门控下做的 `checkIsSingleNodeNVLinkSystem` 合并进 `detectFabricManagerFabric`:只要两个门控有一个开着,就用 `fm.HasFabricManagerFabric` 探测本机有没有 Fabric Manager 管理的 NVLink fabric,`nodeLocalFabricIPCEnabled = nodeLocal && hasFabric`。探测失败时,只开了 NodeLocal 的情况下只打 warning、不阻断启动。之后 driver-managed 模式在 cliqueID 为空但该标志为真时,照常注入 `/dev/nvidia-caps-imex-channels/channelN`,并给 CD daemon 传 `NODE_LOCAL_FABRIC_IPC_ENABLED=true`。daemon 的 `run` 在无 clique 时调用新增的 `runNodeLocalIMEX`:只把自己的 podIP 写进 nodes config,用 watchdog 拉起 `nvidia-imex`。static IMEX 模式仍要求有 clique。
  <details><summary>代码依据 cmd/compute-domain-kubelet-plugin/nvlib.go / device_state.go / cmd/compute-domain-daemon/main.go</summary>

  ```diff
  +	hasFabric, err := fm.HasFabricManagerFabric(l.devRoot)
  +	if err != nil {
  +		if partitioning {
  +			return fmt.Errorf("failed to detect Fabric Manager fabric: %w", err)
  +		}
  +		klog.Warningf("NodeLocalFabricIPC disabled on this node: failed to detect Fabric Manager fabric: %v", err)
  +		return nil
  +	}
  +	l.isSingleNodeNVLinkSystem = hasFabric
  +	l.nodeLocalFabricIPCEnabled = nodeLocal && hasFabric
  ...
  -	if s.computeDomainManager.CliqueID() == "" {
  +	cliqueID := s.computeDomainManager.CliqueID()
  +	if cliqueID == "" && !s.nvdevlib.nodeLocalFabricIPCEnabled {
   		// Do not inject IMEX channel device nodes.
  ...
   	if flags.cliqueID == "" {
  +		if flags.nodeLocalFabricIPC && flags.computeDomainDaemonSet == "" {
  +			return runNodeLocalIMEX(ctx, flags, imexConfigOverrides)
  +		}
  ```
  </details>
  文档(`site/content/docs/prerequisites.md`)写明了适用对象(如带 NVSwitch 的 HGX A100)、限制(应用必须用 `CU_MEM_HANDLE_TYPE_FABRIC`;旧的 `cudaIpcGetMemHandle` 跨 PID 命名空间仍然不可用)、切换门控要重建 ComputeDomain 和 channel claim,并加了安全警告:使用同一 channel 的工作负载能访问彼此的共享分配,互不信任的租户不要共享 channel。
- **compute-domain Prepare/Unprepare 的超时与报错**:`ErrorRetryMaxTimeout = 45s` 改名为 `RetryMaxTimeout = 40s`,给 kubelet 的 45s 超时留出返回余量。重试过程中如果后来的错误只是 context 取消或超时,就保留之前记录的真实错误。超时前一次都没尝试到的 claim,会补一个 `not attempted before the retries stopped` 错误。以前 kubelet 侧只会看到笼统的超时,现在能看到 claim 真正失败的原因(#1655)。
  <details><summary>代码依据 cmd/compute-domain-kubelet-plugin/driver.go</summary>

  ```diff
  -	ErrorRetryMaxTimeout = 45 * time.Second
  +	RetryMaxTimeout = 40 * time.Second
  ...
  -			if done {
  +			// A context error does not give the cause; keep the earlier error.
  +			if _, ok := results[claim.UID]; !ok || !isContextError(res.Err) {
   				results[claim.UID] = res
  +			}
  +			if done {
  ```
  </details>

### 后续发展方向 [AI]
- **DRA 路径的 GPU 健康闭环成型了**:NVML 监控 → DRA 设备 taint(KEP-5055,影响调度)→ KEP-4680(Pod status 可见)用的是同一份数据源。相对经典 device-plugin 的"不健康就从 allocatable 里摘掉",DRA 路径现在能把"已分配给我的卡坏了"直接告诉工作负载的 owner。证据边界:只覆盖 NVML 自检这一来源,DCGM/外部 DeviceTaintRule 明确不会进入报告。kubelet 侧消费还依赖 `ResourceHealthStatus` 门控(K8s 1.36 才默认开)。
- **ComputeDomain 从"GB200/GB300 NVL72 专用"下沉到单机 NVSwitch 节点**:用 IMEX channel 做节点内跨 Pod 的 fabric handle 共享。门控标注 v0.6,说明下一个 minor 会带上这个 alpha 能力。证据只覆盖 driver-managed 和 daemon 路径;host-managed 模式只在文档里提到"通过 Unix socket 检查宿主服务",对应代码不在本期节选范围内。

## kai-scheduler/KAI-Scheduler: e7405f1b -> ae8ff2a3
- 比较: e7405f1be6035688e3be18fed6d421adba34e3c7 -> ae8ff2a3 | ahead=9 | files=75 | Release: v0.19.1
- https://github.com/kai-scheduler/KAI-Scheduler/compare/e7405f1be6035688e3be18fed6d421adba34e3c7...ae8ff2a3f03e5bd7b0da08e35026b64e621f6e77
- Release 核对:`releases?per_page=5` 里最大 semver 仍是 v0.19.1(另有 backport v0.16.19 / v0.18.9),**不算跨档**。
- helper 的 patch 节选被 queue_info 对齐和测试文件占满,status_updater、binder、minruntime、consolidation、dynamicresources、cluster_info/queue.go 都是用 compare API 补拉的 patch;node-fit 那项另外读了 HEAD 文件。两条 changelog fragment 已回到代码核对,和代码一致。

### AI 总结重点(源码 diff 为据)
- **consolidation 最小运行时(#2774):`minruntime` 插件新注册 `AddConsolidationVictimFilterFn(consolidationFilterFn)`。** victim 的 `LastStartTimestamp + minRuntime` 还没到时,不能被 consolidation 迁移。`resolver.getConsolidationMinRuntime` 的取值顺序:沿 victim 队列往父队列找第一个设置了 `ConsolidationMinRuntime` 的 → 插件参数 `defaultConsolidationMinRuntime`(对应 SchedulingShard 的新字段)→ 都没设置时取 `max(preemptMinRuntime, reclaimMinRuntime)`。按 CRD 描述,显式写 `0s` 可以打断继承。在此之前,consolidation 不受任何最小运行时保护。https://github.com/kai-scheduler/KAI-Scheduler/pull/2774
  <details><summary>代码依据 pkg/scheduler/plugins/minruntime/resolver.go / minruntime.go / crds/scheduling.run.ai_queues.yaml</summary>

  ```diff
  +func (r *resolver) getConsolidationMinRuntime(reclaimMethod string, pendingQueue, victimQueue *queue_info.QueueInfo) (metav1.Duration, error) {
  +	if configured := r.configuredConsolidationMinRuntime(victimQueue); configured != nil {
  +		return *configured, nil
  +	}
  +	preemptRuntime, preemptErr := r.getPreemptMinRuntime(victimQueue)
  +	reclaimRuntime, reclaimErr := r.getReclaimMinRuntime(reclaimMethod, pendingQueue, victimQueue)
  +	return metav1.Duration{Duration: max(preemptRuntime.Duration, reclaimRuntime.Duration)}, errors.Join(preemptErr, reclaimErr)
  +}
  ...
  +	ssn.AddConsolidationVictimFilterFn(mr.consolidationFilterFn)
  ...
  +              consolidationMinRuntime:
  +                description: |-
  +                  ConsolidationMinRuntime is the minimum runtime before consolidation can move a job in this queue.
  +                  If unset, the scheduler uses the nearest ancestor queue that sets it, then the SchedulingShard default.
  +                  If neither is set, the scheduler uses the larger of the resolved preempt and reclaim minimum runtimes.
  +                  An explicit 0s overrides inheritance and fallback.
  ```
  </details>
- **`safe-to-disrupt` 退出 consolidation(#2284)**:新 package `pkg/common/safe_to_disrupt` 定义注解 `kai.scheduler/safe-to-disrupt`。默认 grouper 的 `calcSafeToDisrupt` 依次从 owner 链、Pod 上读这个注解(第一个合法值生效,非法值只记日志),写进 PodGroup 注解。`PodGroupInfo.IsSafeToDisrupt()` 只有在值能解析为 `false` 时才返回 false,缺省或非法值都算可以中断。`buildPreemptibleFilterFn`(consolidation)遇到 false 就直接跳过这个 job。注释写明这个注解只作用于"公平性或优先级以外的驱逐原因",今天只有 consolidation,preempt/reclaim 不受影响。https://github.com/kai-scheduler/KAI-Scheduler/pull/2284
  <details><summary>代码依据 pkg/common/safe_to_disrupt/safe_to_disrupt.go / actions/consolidation/consolidation.go</summary>

  ```diff
  +const AnnotationKey = "kai.scheduler/safe-to-disrupt"
  +func FromAnnotations(annotations map[string]string) bool {
  +	value, found := annotations[AnnotationKey]
  +	if !found {
  +		return true
  +	}
  +	safe, err := Parse(value)
  +	return err != nil || safe
  +}
  ...
  +		if !job.IsSafeToDisrupt() {
  +			return false
  +		}
  ```
  </details>
- **PodGroup status 改为带前置条件的 JSON Patch(#2477)**:`pushPodGroupUpdate` 记录了计算更新时的 `oldStatus`,`getPodGroupStatusPatch` 据此生成 RFC 6902 patch。先 `test` `/metadata/uid`、`/metadata/deletionTimestamp`、node-pool 标签,以及旧的 `/status/schedulingConditions`(conditions 没有 list-map key,只能整体比较、整体写),然后 `add`/`remove` conditions 和 `schedulingState`。`updatePodGroupStatus` 用这个 patch 打 `status` 子资源。只有 422(test 不通过)时才退回原来整对象 `UpdateStatus` 的做法。这样快照之后别人改了无关字段不再触发 conflict,而 conditions 被并发改过时由 test 拦下。注意这和上期(PodGroup 注解改 Merge Patch)方向相反:注解是 map,用 Merge Patch 求幂等;conditions 是数组,用 JSON Patch 的 test 求乐观并发。这正好回答了上期留下的"数组字段怎么处理"。https://github.com/kai-scheduler/KAI-Scheduler/pull/2477
  <details><summary>代码依据 pkg/scheduler/cache/status_updater/default_status_updater.go / concurrency.go</summary>

  ```diff
  +		{Op: "test", Path: "/metadata/uid", Value: podGroup.UID},
  +		{Op: "test", Path: "/metadata/deletionTimestamp", Value: podGroup.DeletionTimestamp},
  ...
  +		patch = append(patch, jsonPatchOperation{Op: "test", Path: "/status/schedulingConditions", Value: oldConditions})
  +		if len(conditions) > 0 {
  +			patch = append(patch, jsonPatchOperation{Op: "add", Path: "/status/schedulingConditions", Value: conditions})
  ...
  -		updated, statusErr = su.kaiClient.SchedulingV2alpha2().PodGroups(podGroup.Namespace).UpdateStatus(
  -			ctx, podGroup, metav1.UpdateOptions{},
  -		)
  +		updated, statusErr = su.updatePodGroupStatus(ctx, podGroup, updateData.statusPatch)
  ...
  +		patched, err := podGroups.Patch(ctx, podGroup.Name, types.JSONPatchType, statusPatch, metav1.PatchOptions{}, "status")
  +		if !apierrors.IsInvalid(err) {
  +			return patched, err
  +		}
  ```
  </details>
- **binder 分数 GPU 绑定数据改为对象传递,ConfigMap 写一次(#2820)**:删掉 `pkg/binder/common/gpu_access.go`(-180,包含 `SetNvidiaVisibleDevices`、`SetGPUPortion`、`SetCudaDeviceMemoryLimit`、`UpdateConfigMapEnvironmentVariable` 等逐项改 ConfigMap 的函数)。`BindingState` 新增 `FractionalBindingData{ReservedGPUIds, ContainerRef, EnvVars, DirectEnvVars}`:gpusharing PreBind 往里写 `NVIDIA_VISIBLE_DEVICES` 和 GPU portion,hamicore PreBind 写 `CUDA_DEVICE_MEMORY_LIMIT`(hamicore 现在不再需要 kubeClient,而且如果 gpusharing 没先跑就报错)。所有 PreBind 跑完后,`applyFractionalBindingData` 一次性创建两个 ConfigMap。`ApplyJobConfigMap` 先 Create,AlreadyExists 时用绕过 informer 缓存的 `apiReader` 读现有对象。**行为变化**:现有 ConfigMap 的 owner 和当前 Pod 不一致时,原来直接 Patch 覆盖,现在返回错误,绑定失败。https://github.com/kai-scheduler/KAI-Scheduler/pull/2820
  <details><summary>代码依据 pkg/binder/plugins/state/state.go / hamicore/hami_core.go / gpusharingconfigmap/config_map.go</summary>

  ```diff
   type BindingState struct {
  -	BindingPodAnnotations map[string]string // Annotations that will be added to the pod after binding.
  -	ReservedGPUIds        []string
  +	FractionalBindingData *FractionalBindingData
  +	BindingPodAnnotations map[string]string // Annotations applied before binding the pod.
  +}
  +type FractionalBindingData struct {
  +	ReservedGPUIds []string
  +	ContainerRef   *resources.PodContainerRef
  +	EnvVars        map[string]string
  +	DirectEnvVars  map[string]string
   }
  ...
  -	return common.SetCudaDeviceMemoryLimit(ctx, p.kubeClient, pod, containerRef, cudaDeviceMemoryLimit)
  +	fractionalData.EnvVars[common.CudaDeviceMemoryLimit] = cudaDeviceMemoryLimit
  +	return nil
  ...
  -		logger.Info("Going to override configmap, different owner", ...)
  -		err := kubeClient.Patch(ctx, desiredConfigMap, client.MergeFrom(existingConfigMap))
  +		return fmt.Errorf("fractional configmap owner different from the expected pod. configmap %s/%s, pod %s/%s, reason: %s", ...)
  ```
  </details>
- **DRA 扩展资源两处修复**:① #2763:`lessEqualTaskToNodeResources` 原来对整个资源向量做 `LessEqual`,由 DRA 承载的扩展资源(节点 allocatable 为 0,但映射到了 DeviceClass,比如 `example.com/nic`)在普通 Pod 的 node-fit 里会被误判为不足。现在先用 `lessEqualVectorsExcludingGPU` 比较非 GPU 维度(HEAD 文件里这个函数会跳过 "allocatable==0 且有 DeviceClass 映射" 的维度,交给 DRA 插件判定),GPU 维度单独比较,并加上共享 DRA 设备的折扣。② #2773:`assumePendingClaims` 原来只恢复 BindRequest 里的 `ResourceClaimAllocations`,现在也恢复 `ExtendedResourceClaimAllocation`。按 owner Pod 索引带扩展资源注解的 claim,claim 还没创建时用 `buildSpecialClaim` 构造一个,再 `SignalClaimPendingAllocation`。这样调度器重启或新会话期间,已经决定但还没绑定的扩展资源分配不会被重复分出去。
  <details><summary>代码依据 pkg/scheduler/api/node_info/node_info.go / plugins/dynamicresources/dynamicresources.go</summary>

  ```diff
  -	return task.ResReqVector.LessEqual(nodeResourcesVector)
  +	if !ni.lessEqualVectorsExcludingGPU(task.ResReqVector, nodeResourcesVector) {
  +		return false
  +	}
  +	return task.ResReqVector.Get(resource_info.GPUIndex) <=
  +		nodeResourcesVector.Get(resource_info.GPUIndex)+ni.sharedDRAGpuDiscount(task)
  ...
  +			err := drap.assumePendingExtendedClaim(pod.Pod, spec.ExtendedResourceClaimAllocation, extendedClaims[pod.Pod.UID])
  ```
  </details>
- **队列父链成环防护(#2726)**:`UpdateQueueHierarchy` 先调用新增的 `removeQueueParentCycles`,沿 `ParentQueue` 往上走,找出成环的队列,从本次会话的队列 map 里删掉并打 warning。changelog 原文说这修的是"队列把自己设为父队列会让调度器死循环"。
  <details><summary>代码依据 pkg/scheduler/cache/cluster_info/queue.go</summary>

  ```diff
   func UpdateQueueHierarchy(queues map[common_info.QueueID]*queue_info.QueueInfo) {
  +	removeQueueParentCycles(queues)
   	updateQueueChildren(queues)
   	cleanQueueOrphans(queues)
   }
  ```
  </details>

### 后续发展方向 [AI]
- **consolidation(为降碎片主动迁移作业)正在被做成可治理的能力**:同一天合入了按队列继承的最小运行时(CRD 字段)和工作负载级 opt-out(注解),两者都只作用于 consolidation,不影响 preempt/reclaim。可以推断 KAI 要把"碎片整理"从隐式行为变成租户可以感知、可以拒绝的策略。证据只覆盖 victim 过滤这一层,没看到 consolidation 的触发条件或频率有变化。
- **分数 GPU 绑定链路在为多后端(nvfractions / hamicore / gpusharing)收敛到"先汇总、后落盘"的模式**。hamicore 插件明确依赖 gpusharing 先跑,说明 KAI 侧把 HAMi-core 当作分数 GPU 的一个显存隔离后端在维护。owner 不符直接报错,也把原来静默覆盖的问题暴露了出来。证据只覆盖 binder,调度侧对 hamicore 的选择逻辑本期没有改动。
- **DRA 扩展资源(KEP-5004 风格的 extended resource → DeviceClass 映射)已经进入 KAI 的 node-fit 和 pending 恢复主路径**,与 dra-driver 侧的健康上报一起看,NVIDIA 栈在 L2 和 L4 两层同时推进 DRA 化。

## 本期无实质改动(折叠)
- NVIDIA/dcgm-exporter:517dd340 无新提交
- NVIDIA/DCGM:9fae2867 无新提交
- NVIDIA/mig-parted:7a204e83 -> 7452e1ae,只有 deployments/devel 下的 moq 0.7.1→0.8.1 依赖 bump(#544),全量标题和文件已核对,没有内容改动

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=e830d6853b0cdaa27fd9ced162adc3049e0cc1ea branch=main release=v26.7.3 scanned=2026-12-03 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=5ab1429630c4eeeea3a7482a2634e699691f7a35 branch=main release=v1.20.2 scanned=2026-12-03 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=9747c55b03d85700074b8052c9119a637bbbe1df branch=main release=— scanned=2026-12-03 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=d3d228e55ef653f97e8ad49d2e746c42fa54385c branch=main release=v0.20.2 scanned=2026-12-03 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=4e5fbc450f0114547333f3564793ee7399d4b0c7 branch=main release=v0.5.1 scanned=2026-12-03 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=9fae2867e6e5264fa0fca22a07dc898d591baa21 branch=master release=— scanned=2026-12-03 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=7452e1aee3e64869468a8fed73c1d0b7d8f7266f branch=main release=v0.15.2 scanned=2026-12-03 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=ae8ff2a3f03e5bd7b0da08e35026b64e621f6e77 branch=main release=v0.19.1 scanned=2026-12-03 -->
