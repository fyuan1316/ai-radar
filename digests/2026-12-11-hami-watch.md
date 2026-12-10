# HAMi diff 雷达 2026-12-11

## 摘要

- **HAMi 主仓 18 个提交清一色是调度/准入的并发与正确性加固,没有新功能**:remotegpu 预订在 Bind 期间被 pin 住不再过期、寒武纪节点锁改成"读 resourceVersion + CAS 写 + 只放自己的锁"、准入失败从 HTTP 500 改成 `admission.Denied`、core-mask 口径统一下沉到 `device.CoreCount`。方向是把 v2.11 引入的 remotegpu(Lupine)与多厂商 core-mask 两条新路径补齐边界条件。
- **HAMi-WebUI 把调度诊断的判定权从前端上移到后端**:`SchedulingPod` proto 一次加了 10 个字段(`diagnostic_stage`/`failure_code`/`bind_phase`/`bind_failure_*` 等),并新增 `SchedulingReasonBreakdown`、`SchedulingNodeLock` 两个 message,后端 `FinalizeDiagnosis()` 成为唯一判定源。
- **两处对现网有破坏性**:vGPUmonitor 指标 `hami_remote_gpu_clients` 改名为 `hami_remote_gpu_servers`(看板会断);chart 与 scheduler 对 `enpuPolicy` 非法值由"静默回落"改成"渲染期/启动期直接失败"。

## 当日重要改变

- **Project-HAMi/HAMi [弃用/移除]** Prometheus 指标 `hami_remote_gpu_clients` 被删除、改名为 `hami_remote_gpu_servers`,且统计粒度从"server+client_id 组合"收窄为"server",同一 server 的多个 client 不再各计一次。证据:`pkg/monitor/remotegpu/collector.go`(`clients` desc 删除、`cardClients` → `cardServers`),提交 https://github.com/Project-HAMi/HAMi/commit/f78dbb92 (PR https://github.com/Project-HAMi/HAMi/pull/3676)
- **Project-HAMi/HAMi [API/CRD变更]** device-config 的 `vnpus.enpuPolicy` 与 chart 的 `devices.ascend.enpuPolicy` 从"非法值回落到 elastic"改为硬失败:scheduler 在 `VNPUs.UnmarshalYAML` 里拒绝启动,Helm 在 `_helpers.tpl` 里 `fail` 掉渲染。证据:`pkg/device/ascend/vnpu.go` + `charts/hami/templates/_helpers.tpl`,提交 https://github.com/Project-HAMi/HAMi/commit/189c721e (PR https://github.com/Project-HAMi/HAMi/pull/3682)
- **Project-HAMi/HAMi [API/CRD变更]** 准入 webhook 对非法设备请求的返回码变更:`MutateAdmission` 报错时从 `admission.Errored(500)` 改为 `admission.Denied`,用户看到的是拒绝原因而不是 "internal error"。证据:`pkg/scheduler/webhook.go`,提交 https://github.com/Project-HAMi/HAMi/commit/f9ba19e5 (PR https://github.com/Project-HAMi/HAMi/pull/3635)
- **Project-HAMi/HAMi-WebUI [API/CRD变更]** `server/api/v1/` 四个 proto 同时扩张:`scheduling_types.proto` +47 行(字段 16–25 + 新 message `SchedulingReasonBreakdown`)、`scheduling.proto` +16 行(新 message `SchedulingNodeLock`、`target_node_uid`)、`workload.proto` 新增 `pending_matching_groups`、`about.proto` 新增 `backend_kind`。证据见下文,PR https://github.com/Project-HAMi/HAMi-WebUI/pull/416 与 https://github.com/Project-HAMi/HAMi-WebUI/pull/419

## Project-HAMi/HAMi: 57bccfc9 -> 4fd1b56a

- 比较: 57bccfc9380f49f4cdea4bb7240e4e73333f1fd6 -> 4fd1b56a | ahead=18 | files=51 | Release: v2.11.1
- 全量比较: https://github.com/Project-HAMi/HAMi/compare/57bccfc9380f49f4cdea4bb7240e4e73333f1fd6...4fd1b56a2314745b5cc3a869701babda436a967c

### AI 总结重点(源码 diff 为据)

- **寒武纪 dsMLU 节点锁从"informer 缓存判断 + 盲 patch + 随机退避重试"重写为"读实时 Node + 带 resourceVersion 的 CAS patch + 进程内 per-node 串行 + 归属校验"。** 旧 `LockNode` 用传入的 informer `n.Annotations[DsmluLockTime]` 判锁(可能看不到刚被别的 pod 拿走的锁),`setNodeLock` 直接 MergePatch 覆盖;新实现每次 `Nodes().Get` 拿实时对象、把 `resourceVersion` 写进 patch(冲突即失败),并用全局 `nodeLockStates` map + `sync.Mutex` 把同一节点的加解锁串行化。`ReleaseNodeLock` 不再"只要有注解就删",改为只在 `st.owner == lockOwner(p)` 且 `node.Annotations[DsmluLockTime] == st.value` 时才删——Bind 失败路径会对所有后端调 Release,旧逻辑会把别的 pod 刚拿到的锁删掉。常量 `retry = 5` 与 `math/rand` 退避被 `retry.OnError(retry.DefaultBackoff, ...)` 取代,2 分钟超时提为具名常量 `dsmluLockTimeout`。
  <details><summary>代码依据 pkg/device/cambricon/device.go</summary>

  ```diff
  -	if _, ok := n.Annotations[DsmluLockTime]; !ok {
  -		return dev.setNodeLock(n)
  -	}
  -	lockTime, err := time.Parse(time.RFC3339, n.Annotations[DsmluLockTime])
  -	...
  -	return fmt.Errorf("node %s has been locked within 2 minutes", n.Name)
  +	st := getNodeLockState(n.Name)
  +	st.mu.Lock()
  +	defer st.mu.Unlock()
  +	err := retry.OnError(retry.DefaultBackoff, func(err error) bool {
  +		return !errors.Is(err, errNodeLocked)
  +	}, func() error {
  +		node, err := client.GetClient().CoreV1().Nodes().Get(ctx, n.Name, metav1.GetOptions{})
  +		if held, ok := node.Annotations[DsmluLockTime]; ok {
  +			if time.Since(lockTime) <= dsmluLockTimeout {
  +				return fmt.Errorf("node %s has been locked within 2 minutes: %w", n.Name, errNodeLocked)
  +			}
  +		}
  +		value = time.Now().Format(time.RFC3339)
  +		patch, err := json.Marshal(map[string]any{"metadata": map[string]any{
  +			"annotations":     map[string]string{DsmluLockTime: value},
  +			"resourceVersion": node.ResourceVersion,
  +		}})
  ```
  ```diff
  -	if _, ok := current.Annotations[DsmluLockTime]; !ok {
  -		klog.InfoS("Node lock not set", "node", nodeName)
  +	if st.owner == "" || st.owner != lockOwner(p) {
  +		klog.V(4).InfoS("Node lock not held by this pod", "node", n.Name, "pod", klog.KObj(p))
   		return nil
   	}
  +		if node.Annotations[DsmluLockTime] != st.value {
  +			// The device plugin already removed it, or it expired and
  +			// another pod took it.
  +			return nil
  +		}
  ```
  </details>

