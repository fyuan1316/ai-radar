# HAMi diff 雷达 2026-12-15

## 摘要
- **HAMi-WebUI 正式发布 v2.0.0(跨 major,自 v1.3.0)**:单镜像重写后首个正式版,不能原地升级。本期区间(26 提交)补齐了发版前的最后几项改动:Prometheus 查询可加集群标签作用域以支持共享多集群后端;新增 Cambricon MLU 遥测 dialect,MetaX 新增原生遥测;NVIDIA MIG 按 DCGM profiling 计算实例活跃度;容器算力利用率改为"活跃度/配额"、不封顶;删除 `hami_pool_*` 等 4 个指标和 MonitorService;捆绑的 dcgm-exporter 默认关闭。
- **HAMi 软切分监控修了一个长期虚高问题**:用 `_exit` 或被信号杀掉的进程不会执行 HAMi-core 的退出清理,其共享内存槽位一直报"已用显存"。vGPUmonitor 新增 `ProcessInventory`,用 NVML 进程表和 procfs cgroup 双重核对,把已退出进程的槽位排除出容器用量(需要 hostPID)。另有 6 个调度/注册修复:拓扑分数缓存刷新、remotegpu 节点重建后重新注册、AMD 空清单清理、超节点百分比显存截断与 Fit 对齐等。
- **HAMi-core 显存记账再补一块**:销毁、重置或最终释放 CUDA context 时,该 context 的 `cuMemAlloc`/Pitch/Managed 分配会退还配额(此前没有 `cuMemFree` 就永久占额);容器空闲计时改为从第一个进程起算,后续进程 attach 不再重置;dlsym/cuGetProcAddress 查表由 `strcmp` 链改为哈希表。

## 当日重要改变
- HAMi-WebUI [版本跨档] v1.3.0 → v2.0.0(2026-12-14 发布)。Release 要求 HAMi 2.10.x/2.11.x;从 1.3 升级必须用 `helm upgrade --reset-values`;8000 端口只剩 `/metrics`+`/readyz`;`hami_device_hardware_health` 改名为 `hami_device_last_xid_error_code`。 https://github.com/Project-HAMi/HAMi-WebUI/releases/tag/v2.0.0
- HAMi-WebUI [弃用/移除] 删除 `hami_pool_vgpu_count`/`hami_pool_vmemory_size`/`hami_pool_vcore_size`/`hami_system_component_health` 四个指标,info 指标删掉空的 `device_no`/`driver_version` 标签(server/internal/exporter/metrics.go)。 https://github.com/Project-HAMi/HAMi-WebUI/pull/427
- HAMi-WebUI [弃用/移除] 删除 `MonitorService.QueryInstant`(任意 PromQL 即时查询透传)及 `server/api/v1/monitor.proto`;捆绑的 `dcgm-exporter.enabled` 默认值 true→false。 https://github.com/Project-HAMi/HAMi-WebUI/pull/421 https://github.com/Project-HAMi/HAMi-WebUI/pull/435
- HAMi-WebUI [新能力] 新增 `provider/mlu/telemetry_dialect.go`;`DefaultTelemetryDialects()` 新注册 `mlu.NewTelemetryDialect()` 与 `metax.NewNativeTelemetryDialect()`,MLU 首次接入物理遥测。 https://github.com/Project-HAMi/HAMi-WebUI/pull/423
- HAMi-WebUI [架构方向] `docs/proposals/chart-2-single-image.md` 与 `web-entry-and-embedding.md` 补"v2.0.0 实现说明",写明浏览器 API 路由由 `/api/vgpu/v1/*` 迁到 `/api/v1/*`。 https://github.com/Project-HAMi/HAMi-WebUI/pull/442
- HAMi:无命中(7 个 fix,未改 API/CRD/proposal)。HAMi-core:无命中(未新增 hook 类型或目录)。

## Project-HAMi/HAMi: fcebce91 -> 60ccf068
- 比较: fcebce91c6fbf45ed4ecd0bfcc125cdcd1fe610f -> 60ccf068 | ahead=7 | files=26 | Release: v2.11.1
- https://github.com/Project-HAMi/HAMi/compare/fcebce91c6fbf45ed4ecd0bfcc125cdcd1fe610f...60ccf068bb98c7a3d731fba69171886c941051b5
- 说明:helper 的节选没有覆盖 `register.go`、`server.go`、`amd/device.go`、`scheduler.go` 四个小改动源文件,`exited_processes.go` 也在第 80 行处截断;以下这些 patch 是用 compare API 补拉的。

