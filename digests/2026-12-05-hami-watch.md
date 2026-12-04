# HAMi diff 雷达 2026-12-05

## 摘要

- **HAMi-core 的 Vulkan layer 开始拦截 `vkAllocateMemory`,超限会被拒绝(#466/#469/#472)**。昨天的版本只把显存属性压到限额;今天新增的 `hooks_alloc.c` 改为分配前先按 Pod 限额记账,超限直接返回 `VK_ERROR_OUT_OF_DEVICE_MEMORY`。Vulkan 和 CUDA 共用 `reserve_device_memory` 这一条加锁的检查加记账路径,所以同一个 Pod 里的图形和计算负载共享一份显存额度。导出的 OPAQUE_FD/DMA_BUF 用 epoll 注册来跟踪持有者,最后一个 fd 关闭后才退还额度。另外 CUDA array(`cuArrayCreate_v2`/`cuArray3DCreate_v2`/`cuMipmappedArrayCreate`)以前不计账,现在改为分配前预占(#373)。
- **HAMi 调度器补上 extender 缺失的 Unreserve(#3523)**。当 kube-scheduler 在 Pod 上写入新的 `PodScheduled=False`(例如 gang 在 Permit 阶段超时)时,HAMi 会释放 Filter 阶段预占的设备和 quota,并由 leader 用带 `test` 前置条件的 JSON Patch 清掉 Pod 上的分配注解。新增注解 `hami.io/vgpu-allocation-id`(每次 Filter 生成一个 UUID)。修复的问题是两个 gang 分占同一节点时会互相死锁(#3484)。
- **HAMi 其余是行为修复**:Enflame GCU、MetaX GPU/sGPU 的 `CheckHealth` 改按 Allocatable 判断健康(#3586/#3561);RemoteGPU 在 Bind 重试时保留预约(#3610);链式 spread 节点策略的污点惩罚方向翻转(#3619);v2.9.0 之前写入的分配注解补齐 init 容器槽位(#3607)。master 的 libvgpu 已推进到 `82c7d44`(含 Vulkan layer 首批代码),但 HAMi 镜像仍只拷 `libvgpu.so`。volcano-vgpu、ascend-device-plugin、WebUI 无新提交。

## 当日重要改变

- Project-HAMi/HAMi-core [新能力] Vulkan layer 新增 hook:`vkAllocateMemory`、`vkFreeMemory`、`vkGetMemoryFdKHR`,新文件 `src/vulkan/hooks_alloc.c`(+705)和 `src/vulkan/reclaim.c`。`libvgpu.so` 新导出 6 个 `hami_core_*` 符号(reserve/release/get_memory_usage/set_reclaim_hook/memory_op_enter/leave)。另有 CUDA array 三个创建 API 从透传改为预占记账。证据:`src/vulkan/hooks_alloc.c`、`src/include/hami_core_export.h`、`src/cuda/memory.c` — https://github.com/Project-HAMi/HAMi-core/compare/82c7d44aaf4bc7a0eee08167c77796fcbf227c6c...f0288c05339a5bbd568e534141688978a2b45c4f

其余信号表未命中:5 个仓的 API/CRD 探测均为 0 命中;没有 proposal/design;实质提交标题里没有 deprecate/remove/drop;Release 与上期相同(HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0),没有跨档。HAMi #3523 新增的 Pod 注解 `hami.io/vgpu-allocation-id` 不在 CRD 路径下,但属于对外可见的注解契约变化(非严格信号),见下文。

## Project-HAMi/HAMi: a2f0bd3e -> 274d7801

- 比较: https://github.com/Project-HAMi/HAMi/compare/a2f0bd3e8300ccfa799561a8100aacaa7dffe0c8...274d780145507473005dea9c12fc9cb89e75d9f4 | ahead=12 | files=29 | Release: v2.11.1(未变)
- 涉及 PR:#3523 https://github.com/Project-HAMi/HAMi/pull/3523 、#3610 https://github.com/Project-HAMi/HAMi/pull/3610 、#3619 https://github.com/Project-HAMi/HAMi/pull/3619 、#3607 https://github.com/Project-HAMi/HAMi/pull/3607 、#3586 https://github.com/Project-HAMi/HAMi/pull/3586 、#3561 https://github.com/Project-HAMi/HAMi/pull/3561 ;helper 过滤掉的 `build(deps): bump libvgpu from 3909484 to 82c7d44`(#3622)https://github.com/Project-HAMi/HAMi/commit/7f20e51c088309f78baaa5e96bd0d6a1f905b29f
- 注:`reservation_release.go`、`scheduler.go` 在 helper 节选里被 80 行截断,后半部分 hunk 从 compare API 补拉。

### AI 总结重点(源码 diff 为据)

- **gang 失败时释放 Filter 预占(#3523)**。以前 extender API 没有 Unreserve,Filter 预占的 GPU 要等 Pod 下次被 Filter 或被删除才归还。现在 `onUpdatePod` 在拿到 `allocLock` 后先调用 `releaseOnSchedulingFailureLocked`,判定条件如下:
  - Pod 未绑定,且出现了新的或有变化的 `PodScheduled=False`。resync 不算,`bind-phase=allocating` 的 Pod 不处理。
  - 本副本较新的 Filter 写入如果还没出现在 Pod 上,这次失败视为旧周期的,忽略。

  满足条件后:`TakeAndDeletePod`,扣回 `quotaManager` 里的用量,写一个内存标记 `releasedReservations[uid]={node,time,id}`,防止 informer 事件把这份分配加回去。之后由 **leader** 在后台用 JSON Patch 删除 `vgpu-node`/`vgpu-time`/`allocation-id` 以及各设备注解。Patch 先 `test` resourceVersion、node、time、id,任何一项对不上就不删,因此不会误删后续 Filter 写入的新分配。失败时按 1s 起步、上限 1min 指数退避重试,每次重试前重新确认自己仍是 leader 且分配仍处于已释放状态。
  <details><summary>代码依据 pkg/scheduler/reservation_release.go、pkg/scheduler/scheduler.go、pkg/util/types.go</summary>

  ```diff
  +func (s *Scheduler) releaseOnSchedulingFailureLocked(oldPod, newPod *corev1.Pod) bool {
  +	if !schedulingFailureReported(oldPod, newPod) ||
  +		newPod.Annotations[util.DeviceBindPhase] == util.DeviceBindAllocating {
  +		return false
  +	}
  +	if write, pending := s.filterWrites[newPod.UID]; pending && !write.shownBy(newPod) {
  +		return false
  +	}
  +	if pi, ok := s.podManager.TakeAndDeletePod(newPod); ok {
  +		s.quotaManager.RmUsage(newPod, pi.Devices)
  ...
  +	s.markReservationReleased(newPod.UID, reservationKey(newPod))
  +	s.clearReleasedAllocation(newPod)
  +	return true
  +}
  ...
  +	ops := []operation{
  +		{Op: "test", Path: "/metadata/resourceVersion", Value: pod.ResourceVersion},
  +		{Op: "test", Path: annotation(util.AssignedNodeAnnotations), Value: node},
  +		{Op: "test", Path: annotation(util.AssignedTimeAnnotations), Value: at},
  +	}
  ```
  ```diff
  +	if s.releaseOnSchedulingFailureLocked(oldPod, newPod) {
  +		return
  +	}
  ...
   	annotations[util.AssignedTimeAnnotations] = strconv.FormatInt(time.Now().Unix(), 10)
  +	annotations[util.AllocationIDAnnotation] = uuid.NewString()
  ```
  ```diff
  +	AllocationIDAnnotation = "hami.io/vgpu-allocation-id"
  ```
  </details>

- **RemoteGPU 预约的释放时机后移(#3610)**。`RemoteGPUDevices.ReleaseNodeLock` 原来会顺带 `pool.release` 预约;Bind 过程中每次释放节点锁后重试时,预约就已经丢了。现在 `ReleaseNodeLock` 改为空操作,新增 `ReleaseReservation`,只在 Bind 最终失败(`fail` 闭包)和 Filter patch 注解失败这两处调用。
  <details><summary>代码依据 pkg/device/remotegpu/device.go、pkg/scheduler/scheduler.go</summary>

  ```diff
  -func (dev *RemoteGPUDevices) ReleaseNodeLock(_ *corev1.Node, pod *corev1.Pod) error {
  -	dev.pool.release(podUID(pod))
  +func (dev *RemoteGPUDevices) ReleaseNodeLock(_ *corev1.Node, _ *corev1.Pod) error {
   	return nil
   }
  +func (dev *RemoteGPUDevices) ReleaseReservation(pod *corev1.Pod) {
  +	dev.pool.release(podUID(pod))
  +}
  ```
  ```diff
   		s.releaseAllDevices(node, current)
  +		if remote, ok := device.GetDevices()[remotegpu.RemoteGPUCommonWord].(*remotegpu.RemoteGPUDevices); ok {
  +			remote.ReleaseReservation(current)
  +		}
  ...
  -				_ = rgpu.ReleaseNodeLock(nil, pod)
  +				rgpu.ReleaseReservation(pod)
  ```
  </details>

- **国产卡健康判定从 Capacity 改为 Allocatable(#3586/#3561)**。原来的判定是:Enflame GCU 和 MetaX GPU 看 `Capacity > 0`,MetaX sGPU 只看节点注解是否存在。device plugin 停掉后这几项都不会变,所以节点一直被当作健康,Pod 继续往上调度。现在三者都改为调用 `device.AllocatableHealth`,传入 Allocatable 数量;MetaX sGPU 在注解为空时把 count 置 0。GCU 的 `GetNodeDevices` 也改读 Allocatable,kubelet 已经剔除的坏卡不再算可分配。
  <details><summary>代码依据 pkg/device/enflame/gcu.go、pkg/device/metax/sdevice.go、pkg/device/metax/device.go</summary>

  ```diff
  -	count, _ := n.Status.Capacity.Name(corev1.ResourceName(EnflameResourceNameGCU), resource.DecimalSI).AsInt64()
  -	return count > 0, true
  +	allocatableQty := n.Status.Allocatable[corev1.ResourceName(EnflameResourceNameGCU)]
  +	count := allocatableQty.Value()
  +	return device.AllocatableHealth(devType, n.Name, count, count, fmt.Sprintf("%d", capacityQty.Value()))
  ```
  ```diff
   	devices, _ := sdev.getMetaxSDevices(*n)
  -	return len(devices) > 0, true
  +	countQty := n.Status.Allocatable[corev1.ResourceName(MetaxResourceNameVCount)]
  +	count := countQty.Value()
  +	if len(devices) == 0 {
  +		count = 0
  +	}
  +	return device.AllocatableHealth(devType, n.Name, count, int64(len(devices)), n.Annotations[MetaxSDeviceAnno])
  ```
  </details>

- **链式 spread 策略下,污点惩罚的方向被修正(#3619)**。`AddTaintTolerationScore` 原来用 `policy == "spread"` 做精确比较。遇到 `spread,superpod` 这类链式值时,惩罚会按 binpack 的方向扣分,而 spread 选分最低的节点,结果带不可容忍 PreferNoSchedule 污点的节点反而被优先选中。现在改为 `NodePolicyUsesSpread(policy)`,和 #3410 在排序、亲和打分处用的口径一致。
  <details><summary>代码依据 pkg/scheduler/policy/node_policy.go</summary>

  ```diff
  -	if policy == util.NodeSchedulerPolicySpread.String() {
  +	if NodePolicyUsesSpread(policy) {
   		penalty = -penalty
  ```
  </details>

- **升级兼容:v2.9.0 之前写入的分配注解补齐 init 容器槽位(#3607)**。旧注解只有 app 容器的槽位。新函数 `AlignLegacyInitSlots` 在判定槽位数等于 `len(Containers)+1` 时,在前面补 `len(InitContainers)` 个空槽。`onAddPodLocked`、`syncAllocationLocked`、`releaseCompletedInitContainersLocked`、`RefitNumaAllocation` 在解码后都会先对齐。NUMA refit 改用对齐后的 `alignedIndex` 做记账,但写回 patch 时仍用原始下标。修复前,旧 Pod 的 init 容器结束后,其 app 容器的分配会被错误地收缩掉。
  <details><summary>代码依据 pkg/device/initContainer.go、pkg/scheduler/numa_refit_handler.go</summary>

  ```diff
  +func AlignLegacyInitSlots(pod *corev1.Pod, pd PodDevices) {
  +	numInit := len(pod.Spec.InitContainers)
  ...
  +		if len(single) != len(pod.Spec.Containers)+1 {
  +			continue
  +		}
  +		aligned := make(PodSingleDevice, 0, numInit+len(single))
  ```
  ```diff
  +	aligned := allocated.DeepCopy()
  +	device.AlignLegacyInitSlots(pod, aligned)
  +	alignedIndex := req.ContainerIndex + len(aligned[req.DeviceType]) - len(allocatedSingle)
  ```
  </details>

- **libvgpu 子模块从 `3909484` 推到 `82c7d44`(#3622)**,即昨天 HAMi-core 报的 Vulkan 属性压限这一批(#463/#464/#465),不含今天的 #466 分配拦截。HAMi `docker/Dockerfile` 在 HEAD 上只有 `COPY --from=nvbuild /libvgpu/build/libvgpu.so`,没有拷 `libvgpu_vk.so` 和 implicit layer manifest,因此 **HAMi 镜像目前不会启用 Vulkan layer**。这一条只核对了 Dockerfile 里 libvgpu 相关的行。
  <details><summary>代码依据 libvgpu</summary>

  ```diff
  -Subproject commit 39094848e371a0e4bae7a75a43e3597be918f871
  +Subproject commit 82c7d44aaf4bc7a0eee08167c77796fcbf227c6c
  ```
  </details>

### 后续发展方向 [AI]

- **调度器要补齐 scheduler framework 的预约语义,但没有改用 framework 插件**。extender 拿不到 Unreserve,HAMi 选择监听 `PodScheduled` condition,并配合注解上的 allocation-id 和带 `test` 的 Patch 来近似实现,目的是让 HAMi 能和 Coscheduling、Volcano、Kueue 这类 gang 调度共存。这与上游 DRA 由 kube-scheduler 原生管理 ResourceClaim 预留是两条路径。证据只覆盖 #3523 的 diff,没有看到迁往 scheduler plugin 的迹象。
- **多厂商后端的健康判定在统一收口到 `device.AllocatableHealth`**:PR 描述说 #3255 已覆盖其他后端,本期补齐 Enflame 和 MetaX。下一步可能检查剩余后端是否还有读 Capacity 的,但证据只覆盖这三个文件。

## Project-HAMi/HAMi-core: 82c7d44a -> f0288c05

- 比较: https://github.com/Project-HAMi/HAMi-core/compare/82c7d44aaf4bc7a0eee08167c77796fcbf227c6c...f0288c05339a5bbd568e534141688978a2b45c4f | ahead=13 | files=26 | Release: —(仓库无 Release)
- 涉及 PR:#466 https://github.com/Project-HAMi/HAMi-core/pull/466 、#469 https://github.com/Project-HAMi/HAMi-core/pull/469 、#472 https://github.com/Project-HAMi/HAMi-core/pull/472 、#373 https://github.com/Project-HAMi/HAMi-core/pull/373
- 注:`hooks_alloc.c`(+705)和 `memory.c`(+513)在节选里被 80 行截断,这里引用的函数体是按符号从 compare API 补拉的。`hooks_alloc.c` 中 epoll/kcmp 判定 fd 身份的细节(`read_registrations`、`is_registered_file`)只看了注释,没有逐行审读(hunk 截断,未覆盖全部)。

### AI 总结重点(源码 diff 为据)

- **Vulkan 从"显示限额"升级为"强制限额"(#466)**。新增 `hami_vkAllocateMemory`,流程如下:
  1. 用 `vram_type_mask` 判断是否为 device-local 显存类型(该掩码在 `vkCreateDevice` 时由 memory properties 算出)。主机内存类型、host-pointer 导入、Win32/AHB 导入都不计账。
  2. 需要计账时,对 device group 的**每个成员 GPU** 都调用 `hami_budget_reserve` 预占,任何一个失败就全部回滚并返回 `VK_ERROR_OUT_OF_DEVICE_MEMORY`。物理设备暂时映射不到 CUDA ordinal(`HAMI_VK_TRANSIENT`)时也直接拒绝,避免出现漏账的分配。
  3. 驱动分配失败时退还额度。

  整个过程包在 `hami_budget_op_enter/leave` 之间,与 cuMemAlloc 共用同一个 memory-op 闸门。
  <details><summary>代码依据 src/vulkan/hooks_alloc.c</summary>

  ```diff
  +    uint32_t type = pInfo->memoryTypeIndex;
  +    int vram = type >= 32 || ((d->vram_type_mask >> type) & 1u);
  +    int charge = !shared && vram && kind != ALLOC_IMPORT_OTHER;
  +    uint32_t mask = charge ? allocation_mask(d) : 0;
  ...
  +        if (idx == HAMI_VK_TRANSIENT) {
  +            warn_unresolved_once();
  +            fail = 1;
  +        } else if (idx >= 0 && !hami_budget_reserve(idx, pInfo->allocationSize)) {
  +            fail = 1;
  ...
  +        if (fail) {
  +            release_charges(fresh);
  +            hami_budget_op_leave();
  ...
  +            return VK_ERROR_OUT_OF_DEVICE_MEMORY;
  ```
  </details>

- **Vulkan 和 CUDA 共用一份额度和同一条记账路径**。`hami_budget_reserve` 原来是 layer 内部的概念,现在直接调用新导出的 `hami_core_reserve_memory`,后者走的是 `reserve_device_memory`,即 cuMemAlloc 使用的那次加锁检查加记账。`libvgpu.so` 的导出契约从 3 个符号扩展到 9 个。
  <details><summary>代码依据 src/vulkan/budget.c、src/hami_core_export.c、src/include/hami_core_export.h</summary>

  ```diff
  +int hami_budget_reserve(int dev, size_t size) {
  +    /* One locked check-and-add, the same path cuMemAlloc takes, so two
  +     * concurrent allocations cannot both pass the limit. ... */
  +    int rc = hami_core_reserve_memory(dev, size);
  ```
  ```diff
  +HAMI_EXPORT int hami_core_reserve_memory(int dev, size_t size) {
  +    hami_core_init();
  +    return reserve_device_memory((CUdevice)dev, size);
  +}
  ```
  ```diff
  +int hami_core_reserve_memory(int dev, size_t size);
  +void hami_core_release_memory(int dev, size_t size);
  +void hami_core_get_memory_usage(int dev, uint64_t *pod_total, uint64_t *self_total);
  +void hami_core_set_reclaim_hook(void (*hook)(void));
  +void hami_core_memory_op_enter(void);
  +void hami_core_memory_op_leave(void);
  ```
  </details>

- **跨 API 的显存共享按持有者计数,并新增 reclaim 回调(#469)**:
  - `payload_t` 记录一块物理分配的 `holders`。持有者包括创建它的 allocation、本进程内的 OPAQUE_FD 导入,以及应用手里仍未关闭的导出 fd。导出 fd 登记在 layer 私有的 epoll 实例里,内核在最后一个引用关闭时会摘掉这条注册,layer 据此判断 fd 已关闭。
  - 新增 `allocator_set_reclaim_hook`:`reserve_device_memory` 第一次检查失败时,先调用该 hook 回收"已无人持有"的导出,再重试一次。CUDA 的分配也会触发这次回收。
  - `reclaim.c` 用 `dlopen(RTLD_NODELETE)` 把 layer 库常驻在内存里,防止 instance 销毁后 HAMi-core 调到一个已卸载库里的函数指针。
  <details><summary>代码依据 src/allocator/allocator.c、src/vulkan/reclaim.c、src/vulkan/hooks_alloc.c</summary>

  ```diff
   int reserve_device_memory(CUdevice dev, size_t size) {
       graph_reclaim(0);
       int ret = reserve_device_memory_impl(dev, size);
  +    void (*hook)(void) = __atomic_load_n(&g_reclaim_hook, __ATOMIC_ACQUIRE);
  +    if (ret != CUDA_SUCCESS && hook) {
  +        hook();
  +        ret = reserve_device_memory_impl(dev, size);
  +    }
  ```
  ```diff
  +            !dlopen(info.dli_fname, RTLD_NOW | RTLD_NOLOAD | RTLD_NODELETE)) {
  ...
  +            return -1;
  +        }
  +    }
  +    hami_budget_set_reclaim_hook(hook);
  ```
  ```diff
  +typedef struct payload {
  +    size_t size;
  +    uint32_t ndev;
  +    int dev_idx[HAMI_VK_MAX_GROUP];  /* CUDA ordinals charged */
  +    int holders;
  +} payload_t;
  ```
  </details>

- **`heapBudget` 改为报告 Pod 剩余额度,不再报告整块限额**。`clamp_budget_pnext` 原来只保证 heapBudget 不超过 heap size;现在对 device-local heap 取 `limit - 同 Pod 其他进程用量` 和 ICD 自报预算中的较小值。剩余为 0 时报 1MiB 下限(规范要求 heapBudget 非零),真正的拒绝由分配路径负责。"其他进程用量"来自新增的 `get_current_device_memory_usage_with_self`,它在持有 `lock_shrreg` 的同时一次遍历拿到 Pod 总量和本进程用量,避免两次读取之间的不一致。
  <details><summary>代码依据 src/vulkan/hooks_memory.c、src/multiprocess/multiprocess_memory_limit.c</summary>

  ```diff
  +    if (limit > 0) {
  +        uint64_t others = hami_budget_used_by_others(dev);
  +        pod_budget = others < limit ? (VkDeviceSize)(limit - others) : 0;
  +    }
  ...
  +        if (b == 0) b = heaps[i].size < (1ull << 20) ? heaps[i].size : (1ull << 20);
  ```
  ```diff
  +        lock_shrreg();
  +        result = sum_gpu_memory_usage(dev, 1, &exited_seen, self_usage);
  +        unlock_shrreg();
  ```
  </details>

- **`vkCreateInstance` 失败策略改为 fail-closed(#472)**。Vulkan 1.0 instance 需要 layer 补启用扩展;原来扩展列表 `malloc` 失败时会静默跳过,instance 照常创建但无法压限。现在直接返回 `VK_ERROR_OUT_OF_HOST_MEMORY`。另外新增 `ext_available`,只启用下层实际提供的扩展,补启用的扩展也从一个变为 `n_extra` 个。
  <details><summary>代码依据 src/vulkan/layer.c</summary>

  ```diff
  -        exts = malloc((n + 1) * sizeof(*exts));
  -        if (exts) {
  +        exts = malloc((n + n_extra) * sizeof(*exts));
  +        if (!exts) {
  +            /* Without these extensions the heap cannot be clamped to the pod
  +             * limit, so fail rather than create the instance without them. */
  +            return VK_ERROR_OUT_OF_HOST_MEMORY;
           }
  ```
  </details>

- **CUDA array 堵上记账旁路(#373)**。`cuArrayCreate_v2` 和 `cuArray3DCreate_v2` 原来直接透传,完全不计账。`cuMipmappedArrayCreate` 原来是先分配后用 `check_oom()` 补查,代码里留着 `// TODO: compute bytesize`。现在由 `array_alloc_bytes` 按格式、通道和宽高深计算字节数,算不出来的(平面/打包视频格式)退回旧行为。能算出时先在闸门内 `reserve_device_memory`,驱动成功后挂到 `array_allocations` 链表,失败则退还;Destroy 时扣回。上下文销毁、primary ctx release/reset 也接上了 `array_*` 回收钩子;fork 后子进程丢弃继承的链表。`oom_check_impl` 顺带修了 `_usage + addon` 的溢出绕过。
  <details><summary>代码依据 src/cuda/memory.c、src/cuda/context.c、src/allocator/allocator.c</summary>

  ```diff
  -    return CUDA_OVERRIDE_CALL(cuda_library_entry, cuArrayCreate_v2, arr, desc);
  +    res = compute_array_alloc_bytes_checked(desc, &bytes);
  ...
  +    res = begin_array_allocation(bytes, &allocation);
  +    if (res != CUDA_SUCCESS) {
  +        return res;
  +    }
  +    res = CUDA_OVERRIDE_CALL(cuda_library_entry, cuArrayCreate_v2, arr, desc);
  +    return finish_array_allocation(res, allocation, res == CUDA_SUCCESS ? *arr : NULL);
  ```
  ```diff
  +    if (reserve_device_memory(device, bytes) != 0) {
  +        free(new_allocation);
  +        memory_op_leave();
  +        return CUDA_ERROR_OUT_OF_MEMORY;
  +    }
  ```
  ```diff
  -    size_t new_allocated = _usage + addon;
  +    size_t new_allocated = addon > SIZE_MAX - _usage ? SIZE_MAX : _usage + addon;
  ```
  </details>

### 后续发展方向 [AI]

- **软切分的覆盖面正从 "CUDA 计算" 扩展到 "GPU 上的任意显存消费者"**。Vulkan 分配拦截、CUDA array、跨 API fd 共享这三项都在补 hook 层的记账旁路,目标是让渲染、仿真、视频这类图形负载也能在同一个 Pod 额度内被硬限制。这和 DRA 原生路径不同:DRA 不涉及进程内显存记账。证据边界:只看了显存这一维;Vulkan 侧的**算力(时分)限制**本期没有任何 hunk。
- **HAMi-core 的导出 ABI 正在变成插件接口**。9 个 `hami_core_*` 符号加上 reclaim hook 回调,已经足够让 CUDA 之外的 runtime 以独立 layer 接入同一个额度池,后续可能出现其他图形或计算 API 的 layer。目前只有 Vulkan 一个使用方。另外 HAMi 主仓镜像还没有打包 `libvgpu_vk.so`,到用户手里还差 HAMi 的 Dockerfile 和 chart 改动(只核对了 Dockerfile)。

## 本期无实质改动(折叠)

- Project-HAMi/volcano-vgpu-device-plugin `c0032095`:无新提交,Release 为 volcano-vgpu-device-plugin-1.13.0。
- Project-HAMi/ascend-device-plugin `9325759b`:无新提交,Release 为 ascend-device-plugin-0.2.2。
- Project-HAMi/HAMi-WebUI `d7bb090c`:无新提交,Release 为 v1.3.0。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=274d780145507473005dea9c12fc9cb89e75d9f4 branch=master release=v2.11.1 scanned=2026-12-05 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f0288c05339a5bbd568e534141688978a2b45c4f branch=main release=— scanned=2026-12-05 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-05 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-05 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=d7bb090cbbab7b4412145ec1ca808283096daad8 branch=main release=v1.3.0 scanned=2026-12-05 -->