- **通用节点锁(`pkg/util/nodelock`)的"过期锁回收"加了乐观校验:`releaseNodeLockLocked` 新增 `expectedLock *string` 参数。** `LockNode` 走 `skipOwnerCheck` 回收陈旧锁时,把它刚读到的注解值 `inspectedLock` 传进去;释放前后两次比对,值一变就返回 `ErrNodeLockContention`,且重试判定从"任何错误都重试"改成 `!IsNodeLockContention(err)`。效果:抢锁窗口期里别的 pod 新写的锁不会被当成陈旧锁清掉。
  <details><summary>代码依据 pkg/util/nodelock/nodelock.go</summary>

  ```diff
  -func releaseNodeLockLocked(nodeName string, lockname string, pod *corev1.Pod, skipNodeLockOwnerCheck bool) error {
  +func releaseNodeLockLocked(nodeName string, lockname string, pod *corev1.Pod, skipNodeLockOwnerCheck bool, expectedLock *string) error
  +	if expectedLock != nil && lockStr != *expectedLock {
  +		return fmt.Errorf("node %s lock changed during recovery: %w", nodeName, ErrNodeLockContention)
  +	}
   	err = retry.OnError(DefaultStrategy, func(err error) bool {
  -		// Retry on any error
  -		return true
  +		return !IsNodeLockContention(err)
   	}, func() error {
  -		err = releaseNodeLockLocked(nodeName, lockname, pods, true)
  +		inspectedLock := node.Annotations[NodeLockKey]
  +		err = releaseNodeLockLocked(nodeName, lockname, pods, true, &inspectedLock)
  ```
  </details>

- **remotegpu 预订(booking)在 Bind 执行期间被"钉住",解决 Bind 等节点锁超过 `heldTTL` 导致自己的卡被别人抢走。** `pool` 新增 `binding map[string]bool`,`refresh()` 的两处过期判定都加上 `&& !p.binding[pod]`;`ValidateReservedServer` 把 `pool.booked()` 换成 `pool.pin()`,`Scheduler.Bind` 用 `defer remote.UnpinReservation(current, bound)` 在成功/失败两条路径上解钉。同时 endpoint 的过期条件从"端口被占用就删"改成"只有该 pod 自己被列出持有该 endpoint 才删"(`claims[pod] == h.endpoint`),`reservations()` 因此多返回一张 `claims map[string]string`。
  <details><summary>代码依据 pkg/device/remotegpu/pool.go、pkg/scheduler/scheduler.go</summary>

  ```diff
  +	// binding holds the pod keys whose Bind is running. Their bookings do not
  +	// age out, since Bind can wait on node locks for longer than heldTTL.
  +	binding map[string]bool
  -				if _, seen := p.inUse[id][pod]; seen || time.Since(b.at) > heldTTL {
  +				if _, seen := p.inUse[id][pod]; seen || (time.Since(b.at) > heldTTL && !p.binding[pod]) {
  -			if p.taken[h.endpoint] || time.Since(h.at) > heldTTL {
  +			if claims[pod] == h.endpoint || (time.Since(h.at) > heldTTL && !p.binding[pod]) {
  ```
  ```diff
  -	remoteReserved := false
  +	remoteReserved, bound := false, false
  +		// The booking stays pinned while Bind runs, which can outlast heldTTL.
  +		defer func() { remote.UnpinReservation(current, bound) }()
  ```
  </details>