### AI 总结重点(源码 diff 为据)
- **vGPUmonitor 排除"已退出但未清理"进程的显存/算力槽位(#3672,软切分监控口径修正)**。新增 `pkg/monitor/nvidia/exited_processes.go`(+422),核心类型是 `ProcessInventory`:
  1. 先 `Snapshot()` 冻结当前槽位,取出有用量的 PID(`BusyProcesses()`);
  2. 用 NVML `DeviceGetHandleByUUID` 列出卡上进程,读 `/proc/<pid>/cgroup` 判断进程归属,排除属于其他 Pod 或本 Pod 兄弟容器的进程;
  3. NVML 没列出的 PID,再扫 procfs 中属于本容器 cgroup 的存活进程。之所以要这一步:`cuMemCreate` 分配的显存在 context 销毁后仍在,所以 NVML 不列出不等于进程已死;
  4. 两边都找不到的 PID 才通过 `WithoutProcesses(exited)` 排除出 `DeviceMemoryContextSize` 等累计值。

  `v0/spec.go` 与 `v1/spec.go` 把原来的 `status == 0` 判断换成 `counted(status, pid)`。`NewProcessInventory()` 要求进程处在 host PID namespace(`pid:[4026531836]`),否则返回错误;metrics.go 遇到这个错误会退回旧口径,只在首次打一条 Info 日志。**对比旧行为**:进程以 `_exit` 或被信号结束时,HAMi-core 的退出钩子不执行,槽位 status 不清零,监控会一直报这部分已经被驱动释放的显存,直到容器内另一个进程做清理。
  <details><summary>代码依据 pkg/monitor/nvidia/v1/spec.go</summary>

  ```diff
   type Spec struct {
   	sr *sharedRegionT
  +	// exited holds the PIDs of slots to leave out of the device totals.
  +	exited map[int32]struct{}
  +	// procs, when frozen, replaces the live process slots.
  +	procs  []shrregProcSlotT
  +	frozen bool
   }
  +// counted reports whether a slot's usage belongs in the device totals.
  +func (s Spec) counted(status, pid int32) bool {
  +	if status == 0 {
  +		return false
  +	}
  +	_, gone := s.exited[pid]
  +	return !gone
  +}
  +// WithoutProcesses returns a Spec whose device totals leave out the slots of
  +// the given container PIDs. HAMi-core clears a slot's status when its process
  +// exits normally, but not when the process ends with _exit or a signal.
   func (s Spec) DeviceMemoryContextSize(idx int) uint64 {
   	v := uint64(0)
   	for _, p := range s.activeProcs() {
  -		if p.status == 0 {
  +		if !s.counted(p.status, p.pid) {
  ```
  </details>
  <details><summary>代码依据 pkg/monitor/nvidia/exited_processes.go(补拉)</summary>

  ```diff
  +const initPIDNamespace = "pid:[4026531836]"
  +func NewProcessInventory() (*ProcessInventory, error) {
  +	link, err := os.Readlink("/proc/self/ns/pid")
  +	...
  +	if link != initPIDNamespace {
  +		return nil, errors.New("not in the host PID namespace")
  +	}
  +	// NVML stops listing a process when its last CUDA context is destroyed,
  +	// but memory it got from cuMemCreate stays allocated until cuMemRelease.
  +	// Only a slot whose PID no process of the container has any more is left
  +	// out, as HAMi-core decides inside the container.
  +	alive, err := inv.containerProcesses(c.PodUID, containerStatus(pod, c.ContainerName))
  +	...
  +	switch s := snapshot.(type) {
  +	case v1.Spec:
  +		return s.WithoutProcesses(exited), nil
  ```
  </details>
  <details><summary>代码依据 cmd/vGPUmonitor/metrics.go</summary>

  ```diff
  +	inventory, err := newProcessInventory()
  +	if err != nil {
  +		// Without hostPID this fails on every collection: say it once per outage.
  +		if inventoryUnavailableLogged.CompareAndSwap(false, true) {
  +			klog.Infof("Not checking HAMi-core slots for exited processes: %v", err)
  ...
  +					if inventory != nil {
  +						if live, err := inventory.LiveUsage(c, pod); err != nil {
  ...
  +							usage.Info = live
  ```
  </details>
- **NVIDIA 拓扑分数变化会触发重新注册(#3715)**。`NvidiaGPUDevices` 新增 `reportedTopologyAnnos`。`CheckHealth` 判断"需要重新注册"的条件,从"GPU 数或注册注解变了"扩大到"`RegisterGPUPairScore` 注解的值或有无变了";`GetNodeDevices` 把空串的 pair score 当作"无拓扑"处理,不再尝试解码。旧行为下,device plugin 重新上报 NVLink 分数后,调度器缓存里一直是旧分数。
  <details><summary>代码依据 pkg/device/nvidia/device.go</summary>

  ```diff
  +	topologyValue, topologyPresent := n.Annotations[RegisterGPUPairScore]
  +	topology := topologyAnnotation{value: topologyValue, present: topologyPresent}
  -	if reported != current || reportedRegisterAnno != registerAnno {
  +	if reported != current || reportedRegisterAnno != registerAnno || dev.reportedTopologyAnnos[n.Name] != topology {
  ...
  -	if !ok {
  +	if !ok || pairScores == "" {
  ```
  </details>
- **超节点容量估算的百分比显存改为截断,与 Fit 一致(#3718)**。`countFittingPods` 计算每槽显存时,由 `ceilDiv(Totalmem*pct, 100)` 向上取整改为整数除法截断,并保底 1 MB(注释说明 AMD 等后端需要这个保底)。旧逻辑会让估算出的可放 Pod 数比 Fit 实际能放的少。
  <details><summary>代码依据 pkg/scheduler/superpod.go</summary>

  ```diff
  -				memoryPerSlot = saturatingAdd(
  -					memoryPerSlot,
  -					ceilDiv(saturatingMultiply(usage.Totalmem, percentPerSlot), 100))
  +				// Fit truncates fractional MB. Keep the 1 MB minimum for backends such as AMD.
  +				memoryPerSlot = saturatingAdd(memoryPerSlot,
  +					max(saturatingMultiply(usage.Totalmem, percentPerSlot)/100, 1))
  ```
  </details>
- **摩尔线程整卡/切片混用检查忽略 0 值(#3713)**。`MutateAdmission` 判断"是否申请了 sGPU 资源"时改为要求 `quantity.Sign() > 0`。走整卡路径时删掉值为 0 的 sGPU count/memory/cores 键;走切片路径时删掉值为 0 的整卡资源键。注释给出的原因是:limit 为 0 时 kubelet 仍会检查设备健康。
  <details><summary>代码依据 pkg/device/mthreads/device.go</summary>

  ```diff
  -			if _, ok := rl[corev1.ResourceName(n)]; ok {
  +			if quantity, ok := rl[corev1.ResourceName(n)]; ok && quantity.Sign() > 0 {
  ...
  +		// Kubelet checks device health even for a zero-valued limit.
  +		for _, list := range []corev1.ResourceList{ctr.Resources.Limits, ctr.Resources.Requests} {
  +			if quantity, exists := list[corev1.ResourceName(MthreadsWholeGPUResource)]; exists && quantity.Sign() == 0 {
  +				delete(list, corev1.ResourceName(MthreadsWholeGPUResource))
  ```
  </details>
- **AMD 注册清单为空时不再报错(#3711)**。`GetNodeDevices` 拿到空清单时由返回 `errors.New("no gpu found on node")` 改为返回空列表加 nil,让调度器能正常清掉节点上残留的 AMD 设备。
  <details><summary>代码依据 pkg/device/amd/device.go(补拉)</summary>

  ```diff
  -		return []*device.DeviceInfo{}, errors.New("no gpu found on node")
  +		return []*device.DeviceInfo{}, nil
  ```
  </details>
- **remotegpu 生命周期修复(#3716/#3706)**:
  - 调度器 `onDelNode` 现在也调用 `RemoteGPUDevices.NodeCleanUp`,节点重建后可以重新注册;
  - device plugin 在 remote 模式下启动的 `WatchAndRegister` goroutine 计入 `plugin.workers`,注册路径改用 `PatchNodeStatusCapacityWithContext`/`EmitNodeWarningEventWithContext`,关闭时能取消并等待它退出。
  <details><summary>代码依据 pkg/scheduler/scheduler.go / plugin/server.go / plugin/register.go(补拉)</summary>

  ```diff
  +		if rd, ok := devInstance.(*remotegpu.RemoteGPUDevices); ok {
  +			_ = rd.NodeCleanUp(nodeName)
  +		}
  ...
  +		plugin.workers.Add(1)
   		go func() {
  +			defer plugin.workers.Done()
   			plugin.WatchAndRegister(plugin.disableWatchAndRegister, plugin.ackDisableWatchAndRegister)
  ...
  -		if patchErr := util.PatchNodeStatusCapacity(node, resList); patchErr != nil {
  +		if patchErr := util.PatchNodeStatusCapacityWithContext(plugin.operationContext(), node, resList); patchErr != nil {
  ```
  </details>

### 后续发展方向 [AI]
- **监控层开始独立核对内核记账**:#3672 不再完全信任 HAMi-core 共享内存里的槽位状态,改由宿主侧用 NVML 加 procfs 做第二次核对。代价是 vGPUmonitor 必须开 hostPID 才能生效。证据只覆盖 monitor 侧,没看到 chart 有没有为 vGPUmonitor 默认开 hostPID(本期 diff 没改 charts/),所以无法判断默认部署下是否已生效。
- 本期 7 个提交全部是 fix,没有新能力。跟踪项本期都没有进展:`superpodid`/`rackid` 在 patch 中 0 命中,调度器仍未读取这两个 label;libvgpu 子模块和 Dockerfile 都没改,Vulkan layer 仍未打包。

## Project-HAMi/HAMi-core: b13e30a8 -> f698bbee
- 比较: b13e30a8b16ae51d48b6d203b07ee114367c193e -> f698bbee | ahead=18 | files=26 | Release: —
- https://github.com/Project-HAMi/HAMi-core/compare/b13e30a8b16ae51d48b6d203b07ee114367c193e...f698bbeedb0687d02e14e7363f4d97c5741fc1b4
- 说明:`allocator.h`、`context.c`、`memory.c`、`multiprocess_memory_limit.c` 不在 helper 节选里,是补拉的。`hook.c`/`libvgpu.c` 的节选有截断,结论只基于已看到的 hunk(hunk 截断,未覆盖全部)。

### AI 总结重点(源码 diff 为据)
- **context 销毁/重置/最终释放时退还该 context 的显存配额(#476)**:
  - `allocated_device_memory` 新增 `ctx`/`ctx_id` 字段,记录"销毁时会连带释放这块内存的 context 及其代次";
  - `add_chunk`(cuMemAlloc 路径)和新增的 `add_context_chunk_only`(`cuMemAllocPitch_v2`/`cuMemAllocManaged` 改走这里)在分配时记下当前 context;
  - 新增 `chunk_context_destroyed(ctx,id)`:遍历分配链表,把匹配的条目按设备累加后 `release_device_memory` 并移出链表;
  - `cuCtxDestroy_v2`、`cuDevicePrimaryCtxRelease_v2`(最终释放)、`cuDevicePrimaryCtxReset_v2` 都挂上这个回调;reset 之后会重新登记新代次。

  VMM 句柄和 stream-ordered 内存的 ctx 记为 NULL,不参与退还。**对比旧行为**:应用不调 `cuMemFree`、直接销毁 context 时,驱动已经释放了内存,但 HAMi-core 的配额一直被占,之后在同一容器里再分配会被误拒。这与 graph/module/array 已有的 `*_context_destroyed` 是同一模式,本期补上的是最基础的 cuMemAlloc 这一类。
  <details><summary>代码依据 src/allocator/allocator.h / src/cuda/context.c(补拉)</summary>

  ```diff
  +    /* The context whose teardown frees it, and its generation. NULL when
  +     * teardown does not free it (VMM handles, stream-ordered memory). */
  +    CUcontext ctx;
  +    cuuint64_t ctx_id;
  ...
  +int add_context_chunk_only(CUdeviceptr address, size_t size, CUdevice dev);
  +/* Context teardown frees cuMemAlloc, pitch and managed memory without cuMemFree. */
  +void chunk_context_destroyed(CUcontext ctx, cuuint64_t id);
  ...
           array_context_destroyed(ctx, id);
  +        chunk_context_destroyed(ctx, id);
  ```
  </details>
  <details><summary>代码依据 src/allocator/allocator.c</summary>

  ```diff
  +void chunk_context_destroyed(CUcontext ctx, cuuint64_t id) {
  +    size_t refund[CUDA_DEVICE_MAX_COUNT] = {0};
  ...
  +        if (cur->entry->ctx == ctx && cur->entry->ctx_id == id) {
  +            dev = cur->entry->dev;
  +            if (dev >= 0 && dev < CUDA_DEVICE_MAX_COUNT) {
  +                refund[dev] += cur->entry->length;
  +            }
  +            LIST_REMOVE(device_overallocated, cur);
  ...
  +            release_device_memory(dev, refund[dev]);
  ...
  +    if (reset && ctx != NULL) {
  +        /* The handle survives a reset; record its new generation. */
  +        chunk_primary_context(dev, ctx);
  ```
  </details>
  <details><summary>代码依据 src/cuda/memory.c(补拉)</summary>

  ```diff
  -        if (add_chunk_only(*dptr, bytesize, dev) != 0) {
  +        if (add_context_chunk_only(*dptr, bytesize, dev) != 0) {
  ...
  -    if (add_chunk_only(*dptr, actual, dev) != 0) {
  +    if (add_context_chunk_only(*dptr, actual, dev) != 0) {
  ```
  </details>
- **容器空闲计时改为从第一个进程起算(#478)**。`try_create_shrreg` 中:
  - 进程级 `region_info.last_kernel_time` 初值由 `time(NULL)` 改为 0,保证进程启动后很快发起的第一次 launch 也会被记录;
  - 共享区级 `region->last_kernel_time` 只在共享区首次初始化时设为当前时间;
  - 删除"每个 attach 进程都用自己的时间覆盖共享区"那一行。

  旧行为下,任何新进程 attach 都会把容器的"最后一次 kernel 时间"刷新成现在,"N 分钟未发起 kernel 的 vGPU 容器"这类闲置判定可以被不跑 kernel 的进程(例如探活、nvidia-smi 类工具)不断续期。
  <details><summary>代码依据 src/multiprocess/multiprocess_memory_limit.c(补拉)</summary>

  ```diff
  -    region_info.last_kernel_time = time(NULL);
  +    /* Zero, so pre_launch_kernel records this process's first launch even
  +     * when it comes within the record interval of the process start. */
  +    region_info.last_kernel_time = 0;
  ...
  +        /* Start the container's idle time at its first process. Only kernel
  +         * launches move it after this, not later processes attaching. */
  +        atomic_store_explicit(&region->last_kernel_time, (uint64_t)time(NULL), memory_order_relaxed);
  ...
  -    region->last_kernel_time = region_info.last_kernel_time;
  ```
  </details>
- **符号查找改为哈希索引(#484,issue #480)**:
  - `libvgpu.h` 删除逐条 `strcmp` 的 `DLSYM_HOOK_FUNC` 宏链,新增 `cuda_symbol_hash`;
  - `libvgpu.c` 新建 2048 槽的开放寻址表 `cuda_hooks[]`,由 `build_cuda_hook_index()` 一次性注册(同时登记表内名和导出名);
  - `hook.c` 删除每次线性扫 `g_func_map` 的 `get_real_func_name`,以及用 `snprintf` 拼 `_v3`/`_v2` 后缀再试的逻辑,改为预索引的 `struct cuda_procedure`(按位图记录可用版本,`__builtin_ctzll` 遍历)。

  对外行为不变(按 CUDA 版本选 `_v2`/`_v3`、未追踪的 cuGraph* 仍走原生),目标是降低高频 `cuGetProcAddress` 的开销。新增 `test/benchmark/bench_cuda_symbol_lookup.c` 做对比,README 没给结果数据。
  <details><summary>代码依据 src/cuda/hook.c / src/include/libvgpu.h(hunk 截断,未覆盖全部)</summary>

  ```diff
  -const char* get_real_func_name(const char* base_name,int cuda_version) {
  -  for (i = 0; i < sizeof(g_func_map)/sizeof(g_func_map[0]); ++i) {
  -    if (strcmp(entry->func_name, base_name) != 0) continue;
  +static void *find_symbols_in_table(const struct cuda_procedure *procedure, const char *symbol, int version) {
  +    for (uint64_t candidates = procedure->versions; candidates; candidates &= candidates - 1) {
  +        const CudaFuncMapEntry *entry = &g_func_map[__builtin_ctzll(candidates)];
  ...
  -    snprintf(symbol_v, sizeof(symbol_v), "%s_v3", symbol);
  +    if (procedure->version_three && (function = __dlsym_hook_section(NULL, procedure->version_three)))
  ...
  -#define DLSYM_HOOK_FUNC(f)                                       \
  -    if (0 == strcmp(symbol, exported_names ? DLSYM_HOOK_NAME(f) : #f)) { \
  -        return (void*) f; }                                      \
  +static inline uint32_t cuda_symbol_hash(const char *name, size_t length) {
  ```
  </details>
- **工程侧**:
  - `hack/check_cuda_hook_consistency.py` 的正则要求匹配到函数体 `{`,并先去掉 C 注释,避免把声明或注释里的签名当成 wrapper 定义(#485);
  - `build.sh` 对路径加引号,支持路径含空格(#487);CMake 修正 Vulkan 测试路径过滤(#486);
  - 构建镜像 `nvidia/cuda` 13.5.0→13.5.1(dependabot)。
  <details><summary>代码依据 hack/check_cuda_hook_consistency.py / build.sh(补拉)</summary>

  ```diff
  -        r"(?:[A-Za-z_][A-Za-z0-9_]*\s+)*(cu[A-Za-z0-9_]+)\s*\(",
  +        r"(?:[A-Za-z_][A-Za-z0-9_]*\s+)*(cu[A-Za-z0-9_]+)\s*\([^;{}]*\)\s*\{",
  -        definitions.update(pattern.findall(read_text(path)))
  +        definitions.update(pattern.findall(strip_c_comments(read_text(path))))
  ...
  -root_dir=$(cd $(dirname $0); pwd)
  -cd $root_dir
  +cd "$(dirname "$0")"
  ```
  </details>

### 后续发展方向 [AI]
- **显存记账向"context 生命周期全覆盖"收敛**:graph、module、array、chunk 四类现在都挂在 context destroy/reset/release 上。还没有挂接的是 VMM 句柄和 stream-ordered pool,diff 里明确把它们设为 `ctx=NULL`,依赖各自的释放 API。证据只覆盖 allocator/context 两层,没有逐个测试用例展开。
- **闲置检测语义在为上层回收策略打基础**:`last_kernel_time` 改为容器级、只被 kernel launch 推进,可以直接作为"N 分钟未用 GPU 即回收/告警"的输入。但本期 HAMi 主仓没有出现消费 `last_kernel_time` 的调度或监控代码,目前只是内核侧先就位。
- 本期 HAMi 主仓没有 libvgpu bump,以上改动都还没进 HAMi 镜像。

## Project-HAMi/HAMi-WebUI: a2600cb5 -> 2758050b
- 比较: a2600cb54b90b805b06d503e42150618480e4d73 -> 2758050b | ahead=26 | files=300 | Release: v2.0.0
- https://github.com/Project-HAMi/HAMi-WebUI/compare/a2600cb54b90b805b06d503e42150618480e4d73...2758050b0b43a14adf79822ca2bd4c5847feb555
- Release: https://github.com/Project-HAMi/HAMi-WebUI/releases/tag/v2.0.0
- 说明:helper 因 files=300(API 截断,99 个文件无 patch)落入 `__OVERVIEW__`,原因是前端 churn 误触发。下面 server/**、charts/** 的 patch 是逐 commit 打 `commits/{sha}` 补拉的;`packages/web` 约 115 个前端文件没有逐个读。

### AI 总结重点(源码 diff 为据)
- **Prometheus 查询作用域,支持共享多集群监控后端(#421)**:
  - 新增 `server/internal/data/prom/scope.go`,`NewScope(externalLabelMatchers)` 校验精确等值匹配(拒绝空值、`__` 前缀标签名和 NUL),并把这些匹配器追加到每条遥测、探针、趋势 PromQL 选择器上;
  - chart 新增 `externalPrometheus.externalLabelMatchers` 和 `externalPrometheus.headers`(例如多租户 `X-Scope-OrgID`,值从 Secret 文件挂载,不写进 ConfigMap 或环境变量);
  - 同期删除 `MonitorService`(`QueryInstant`:接收调用方传入的任意 PromQL 直接查询)及 `monitor.proto`,并从 wire `ProviderSet` 中移除。
  <details><summary>代码依据 charts/hami-webui/values.yaml / server/internal/data/prom/scope.go</summary>

  ```diff
  +  # Optional exact-equality cluster-level label matchers appended to every
  +  # telemetry, probe, and trend PromQL selector (for example, external_labels
  +  # injected by Prometheus or vmagent when querying a shared multi-cluster
  +  # Prometheus/VM/Thanos/Mimir).
  +  externalLabelMatchers: {}
  +  # Optional custom HTTP headers (for example, multi-tenant X-Scope-OrgID).
  +  headers: {}
  ...
  +func NewScope(externalLabelMatchers map[string]string) (Scope, error) {
  +		if !isValidExternalLabelName(name) {
  +			return Scope{}, fmt.Errorf("invalid external label matcher name %q", name)
  +		if value == "" {
  +			return Scope{}, fmt.Errorf("external label matcher %q value must not be empty", name)
  ```
  </details>
  <details><summary>代码依据 server/internal/service/monitor.go(删除)/ service.go</summary>

  ```diff
  -func (s *MonitorService) QueryInstant(ctx context.Context, req *pb.QueryInstantRequest) (*pb.InstantResponse, error) {
  -	value, err := s.promClient.QueryAt(ctx, req.GetQuery(), at)
  ...
   	NewContainerService,
  -	NewMonitorService,
   	NewSchedulingService,
  ```
  </details>
- **容器算力指标改口径:NVIDIA 改为"活跃度/配额"、不封顶(#425)**。新增 `exporter/container_telemetry.go` 的 `containerCoreMetrics`:
  - **NVIDIA**:`hami_container_core_used` = 整卡尺度的进程 SM 活跃度(可超过 100);`hami_container_core_util` = `100*raw/allocatedCore`,配额 20%、实际活跃 40% 时报 200%;无限额分配不输出;MIG 分配直接返回无数据;
  - **Hygon HCU / MetaX sGPU**:仍封顶 100,按虚拟设备 busy 计;
  - **新增指标**:`hami_webui_container_compute_activity_ratio`(带 `basis` 标签:board_process_sm / virtual_device_busy)、`hami_webui_container_compute_quota_ratio`、`hami_webui_container_allocated_slots`。

  旧 Help 文案写的是"NVIDIA reports allocated-compute activity 0-100"。
  <details><summary>代码依据 server/internal/exporter/container_telemetry.go / metrics.go(补拉)</summary>

  ```diff
  +	case biz.NvidiaGPUDevice:
  +		res := containerCoreResult{
  +			activityRatio: raw / 100,
  +			basis:         computeBasisBoardProcessSM,
  +		if q.coreAllocationKnown && q.allocatedCore > 0 {
  +			res.util = roundToOneDecimal(100 * raw / float64(q.allocatedCore))
  +	case biz.HygonHCUDevice, metax.MetaxSGPUDevice:
  +		activity := math.Min(100, raw)
  ...
  -		Help: "task compute utilization percent; NVIDIA reports allocated-compute activity 0-100, not physical-card utilization",
  +		Help: "task compute utilization percent; NVIDIA reports uncapped activity relative to positive compute quota (100 * activity / quota) and omits unlimited allocations",
  ```
  </details>
- **删除资源池和组件健康指标(#427)**。`hami_pool_vgpu_count`/`hami_pool_vmemory_size`/`hami_pool_vcore_size`/`hami_system_component_health` 不再注册;metrics golden 中删除 `device_no`、`driver_version` 两个空标签。`hami_core_used_avg`/`hami_core_util_avg` 的 Help 改为"当前快照的旧别名,不是滚动均值"。
  <details><summary>代码依据 server/internal/exporter/metrics.go(补拉)</summary>

  ```diff
  -	// Resource pool metrics.
  -	prometheus.MustRegister(HamiPoolVcoreSize)
  -	prometheus.MustRegister(HamiPoolVgpuCount)
  -	prometheus.MustRegister(HamiPoolVmemorySize)
  -
  -	prometheus.MustRegister(HamiSystemComponentHealth)
  ...
  -		Help: "Actual Core Util percent 0-100 period avg",
  +		Help: "Legacy alias of current-snapshot physical device core utilization percent 0-100 (not a rolling period average)",
  ```
  </details>
- **Cambricon MLU 首次接入物理遥测,MetaX 新增原生遥测(#423)**。`registry.DefaultTelemetryDialects()` 新增两项注册。`mlu.NewTelemetryDialect()` 以 `mlu_exporter` 为源,查询 `mlu_health/utilization/memory_used/memory_total/temperature/power_usage`,用 `vf=""` 排除 SMLU/MIM 实例样本,只取整卡。同一 PR 新增 `resourceview/slotid.go`,用来给 K8s 原生资源池里的 MLU/MetaX 卡生成槽位 ID。按 2026-11-27 起的三类 Dialect 模板,"telemetry 列表变长"才是新硬件纳管的信号,本期属于这种情况。
  <details><summary>代码依据 server/internal/provider/registry/registry.go / mlu/telemetry_dialect.go(补拉)</summary>

  ```diff
   		metax.NewTelemetryDialect(),
  +		metax.NewNativeTelemetryDialect(),
  +		mlu.NewTelemetryDialect(),
   	}
  ...
  +func (inventoryDialect) SourceName() string   { return "mlu_exporter" }
  +	matchers := []prom.Matcher{
  +		prom.Re("node", strings.Join(escapedKeys, "|")),
  +		prom.Eq("vf", ""),
  +	}
  ```
  </details>
- **NVIDIA MIG 实例级活跃度和利用率(#426)**。新增 `provider/nvidia/mig_telemetry.go`(+547)和 `exporter/mig_attribution.go`(+675),从 dcgm-exporter 读取 `DCGM_FI_PROF_GR_ENGINE_ACTIVE`/`DCGM_FI_PROF_GR_ENGINE_UTIL_RATIO`,配合 `DCGM_FI_DEV_FB_USED(_BYTES)` 做归属核对(`collectMigFBWitness`、`reconcileMigGrWithWitness`),再用 `computeSliceWeightedDeviceUtil` 按切片权重算出父卡利用率。实现体未逐行读,结论基于符号和常量。
  <details><summary>代码依据 server/internal/provider/nvidia/mig_telemetry.go(补拉,仅符号)</summary>

  ```diff
  +	dcgmMigProfileSource      = "dcgm_mig_profile"
  +	dcgmProfGrEngineActive    = "DCGM_FI_PROF_GR_ENGINE_ACTIVE"
  +	dcgmProfGrEngineUtilRatio = "DCGM_FI_PROF_GR_ENGINE_UTIL_RATIO"
  +	dcgmMigFBUsed             = "DCGM_FI_DEV_FB_USED"
  +func (inventoryDialect) ReadInstanceProfiling(
  +func reconcileMigGrWithWitness(gr *migGrCollection, witness migFBWitness) {
  +func computeSliceWeightedDeviceUtil(
  ```
  </details>
- **昇腾 ENPU 软切分模式识别(#430)**:
  - `provider/ascend/allocation.go` 新增 `IsENPUMode`(同时接受 HAMi v2.11 的别名 `ubs-virt`/`vcann-rt`)和 `NodeCapabilities{HamiCore, HamiCoreKnown, ENPU}`;
  - 新增读取节点注解 `hami.io/enpu`,`ResolveNodeCapabilities` 以节点注解优先,注解缺失时回落到 device-config 默认模式;
  - hami-core 与 ENPU 同时开启时 `SplitMode()` 返回空(视为不确定);
  - `hamiCorePercentBudget`:申报值 ≤100 时按 100% 归一,>100 时保留,作为超卖预算。

  这与 2026-12-08 期 HAMi 把 `deviceSplitCount` 扩展到 ENPU 是对应的:控制台补上了对这一模式的解读。
  <details><summary>代码依据 server/internal/provider/ascend/allocation.go(补拉)</summary>

  ```diff
  +	NodeENPUAnnotation     = "hami.io/enpu"
  +func IsENPUMode(mode string) bool {
  +	switch strings.ToLower(strings.TrimSpace(mode)) {
  +	case VNPUModeENPU, "ubs-virt", "vcann-rt":
  ...
  +func (c NodeCapabilities) SplitMode() string {
  +	switch {
  +	case c.HamiCore && c.ENPU:
  +		return ""
  +	case c.ENPU:
  +		return VNPUModeENPU
  ```
  </details>
- **捆绑 dcgm-exporter 默认关闭(#435)**,Pod 数据源故障时改为直接报错(fail closed,#439):
  - `dcgm-exporter.enabled: true→false`。注释说明这样做是为了避免和 GPU Operator 自带的 exporter 冲突;MIG 父卡温度和功耗要求另外部署 dcgm-exporter 4.10.0+。从 1.x 升级、且原来依赖捆绑子 chart 的环境,默认升级会删掉原 DaemonSet;
  - `data/pod.go` 新增 `beginPodRead`/`confirmPodRead`:Pod informer 的 list/watch 出错,或者重新 list 之后本地 Indexer 的 UID/RV 集合还没追平时,返回 `503 POD_SOURCE_UNAVAILABLE`,不再用过期缓存出数。
  <details><summary>代码依据 charts/hami-webui/values.yaml / server/internal/data/pod.go(补拉)</summary>

  ```diff
  +# Disabled by default so clusters that already run an NVIDIA GPU Operator
  +# dcgm-exporter, non-NVIDIA clusters, and raw-scrape deployments do not get a
  +# conflicting DaemonSet or ServiceMonitor.
   dcgm-exporter:
  -  enabled: true
  +  enabled: false
  ...
  +func unavailablePodSource(reason string) error {
  +	return kratoserrors.ServiceUnavailable("POD_SOURCE_UNAVAILABLE", "Pod informer source unavailable")
  +	if !s.ready || len(s.objects) != len(pods) {
  +		return unavailablePodSource("consumer_pending")
  ```
  </details>
- 其他(已看文件清单,未逐 hunk 展开):
  - #422/#424:按卡核对预留量与 MIG 切片精确预留,新增 `nvidia/mig_slices.go`;
  - #428:趋势分母对齐;
  - #431:删除未使用的 `data/cluster_capture.go`(-190);
  - #434/#440/#444/#446:chart 安全默认值、发版流水线闸门、v2.0.0 镜像 digest 固定;
  - #442:新增 provider 支持矩阵文档,proposal 补"实现说明"。

### 后续发展方向 [AI]
- **WebUI 定位从"单集群看板"走向"可接入企业共享监控的只读观测面"**:外部标签作用域加租户 header(#421)、去掉任意 PromQL 透传(#421)、数据源故障直接报 503(#439)、默认不捆绑 dcgm-exporter(#435),方向都是让它挂到企业已有的 Prometheus/Thanos/Mimir 上,而不是自带监控栈。证据只覆盖 chart 和 server,未看前端。
- **算力指标在拆分"软切分配额视角"和"硬件切分视角"**:HAMi-core 软切分(NVIDIA)报"活跃度/配额",可以超过 100%,用来暴露借用和超卖;MIG 硬切分走 DCGM profiling 实例级活跃度,且 `containerCoreMetrics` 对 MIG 直接不出数。两条路径口径不同,下游告警阈值需要分开设。这里只是 WebUI 观测侧,不涉及 DRA 原生路径。
- **多厂商纳管的重心从"分配可见"推进到"遥测可见"**:MLU 首次有物理遥测,MetaX 补上原生资源池遥测,Ascend 支持 ENPU 模式识别。证据只覆盖 registry 和 dialect 层,没有核实各 exporter 的实际指标名是否与上游一致。

## 本期无实质改动(折叠)
- Project-HAMi/volcano-vgpu-device-plugin:329d42cf 无新提交(Release volcano-vgpu-device-plugin-1.13.0 未变)
- Project-HAMi/ascend-device-plugin:11b04448 无新提交(Release ascend-device-plugin-0.2.2 未变)

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=60ccf068bb98c7a3d731fba69171886c941051b5 branch=master release=v2.11.1 scanned=2026-12-15 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f698bbeedb0687d02e14e7363f4d97c5741fc1b4 branch=main release=— scanned=2026-12-15 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=329d42cfa8b118f5a0560a0e56152ef1a423fc19 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-15 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-15 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=2758050b0b43a14adf79822ca2bd4c5847feb555 branch=main release=v2.0.0 scanned=2026-12-15 -->