- **remotegpu 的资源量解析从 `Quantity.AsInt64()` 换成自写的整数校验,堵住"API server 在 mutating 之后才校验、调度器读不出来"的洞。** 新 `resourceValue` 先用 `AsDec().Scale() >= -18` 排除 1e19 以上的巨值(避免 1e1000000 这种指数引发昂贵 rescale),再用 `v.Cmp(resource.NewQuantity(n))` 确认是整数——`1000m` 这类 `AsInt64` 会拒绝但实际是整数的值现在被接受。`requestedCards()` 把 count/memory 一起读,错误包成 `device.ErrInvalidDeviceRequest`,并在 `MutateAdmission` 入口就调用,非法请求在准入阶段被拒而不是带着读不出的值进调度。
  <details><summary>代码依据 pkg/device/remotegpu/device.go</summary>

  ```diff
  -func resourceValue(ctr *corev1.Container, name string) (int64, bool) {
  -	n, ok := v.AsInt64()
  -	return n, ok
  +// AsInt64 is not enough: it refuses 1000m and 9223372036854775807, which are whole numbers.
  +func resourceValue(ctr *corev1.Container, name string) (int64, error) {
  +	whole := v.Sign() > 0 && v.AsDec().Scale() >= -18
  +	if whole {
  +		n = v.Value()
  +		whole = v.Cmp(*resource.NewQuantity(n, resource.DecimalSI)) == 0
  +	}
  +	if !whole {
  +		return 0, fmt.Errorf("%s %s is not a whole number between 0 and %d", name, v.String(), int64(math.MaxInt64))
  +	}
  +func requestedCards(ctr *corev1.Container) (count, memory int64, err error) {
  +		return 0, 0, &device.ErrInvalidDeviceRequest{Container: ctr.Name, Device: "remotegpu", Reason: err.Error()}
  ```
  ```diff
   func (dev *RemoteGPUDevices) MutateAdmission(ctr *corev1.Container, pod *corev1.Pod) (bool, error) {
  +	// The API server checks these quantities only after mutating admission,
  +	// and accepts a whole number past int64 that the scheduler cannot read.
  +	if _, _, err := requestedCards(ctr); err != nil {
  +		return false, err
  +	}
  ```
  </details>

- **注入的 Lupine client init 容器的"冲突检测"从 `reflect.DeepEqual` 收窄为语义比较,新增 `sameClientDelivery`,防止 LimitRanger / serviceaccount 自动挂载造成误报,同时拒绝被篡改的保留容器。** 新函数先剥掉 cpu/memory/ephemeral-storage(LimitRanger 可能注入)、把 `ImagePullPolicy`/`TerminationMessagePath`/`TerminationMessagePolicy` 限定为默认值白名单(非默认值直接判定冲突)、允许且只允许一个 `kube-api-access-*` 只读投射挂载,再用 `apiequality.Semantic.DeepEqual` 比较。
  <details><summary>代码依据 pkg/device/remotegpu/client.go</summary>

  ```diff
  -		if c.Name == clientVolumeName && (c.Image != expected.Image || !reflect.DeepEqual(c.Command, expected.Command) || !reflect.DeepEqual(c.VolumeMounts, expected.VolumeMounts)) {
  +		if c.Name == clientVolumeName && !sameClientDelivery(c, expected) {
   			return fmt.Errorf("reserved remote GPU init container %q conflicts with workload", clientVolumeName)
  +	// LimitRanger can default these standard resources; compare all others.
  +	for _, name := range []corev1.ResourceName{corev1.ResourceCPU, corev1.ResourceMemory, corev1.ResourceEphemeralStorage} {
  +		delete(resources.Requests, name); delete(resources.Limits, name)
  +	if actual.ImagePullPolicy != "" && actual.ImagePullPolicy != corev1.PullAlways && actual.ImagePullPolicy != corev1.PullIfNotPresent {
  +		return false
  +	return apiequality.Semantic.DeepEqual(actual, expected)
  ```
  </details>

- **core-mask 口径统一:新增 `device.CoreCount(devType, cores)` 作为统一入口,打分与指标全部改走它;顺带把"无显存上报的后端"从"整条打分归零"改成"只去掉显存项"。** 过去只有 AMD 被特判(`normalizeAMDCoreMetrics`),实现 `CoreMaskAccounting` 的后端(位掩码存在 `Usedcores`/`Totalcore`)在 `DeviceListsScore.ComputeScore`、`NodeScore.ComputeDefaultScore`、`cmd/scheduler/metrics.go` 里都被当成原始计数用,打分与 `hami_gpu_core_*` 指标是错的。本期:三处全部换成 `device.CoreCount(...)`/`normalizeCoreMetrics(...)`;`Totalmem == 0` 不再让 `Score = 0`(注释点名 AWS Neuron 不上报显存);容器级 core 指标在设备已从快照消失时跳过该样本,避免把裸掩码当百分比上报。
  <details><summary>代码依据 pkg/device/devices.go、pkg/scheduler/policy/gpu_policy.go、cmd/scheduler/metrics.go</summary>

  ```diff
  +func CoreCount(devType string, cores int64) int64 {
  +	if accounting, ok := GetDevices()[devType].(CoreMaskAccounting); ok {
  +		return accounting.CountAllocatedCores(cores)
  +	}
  +	return cores
  +}
  ```
  ```diff
  -	if ds.Device == nil || ds.Device.Count == 0 || ds.Device.Totalcore == 0 || ds.Device.Totalmem == 0 {
  +	if ds.Device == nil || ds.Device.Count == 0 || ds.Device.Totalcore == 0 {
  -	coreScore := float32(core+ds.Device.Usedcores) / float32(ds.Device.Totalcore)
  -	memScore := float32(mem+ds.Device.Usedmem) / float32(ds.Device.Totalmem)
  +	usedCores := device.CoreCount(ds.Device.DeviceVendor, ds.Device.Usedcores)
  +	totalCores := device.CoreCount(ds.Device.DeviceVendor, ds.Device.Totalcore)
  +	coreScore := float32(core+usedCores) / float32(totalCores)
  +	// Some backends (AWS Neuron) do not report device memory; leave the
  +	// memory term out instead of zeroing the whole score.
  +	memScore := float32(0)
  +	if ds.Device.Totalmem > 0 {
  +		memScore = float32(mem+ds.Device.Usedmem) / float32(ds.Device.Totalmem)
  +	}
  ```
  ```diff
  -func normalizeAMDCoreMetrics(deviceType string, total, allocated int64) (float64, float64) {
  -	if !strings.HasPrefix(strings.ToUpper(deviceType), "AMD") || total <= 0 {
  +func normalizeCoreMetrics(deviceType string, total, allocated int64) (float64, float64) {
  +	if accounting, ok := device.GetDevices()[deviceType].(device.CoreMaskAccounting); ok {
  +		total, allocated = accounting.CountAllocatedCores(total), accounting.CountAllocatedCores(allocated)
  +	} else if !strings.HasPrefix(strings.ToUpper(deviceType), "AMD") {
  +		return float64(total), float64(allocated)
  +	}
  ```
  </details>

- **多阶段(init + 普通容器)峰值用量合并时,core-mask 后端改为"按位并集"而不是"取最大值"。** 新增 `peakCores(dev, a, b)`:实现 `CoreMaskAccounting` 的后端调 `accounting.AccumulateCores(a, b)` 并集掩码,其余后端仍 `max`。`updatePeakUsage` 与 `applyPeakUsage` 两处的 `if dl.Device.Usedcores > p.usedcores` 都被替换。原问题:init 阶段与主容器阶段可能占不同的 core ID,取最大掩码值会漏掉低位 core,导致同一张卡的核被重复分配。
  <details><summary>代码依据 pkg/scheduler/score.go</summary>

  ```diff
  +// peakCores merges the core usage of two scheduling phases on one device.
  +// Core-mask backends union the masks, since the phases can hold different
  +// core IDs. Other backends keep the larger count.
  +func peakCores(dev *device.DeviceUsage, a, b int64) int64 {
  +	if accounting, ok := device.GetDevices()[dev.DeviceVendor].(device.CoreMaskAccounting); ok {
  +		return accounting.AccumulateCores(a, b)
  +	}
  +	return max(a, b)
  +}
  -		if dl.Device.Usedcores > p.usedcores {
  -			p.usedcores = dl.Device.Usedcores
  -		}
  +		p.usedcores = peakCores(dl.Device, p.usedcores, dl.Device.Usedcores)
  ```
  </details>

- **昇腾节点的健康/缓存失效判据从"注册注解"扩成"注解 + hami-core 支持 + ENPU 支持"的指纹。** `Devices.CheckHealth` 原来只把 `n.Annotations[dev.nodeRegisterAnno]` 传给 `device.CheckHealth` 当变更标识,节点的 hami-core/ENPU 能力标签变化(进而改变 core 预算)不会触发 Fit 用的 Node 缓存刷新。现在拼成 `fmt.Sprintf("%q:%t:%t", anno, nodeSupportsHamiCore(n), nodeSupportsENPU(n))`。
  <details><summary>代码依据 pkg/device/ascend/device.go</summary>

  ```diff
  -	return device.CheckHealth(devType, dev.GetResourceNames().ResourceCountName, n, n.Annotations[dev.nodeRegisterAnno])
  +	// Both capabilities affect the device core budget and the cached Node
  +	// used by Fit, even if the registration annotation itself did not change.
  +	fingerprint := fmt.Sprintf("%q:%t:%t", n.Annotations[dev.nodeRegisterAnno], dev.nodeSupportsHamiCore(n), dev.nodeSupportsENPU(n))
  +	return device.CheckHealth(devType, dev.GetResourceNames().ResourceCountName, n, fingerprint)
  ```
  </details>

- **NVIDIA 后端对"显式申请 0 张卡"的 Pod 不再默认独占算力。** `defaultExclusiveCoreIfNeeded` 原判据是 `resourcePresent(ctr, countName)`(只看资源项是否存在),`nvidia.com/gpu: 0` 会被当成有卡并补上独占 core 默认值;现在改成读取数量并 `count.IsZero()` 时返回 false。
  <details><summary>代码依据 pkg/device/nvidia/device.go</summary>

  ```diff
  -	if countName == "" || !resourcePresent(ctr, countName) {
  +	count, present := resourceQuantity(ctr, countName)
  +	if !present || count.IsZero() {
   		return false
   	}
  ```
  </details>

- **vGPUmonitor 的 NVML 调用被抽成可注入的 `gpuNVML` 结构,且单卡采集失败不再被吞掉。** `ClusterManagerCollector` 新增 `nvml *gpuNVML` 字段与 `gpuLibrary()`(未注入则回落到真实 `nvml.Init/Shutdown/DeviceGetCount/DeviceGetHandleByIndex`);`collectGPUInfo` 从"打日志后 `return nil`"改为 `errors.Join(errs...)`,Prometheus 抓取因此能看到采集失败。remotegpu collector 同向改造:`serverURL` 从返回空串改为返回 error,Lupine server 地址注解无法解析的 pod 现在计入采集失败而不是被静默跳过。
  <details><summary>代码依据 cmd/vGPUmonitor/metrics.go、pkg/monitor/remotegpu/collector.go</summary>

  ```diff
  +type gpuNVML struct {
  +	init          func() nvml.Return
  +	shutdown      func() nvml.Return
  +	deviceCount   func() (int, nvml.Return)
  +	deviceByIndex func(int) (nvml.Device, nvml.Return)
  +}
  +	var errs []error
   	for ii := range devnum {
   		if err := cc.collectGPUDeviceMetrics(ch, ii); err != nil {
  -			klog.Error("Failed to collect metrics for GPU device ", ii, ": ", err)
  +			errs = append(errs, fmt.Errorf("GPU device %d: %w", ii, err))
   		}
  -	return nil
  +	return errors.Join(errs...)
  ```
  ```diff
  -func (c *Collector) serverURL(pod *corev1.Pod) string {
  +func (c *Collector) serverURL(pod *corev1.Pod) (string, error) {
   	_, port, err := net.SplitHostPort(pod.Annotations[remote.LupineServerAnno])
   	if err != nil {
  -		return ""
  +		return "", fmt.Errorf("pod %s/%s has no valid Lupine server address: %w", pod.Namespace, pod.Name, err)
  ```
  </details>

- **调度器 outcome 指标补齐零值初始化,`hami_scheduler_bind_rollbacks_total` 此前完全不预置、`rate()` 看不到首次增长。** `NewSchedulerOutcomeMetrics` 构造时就为 `unknown`/`mixed` 两个 deviceType 预置失败与回滚序列;新增 `initBindRollbacks` 覆盖 `FailureReasonLock`/`AnnotationPatch`/`Bind` 三个原因。
  <details><summary>代码依据 pkg/metrics/scheduler.go</summary>

  ```diff
  +	for _, deviceType := range []string{"unknown", "mixed"} {
  +		m.initAllocationFailures(deviceType)
  +		m.initBindRollbacks(deviceType)
  +	}
  +func (m *SchedulerOutcomeMetrics) initBindRollbacks(deviceType string) {
  +	for _, reason := range []SchedulerFailureReason{FailureReasonLock, FailureReasonAnnotationPatch, FailureReasonBind} {
  +		m.bindRollbacks.With(m.labels("bind", deviceType, reason)).Add(0)
  +	}
  +}
  ```
  </details>

- **构建与外部组件版本:Go 1.27.4 → 1.27.5(`version.mk` 与 4 个 Dockerfile 同步),Lupine client/server 镜像首次带上产品版本号 `v2.3.1-cuda-13.3.1-ubuntu24.04` 并换 digest。** 后者说明 Lupine 本体在独立发版,chart 的 `devices.remotegpu.clientImage` 与 server tag 需要与之配套升级。
  <details><summary>代码依据 charts/hami/values.yaml、version.mk</summary>

  ```diff
  -    clientImage: "ghcr.io/lupinemachines/lupine-client:cuda-13.3.1-ubuntu24.04@sha256:fe0e8c28..."
  +    clientImage: "ghcr.io/lupinemachines/lupine-client:v2.3.1-cuda-13.3.1-ubuntu24.04@sha256:46359c52..."
  -        tag: "cuda-13.3.1-ubuntu24.04@sha256:79f02352..."
  +        tag: "v2.3.1-cuda-13.3.1-ubuntu24.04@sha256:ae875ad9..."
  -GOLANG_IMAGE=golang:1.27.4-bookworm@sha256:4fa7c968...
  +GOLANG_IMAGE=golang:1.27.5-bookworm@sha256:d4287285...
  ```
  </details>

### 后续发展方向 [AI]

- **remotegpu(Lupine 远程 GPU)仍处在"把预订生命周期做对"的阶段,还不是稳定能力。** 本期 18 个提交里有 6 个属于 remotegpu:预订 pin/unpin、endpoint 归属、整数校验、init 容器语义比较、指标改名、采集失败上报。预订是进程内 `pool`(`binding`/`held`/`heldEndpoints` 三张 map)+ Pod 注解回读的组合,没有外部一致性存储,调度器重启或多副本场景的行为在 diff 里看不到任何处理。对我们产品的启示:远程 GPU 池化若要对标,优先设计预订状态的持久化与多副本协调,HAMi 目前这条路径不适合直接承接生产多租户。证据只覆盖 `pool.go`/`device.go`/`scheduler.go` 的本期 hunk,未展开 PR 讨论,也未看 Lupine server 侧实现。
- **多厂商 core 口径正在收口到 `CoreMaskAccounting` 接口,"百分比算力"与"位掩码算力"两套语义开始被显式区分。** 本期 `device.CoreCount` 下沉 + `peakCores` 并集 + 指标跳过无容量样本,三处都是同一动作:把"`Usedcores` 到底是计数还是掩码"的判断从调用点挪到接口。这条路径的落点是"核级(core-ID 级)分配"而不是"百分比时分",与 HAMi 传统的 hook/时分软切分是两套账。对我们产品的启示:如果我们的调度抽象里 GPU 算力只有一个百分比字段,接 HAMi 新后端(含 AMD CU、AWS Neuron)时会算错,需要提前预留"核集合"表达。证据只覆盖打分/指标/峰值合并三处,未见哪些后端实际实现了 `AccumulateCores`,也未见 hook 侧(HAMi-core)有对应改动——HAMi-core 本期无提交。
- **准入与配置校验在整体转向 fail-fast,升级会把"原来静默容忍"的配置变成启动/渲染失败。** `enpuPolicy` 非法值从回落 `elastic` 改为 `fail`、webhook 从 500 改 Denied、remotegpu 非法数量在 `MutateAdmission` 直接拒、rdma 侧同类改动在昇腾生态也已出现。对我们产品的启示:若基于 HAMi chart 二次封装,升级前必须扫一遍现网 values 里的 `devices.ascend.enpuPolicy` 和 device-config 的 `vnpus.enpuPolicy`,否则 Helm 渲染即失败。证据只覆盖 `vnpu.go`/`_helpers.tpl`/`webhook.go`,未核对 v2.11.x release 分支是否回合。

## Project-HAMi/HAMi-WebUI: 34a46049 -> 49f53b99

- 比较: 34a460494f6ccc4c5f19dc54595a4cccefcb0f39 -> 49f53b99 | ahead=5 | files=97 | Release: v1.3.0
- 全量比较: https://github.com/Project-HAMi/HAMi-WebUI/compare/34a460494f6ccc4c5f19dc54595a4cccefcb0f39...49f53b994da5fb0ea098c356aa3cad283581ff95

### AI 总结重点(源码 diff 为据)

- **调度诊断的"结论"从前端上移到后端:`SchedulingPod` 新增 `diagnostic_stage`(字段 24)与 `failure_code`(字段 25),由后端 `FinalizeDiagnosis()` 唯一判定。** `diagnostic_stage` 枚举 12 档(waiting / gated / preallocated / bind_failed / allocating / allocation_failed / node_admission_failed / bound_unobserved / bound / terminating / finished / unknown),`ResolveDiagnosticStage` 的判定顺序明确把 `hami.io/bind-phase` 注解置于 Filter 期写入的预分配注解之上;`failure_code` 由 `ClassifySchedulingFailureCode` 从失败文本分类出 `bind_node_lock`/`allocation_numa_refit`/`allocation_mig`/`allocation_no_binding_pod` 等子码。注意分类走的是失败消息的关键词匹配(如 "numa refit"、"no binding pod found"),HAMi 侧文案变动会直接影响子码准确性。
  <details><summary>代码依据 server/api/v1/scheduling_types.proto、server/internal/biz/scheduling.go</summary>

  ```diff
  +  // Authoritative Pod-level diagnostic stage derived on the backend:
  +  // waiting, gated, preallocated, bind_failed, allocating, allocation_failed,
  +  // node_admission_failed, bound_unobserved, bound, terminating, finished, or unknown.
  +  string diagnostic_stage = 24;
  +  string failure_code = 25;
  ```
  ```diff
  +func (p *SchedulingPod) FinalizeDiagnosis() {
  +	p.DiagnosticStage = ResolveDiagnosticStage(p)
  +	p.FailureCode = ClassifySchedulingFailureCode(p.DiagnosticStage, p.BindFailureMessage)
  +}
  +	if pod.NodeName != "" {
  +		// Explicit bind-phase takes precedence over reservation annotations written during Filter.
  +		if pod.BindPhase == "failed" { return "allocation_failed" }
  +		if pod.BindPhase == "allocating" { return "allocating" }
  +		if pod.BindPhase == "success" || len(pod.AllocatedContainers) > 0 { return "bound" }
  +		return "bound_unobserved"
  +	}
  +	case "bind_failed":
  +		if HasBindNodeLockEvidence(lower) { return "bind_node_lock" }
  ```
  </details>

- **不可调度原因从"一串 code 字符串"升级为结构化 `SchedulingReasonBreakdown`,带节点计数、卡级分子/分母与同组标识。** 新 message 9 个字段:`code`、`source`(hami / kubernetes / unknown)、`node_count`、`card_numerator`/`card_denominator`(解析 `"<k>/<n> <Code>"` 形式)、`resource_name`、`background`(非候选的背景子句被降权到 HAMi 卡级原因之后)、`raw_clause`、`clause_group`(同一节点组的多条 HAMi 子句关联)。同时 `SchedulingPod` 加 `total_nodes` 与 `has_unrecognized_clauses`,后者意味着前端能显式提示"有未识别子句",解析器(新文件 `server/internal/data/scheduling_parser.go`,660 行)未覆盖的文案不会被静默丢弃。
  <details><summary>代码依据 server/api/v1/scheduling_types.proto</summary>

  ```diff
  +message SchedulingReasonBreakdown {
  +  string code = 1;
  +  // hami, kubernetes, or unknown.
  +  string source = 2;
  +  int32 node_count = 3;
  +  // for AllocatedCardsInsufficientRequest, numerator is matched cards out of denominator;
  +  // for card-level HAMi reasons, numerator is failing cards out of denominator candidate cards.
  +  int32 card_numerator = 4;
  +  int32 card_denominator = 5;
  +  // True for non-candidate background clauses demoted behind target HAMi card reasons.
  +  bool background = 7;
  +  // Non-zero group identifier linking multiple HAMi clauses emitted for the same node group.
  +  int32 clause_group = 9;
  +}
  ```
  </details>

- **WebUI 开始直接读取 HAMi 的互斥节点锁注解 `hami.io/mutex.lock`,并判定锁持有者身份。** 新 message `SchedulingNodeLock` 带 `node_name`/`node_uid`/`raw_value`/`locked_at`/`holder_namespace`/`holder_pod_name`/`holder_status`(present / not_found / replaced / unreadable)/`is_self_pod`;`SchedulingDetail` 相应加 `NodeLock *SchedulingNodeLock` 与 `TargetNodeUID`。结合 HAMi 主仓本期对节点锁的归属校验改造,两边是同一个问题的前后端两侧:"Pod 卡在 bind 是因为谁拿着锁"现在可以在控制台定位到具体 Pod。
  <details><summary>代码依据 server/api/v1/scheduling.proto、server/internal/data/scheduling_pod.go</summary>

  ```diff
  +message SchedulingNodeLock {
  +  string node_name = 1;
  +  string node_uid = 2;
  +  string raw_value = 3;
  +  string locked_at = 4;
  +  string holder_namespace = 5;
  +  string holder_pod_name = 6;
  +  // present, not_found, replaced, or unreadable (empty when the lock annotation carries no holder identity).
  +  string holder_status = 7;
  +  bool is_self_pod = 8;
  +}
  ```
  ```diff
   const (
   	schedulingGPUIndex         = "scheduling-gpu-candidate"
   	schedulingAssignedIndexKey = "hami-assigned"
  +	hamiNodeLockAnnotation     = "hami.io/mutex.lock"
   )
  ```
  </details>

- **设备约束注解被语义化:`SchedulingConstraint` 新增 `kind` 字段,枚举 14 种 HAMi 设备约束。** 枚举值 `useGpuType`/`noUseGpuType`/`useGpuUuid`/`noUseGpuUuid`/`vgpuMode`/`vnpuMode`/`numaBind`/`linkBind`/`sgpuQosPolicy`/`sgpuAppClass`/`nodePolicy`/`gpuPolicy`/`numaAlignment`,未识别时为空串。这是控制台第一次把 HAMi 的注解约束按语义分类而不是原样展示 key/value。
  <details><summary>代码依据 server/api/v1/scheduling_types.proto、server/internal/biz/scheduling.go</summary>

  ```diff
   message SchedulingConstraint {
     string name = 1;
     string value = 2;
  +  // Semantic device constraint kind when recognized by the backend (e.g. useGpuType,
  +  // noUseGpuType, useGpuUuid, noUseGpuUuid, vgpuMode, vnpuMode, numaBind, linkBind,
  +  // sgpuQosPolicy, sgpuAppClass, nodePolicy, gpuPolicy, numaAlignment), or "".
  +  string kind = 3;
   }
  ```
  ```diff
  -type SchedulingConstraint struct{ Name, Value string }
  +type SchedulingConstraint struct{ Name, Value, Kind string }
  ```
  </details>

- **海光 HCU/DCU 的两个 AllocationDialect 合并成一个,按"主前缀优先 + 别名回落"选择,避免重复记账;并新增 HAMi v2.11.1 的 `resourcePrefix` 兼容。** `NewHCUAllocationDialect`/`NewDCUAllocationDialect` 被删除,改为 `NewAllocationDialect(selectors Selectors)`;registry 的 `AllocationConfig` 相应加 `HygonSelectors`。无法判定归属时返回 `Ambiguous`,把 HCU、DCU 两条都标成 `resourceview.Unknown` + `reason: "unverified"` 并登记为 `UnreadableAllocation`,而不是猜一个。device-config 解析侧新增 `HygonPrefix`、`validHygonResourcePrefix`(镜像 HAMi 的"全小写字母数字且必须含 cu"规则)与 `Snapshot.HygonResourcePrefix()`,非法前缀进 `Issues` 而不是生效。
  <details><summary>代码依据 server/internal/provider/hygon/dialect.go、server/internal/provider/registry/registry.go、server/internal/devicecatalog/parse.go</summary>

  ```diff
  -// NewHCUAllocationDialect returns the AllocationDialect for Hygon HCU Pods.
  -func NewHCUAllocationDialect() provider.AllocationDialect { return inventoryDialect{hcu: true} }
  -func NewDCUAllocationDialect() provider.AllocationDialect { return inventoryDialect{hcu: false} }
  +// NewAllocationDialect returns the unified AllocationDialect for Hygon Pods,
  +// applying primary-first prefix selection and alias fallback without double-counting.
  +func NewAllocationDialect(selectors Selectors) provider.AllocationDialect {
  +	return allocationDialect{selectors: selectors}
  +}
  +	if choice.Ambiguous {
  +		for _, kind := range []string{HygonHCUDevice, HygonDCUDevice} {
  +			source.Source.State, source.Source.Reason = resourceview.Unknown, "unverified"
  ```
  ```diff
  -		hygon.NewHCUAllocationDialect(),
  -		hygon.NewDCUAllocationDialect(),
  +		hygon.NewAllocationDialect(cfg.HygonSelectors),
  ```
  ```diff
  +		if prefix := strings.TrimSpace(h.ResourcePrefix); prefix != "" {
  +			if !validHygonResourcePrefix(prefix) {
  +				parsed.Issues = append(parsed.Issues, fmt.Sprintf("hygon resourcePrefix %q must match ^[a-z0-9]+$ and contain \"cu\"", prefix))
  +			} else {
  +				parsed.HygonPrefix = prefix
  +				names.Count = resolveHygonResourceName(names.Count, "hygon.com/"+prefix+"num", "hygon.com/hcunum")
  ```
  </details>

- **监控后端识别从"读 Prometheus buildinfo 取版本"升级为"识别后端类型",新增 VictoriaMetrics 探测,`about.proto` 加 `backend_kind`。** 新文件 `server/internal/data/prom/metadata.go`(199 行)实现 `Client.BackendInfo`:先打 `/api/v1/status/buildinfo`(只允许同源、最多 10 跳重定向、响应体上限 64KiB),用正则 `^v?(\d+)\.\d+\.\d+` 要求 major ≥ 2 以排除复用 Prometheus buildinfo 结构的 Thanos Query(0.x)与 Cortex(1.x);仅当 buildinfo 缺少原生字段且无冲突产品标记时,再做一次不跟随重定向的 `/vmui/config.json` 探测判定 VictoriaMetrics。`AboutService.readSnapshot` 把 `v1.NewAPI(conn).Buildinfo(ctx)` 整个换掉。
  <details><summary>代码依据 server/internal/data/prom/metadata.go、server/internal/service/about.go</summary>

  ```diff
  +// Prometheus introduced /api/v1/status/buildinfo in v2.14.0, so any authentic
  +// Prometheus release serving it reports a major version >= 2. Requiring this
  +// release shape prevents 0.x (Thanos Query) and 1.x (Cortex) servers that reuse
  +// Prometheus's buildinfo struct from being mislabeled as Prometheus.
  +var prometheusReleaseVersion = regexp.MustCompile(`^v?(\d+)\.\d+\.\d+(?:[-+].+)?$`)
  +	if hasNativePrometheusBuildFields(envelope.Data) { ... }
  +	return c.probeVictoriaMetrics(ctx, c.vmuiHTTPClient()), nil
  ```
  ```diff
  -		conn, _ := s.promClient.Conn()
  -		promBuild, promErr = v1.NewAPI(conn).Buildinfo(ctx)
  +		backendInfo, promErr = s.promClient.BackendInfo(ctx)
  -			Version:            promBuild.Version,
  +			Version:            backendInfo.Version,
  +			BackendKind:        backendKind,
  ```
  </details>

- **内置资源名表从散落常量收拢到新文件 `devicecatalog/defaults.go`,并明确"候选识别"与"单位语义"分离。** `builtinResourceSpecs` 把 4 个 NVIDIA key(gpu / gpucores / gpumem / gpumem-percentage)标为 `schedulingFallback: true` 并附 `ResourceMeta`(count / core % / MiB / %),`amd.com/gpu` 只作为原生加速器名登记、不进调度回落集;`IsBuiltinDynamicAcceleratorResource` 用前缀识别 `nvidia.com/mig-*` 与 `amd.com/gpu-*`,注释明确"仅用于候选识别,绝不假定整卡或单位语义"。原来写死在 `scheduling_pod.go` 的 `defaultSchedulingResources` 数组被 `devicecatalog.DefaultSchedulingFallbackNames()` 取代。
  <details><summary>代码依据 server/internal/devicecatalog/defaults.go、server/internal/data/scheduling_pod.go</summary>

  ```diff
  +var builtinResourceSpecs = []builtinResourceSpec{
  +	{name: "nvidia.com/gpu", schedulingFallback: true, displayMeta: &ResourceMeta{Kind: "count", Vendor: "NVIDIA"}},
  +	{name: "nvidia.com/gpucores", schedulingFallback: true, displayMeta: &ResourceMeta{Kind: "core", Unit: "%", Vendor: "NVIDIA"}},
  +	{name: "amd.com/gpu", schedulingFallback: false},
  +}
  +// Used only for candidate recognition, never to assume whole-card or unit semantics.
  +func IsBuiltinDynamicAcceleratorResource(name string) bool {
  +	return (strings.HasPrefix(name, "nvidia.com/mig-") && ...) || (strings.HasPrefix(name, "amd.com/gpu-") && ...)
  ```
  ```diff
  -var defaultSchedulingResources = []string{
  -	"nvidia.com/gpu", "nvidia.com/gpucores", "nvidia.com/gpumem", "nvidia.com/gpumem-percentage",
  -}
  +	defaults := devicecatalog.DefaultSchedulingFallbackNames()
  ```
  </details>

- **资源归属判定新增"按厂商"通道,原生加速卡池不再只靠硬编码资源名白名单。** `resourcePoolDialect` 加 `vendors map[string]bool`,`OwnsResource` 在 catalog 已加载时先查 `catalog.VendorOfResource(name)`,`native-accelerator-pools` 登记 `Mthreads`/`AMD`;`Snapshot` 新增 `VendorOfResource`/`HasResource`/`PrimeCache`(预计算缓存,避免每个 Pod 事件重建排序列表)。
  <details><summary>代码依据 server/internal/provider/registry/registry.go、server/internal/devicecatalog/catalog.go</summary>

  ```diff
  -func (d resourcePoolDialect) OwnsResource(name string, _ *devicecatalog.Snapshot) bool {
  +func (d resourcePoolDialect) OwnsResource(name string, catalog *devicecatalog.Snapshot) bool {
  +	if catalog.Loaded() && len(d.vendors) > 0 {
  +		if vendor := catalog.VendorOfResource(name); d.vendors[vendor] {
  +			return true
  +		}
  +	}
  -			name: "native-accelerator-pools",
  +			name:    "native-accelerator-pools",
  +			vendors: map[string]bool{"Mthreads": true, "AMD": true},
  ```
  ```diff
  +// PrimeCache precomputes immutable lookup caches on a loaded snapshot so hot
  +// informer paths avoid rebuilding and sorting resource lists on every Pod event.
  +func (s *Snapshot) PrimeCache() {
  ```
  </details>

### 后续发展方向 [AI]

- **WebUI 正在成为 HAMi 的"可解释调度"门面,而不只是用量看板。** 一次性落地的 `diagnostic_stage` + `failure_code` + `SchedulingReasonBreakdown` + `SchedulingNodeLock` 四件套,目标很清楚:让用户在控制台回答"这个 Pod 为什么没调度上、卡在哪个阶段、是谁的锁、哪几张卡不满足"。对我们产品的启示:这是企业级交付里最高频的支持工单类型,HAMi 上游已经把判定逻辑下沉到后端并结构化成 proto,若我们自研控制台,可以直接对齐这套字段语义而不是另造一套。证据只覆盖 proto 与 `biz/scheduling.go` 的 hunk,未读 660 行新解析器 `scheduling_parser.go` 的全部实现,也未看前端 `SchedulingDrawer.vue` 的最终呈现。
- **诊断链路的脆弱点在于"靠失败消息关键词分类"。** `ClassifySchedulingFailureCode` 与 `hasNumaRefitEvidence` 用的是 `strings.Contains(lower, "numa refit")`、`"no binding pod found"` 之类的文本匹配,HAMi 主仓改一句错误文案就会让子码退化为笼统的 `bind_failed`/`allocation_failed`。方向上这套机制要么推动 HAMi 侧输出结构化原因码,要么长期维护文案映射表。证据只覆盖本期 `biz/scheduling.go` 的分类函数,未核对 HAMi 主仓是否有对应的结构化原因码提案(本期 HAMi 无 `docs/proposals` 改动)。
- **多厂商适配已从"每厂商一套 dialect"进化到"catalog 驱动 + 厂商表 + 歧义显式标注"。** 海光两个 AllocationDialect 合一、registry 按 vendor 判归属、歧义时标 `Unknown`+`unverified` 而不是猜,三处指向同一方向:接新卡厂商的成本从"写新 dialect"降到"在 device-config 里声明资源名与前缀"。对我们产品的启示:这与我们自己接新加速卡的"provider 注册"路线一致,但 HAMi 多走了一步——把"识别不出来"做成一等状态显式暴露给用户。证据只覆盖 hygon/registry/devicecatalog 的本期 hunk,未验证其他厂商(metax / mlu / ascend)是否已全部迁到 catalog 驱动。

## 本期无实质改动

<details><summary>展开</summary>

- Project-HAMi/HAMi-core:f0288c05,无新提交(软切分 hook 内核连续三期无改动;Dockerfile 仍只拷 `libvgpu.so`,Vulkan 软切分未落地)
- Project-HAMi/volcano-vgpu-device-plugin:c0032095,无新提交
- Project-HAMi/ascend-device-plugin:11b04448,无新提交

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=4fd1b56a2314745b5cc3a869701babda436a967c branch=master release=v2.11.1 scanned=2026-12-11 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f0288c05339a5bbd568e534141688978a2b45c4f branch=main release=— scanned=2026-12-11 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-11 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=49f53b994da5fb0ea098c356aa3cad283581ff95 branch=main release=v1.3.0 scanned=2026-12-11 -->
