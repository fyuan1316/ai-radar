# HAMi diff 雷达 2026-12-01

## 摘要

- **HAMi-core 第一次把"CUDA 模块加载占的显存"纳入 vGPU 配额(PR #426,9 个实质提交)**:`cuModuleLoad/LoadData/LoadDataEx/LoadFatBinary` 四个 hook 从纯透传改成"加载前后各采一次 NVML 已用显存与 HAMi 已记账量之差 → 差值计入配额 → 超额则把刚加载的 module 卸载并返回 OOM"。这是软隔离边界的一次实质扩张:此前 cubin/kernel 代码段与 context 全局量不受 `CUDA_DEVICE_MEMORY_LIMIT` 约束,现在受约束了。
- **HAMi 调度器的抢占开始尊重 PodDisruptionBudget(#3527)**:`selectVictims` 把候选受害者先按"是否打破 PDB"分成两组,受保护的先试着放回,统计打破数写进 `NumPDBViolations` 交给 kube-scheduler 排序。**硬前置**:新增 `policy/poddisruptionbudgets` 的 RBAC;informer 未同步时 `Preempt` 直接报错拒绝整个抢占请求 — 老 chart + 新二进制 = 抢占全挂。
- **HAMi-WebUI 删掉了全部 legacy `/v1/*` 接口面(#393)**:Node/Card/Monitor 三个 gRPC service、`/v1/summary`、`/v1/gpus`、`/v1/gpu-types`、`/v1/monitor/query/range-vector` 等一并移除,只留 `/api/v1/*` 的 Resources service。前端若还有旧调用会直接 404。

## 当日重要改变

- Project-HAMi/HAMi-core [新能力] 新增 module 显存记账子系统:`allocator.h` 导出 11 个新符号(`reserve_module_memory`/`release_module_memory`/`module_admit_loaded`/`module_release_unloaded`/`module_load_lock`/`module_context_destroyed`/`module_primary_context*` 以及 `memory_op_*`、`memory_sampling_*`、`module_graph_*` 四对门闸),`src/cuda/event.c` 的四个 `cuModuleLoad*` 全部重写为"采样—准入—回滚"三段式。证据:`src/allocator/allocator.h`、`src/allocator/allocator.c`、`src/cuda/event.c` — https://github.com/Project-HAMi/HAMi-core/pull/426
- Project-HAMi/HAMi-WebUI [弃用/移除] 提交标题即 `remove dead legacy /v1 proto services, summary, and range monitor`;`node.proto` 删 `service Node` 及 `GetSummaryReq`/`DeviceSummaryReply` 两个 message,`card.proto` 删 `service Card`,`monitor.proto` 删 `service Monitor` 与 `Range`/`QueryRangeRequest`/`SamplePair`/`SampleStream`/`RangeResponse`,`internal/biz/summary.go` 整文件删除。证据:`server/api/v1/node.proto`、`server/api/v1/card.proto`、`server/api/v1/monitor.proto`、`server/internal/biz/summary.go` — https://github.com/Project-HAMi/HAMi-WebUI/pull/393
- Project-HAMi/HAMi [行为变更] 抢占新增 RBAC 硬依赖。严格信号表(弃用/移除、`*_types.go`/`config/crd`/`apis/`、`docs/proposals`、版本跨档、新增顶层 package)本期**未命中**:helper 的 API/CRD 探测三仓均为 0 命中,三仓 Release 不变。此条沿用 `[行为变更]` 口径列出,理由是它改变现网抢占结果且升级顺序敏感:`charts/hami/templates/scheduler/clusterrole.yaml` 加了 `policy/poddisruptionbudgets` 的 `get/list/watch`,而 `podDisruptionBudgets()` 在缓存未同步时返回 error 让 `Preempt` 整体失败。证据:`charts/hami/templates/scheduler/clusterrole.yaml`、`pkg/scheduler/preempt.go` — https://github.com/Project-HAMi/HAMi/pull/3527

## Project-HAMi/HAMi: e7f33bcd -> 132d6d22

- 比较: https://github.com/Project-HAMi/HAMi/compare/e7f33bcd65b6f290f13f050dfa1f279590332bc3...132d6d2216f0d87effea7834b981eff576eaad42 | ahead=1 | files=7 | Release: v2.11.0(未变)
- 提交:`feat(scheduler): add PDB-aware victim selection (#3527)` https://github.com/Project-HAMi/HAMi/commit/132d6d2216f0d87effea7834b981eff576eaad42 ;PR https://github.com/Project-HAMi/HAMi/pull/3527
- 说明:helper 的节选把 `preempt.go` 截在第 80 行(该文件 +184/-11),下面引用的 `disruptionBudgets.split`、`podDisruptionBudgets`、`proposedVictims`、`indexPodByUID` 等均来自 compare API 补拉的全量 patch。

### AI 总结重点(源码 diff 为据)

- **`selectVictims` 的签名与受害者遴选顺序都变了。** 旧版对 `candidates` 单循环"逐个放回,放不回就当受害者";新版把放回逻辑抽成闭包 `spare()`,再用 `budgets.split()` 把候选切成 `protected`(驱逐会打破 PDB)和 `others` 两段,**先遍历 protected**(即优先尝试把受 PDB 保护的 Pod 放回、不杀),再遍历 others。返回值从 `([]*PodInfo, PodDevices, bool)` 变成 `([]*PodInfo, PodDevices, int64, bool)`,多出的 `int64` 是打破 PDB 的受害者条数。两段都非空时用已有的 `moreImportantPod` 对 `victims` 重排,保证返回顺序稳定。
  <details><summary>代码依据 pkg/scheduler/preempt.go</summary>

  ```diff
  -func (s *Scheduler) selectVictims(pod *corev1.Pod, resourceReqs device.PodDeviceRequests, nodeName string, nodePods []*device.PodInfo, proposed *extenderv1.MetaVictims) ([]*device.PodInfo, device.PodDevices, bool) {
  +func (s *Scheduler) selectVictims(pod *corev1.Pod, resourceReqs device.PodDeviceRequests, nodeName string, nodePods []*device.PodInfo, proposed *extenderv1.MetaVictims, budgets *disruptionBudgets) ([]*device.PodInfo, device.PodDevices, int64, bool) {
  -	for _, candidate := range candidates {
  +	spare := func(candidate *device.PodInfo) bool {
   		delete(gone, candidate.UID)
   		if devices, stillFits := s.fitsWithout(pod, resourceReqs, nodeName, nodePods, gone); stillFits {
   			planned = devices
  -			continue
  +			return true
   		}
   		gone[candidate.UID] = struct{}{}
   		victims = append(victims, candidate)
  +		return false
  +	}
  +	protected, others := budgets.split(nodePods, proposed.Pods, candidates)
  +	var violations int64
  +	for _, candidate := range protected {
  +		if !spare(candidate) {
  +			violations++
  +		}
  +	}
  +	for _, candidate := range others {
  +		spare(candidate)
  +	}
  +	if len(protected) > 0 && len(others) > 0 {
  +		sort.Slice(victims, func(i, j int) bool {
  +			return moreImportantPod(victims[i].Pod, victims[j].Pod)
  +		})
   	}
  +	return victims, planned, violations, true
  ```
  </details>

- **`NumPDBViolations` 被累加回 extender 返回值,从而影响 kube-scheduler 的节点排序。** `Preempt` 在每个候选节点上把 `violations` 加到 `proposed.NumPDBViolations`,并在 V(4) 日志里新增 `pdbViolationsAdded` 键。注释直接写明动机:kube-scheduler 以该计数作为候选节点的首要排序键。
  <details><summary>代码依据 pkg/scheduler/preempt.go</summary>

  ```diff
  +		// kube-scheduler ranks the candidate nodes by this count first.
  +		proposed.NumPDBViolations += violations
   		// kube-scheduler drops a node without victims, so it needs no plan.
   		if len(proposed.Pods) > 0 {
  -			"pod", klog.KObj(pod), "node", nodeName, "added", len(victims), "victims", len(proposed.Pods))
  +			"pod", klog.KObj(pod), "node", nodeName, "added", len(victims), "victims", len(proposed.Pods), "pdbViolationsAdded", violations)
  ```
  </details>

- **PDB 计数逻辑按 kube-scheduler 1.38 的语义实现,且把 kube-scheduler 自己提议的受害者先扣掉额度。** `disruptionBudgets.split` 把每个 PDB 的 `Status.DisruptionsAllowed` 拷进 `allowed[]`;`breaksBudget()` 对覆盖该 Pod 的**每一个** PDB 都递减额度(注释说明这样结果与 PDB 遍历顺序无关),已在 `Status.DisruptedPods` 里的 Pod 跳过不扣,额度降到负数才算"打破"。关键顺序:先遍历 `proposed`(kube-scheduler 已决定要杀的 Pod)扣额度,再判断 HAMi 自己追加的候选 —— 因为前者"反正要走"。selector 语义也对齐 policy/v1:nil selector 不匹配任何 Pod、空 selector 匹配该命名空间全部 Pod、非法 selector 退化为 `labels.Nothing()`。
  <details><summary>代码依据 pkg/scheduler/preempt.go</summary>

  ```diff
  +	breaksBudget := func(pod *corev1.Pod) bool {
  +		broken := false
  +		for i, pdb := range b.pdbs {
  +			if pdb.Namespace != pod.Namespace || !b.selectors[i].Matches(labels.Set(pod.Labels)) {
  +				continue
  +			}
  +			// The API server has counted a pod in DisruptedPods already.
  +			if _, disrupted := pdb.Status.DisruptedPods[pod.Name]; disrupted {
  +				continue
  +			}
  +			allowed[i]--
  +			if allowed[i] < 0 {
  +				broken = true
  +			}
  +		}
  +		return broken
  +	}
  +	for _, victim := range proposed {
  +		uid := k8stypes.UID(victim.UID)
  +		pod, ok := b.proposed[uid]
  +		if !ok {
  +			// The lister can have dropped a pod the pod cache still has.
  +			pod = podWithUID(nodePods, uid)
  +		}
  +		if pod != nil {
  +			breaksBudget(pod)
  +		}
  +	}
  ```
  </details>

- **为了拿到"没有 HAMi 设备的受害者"的 label,给 Pod informer 加了一个按 UID 的新索引。** extender 的抢占请求里受害者只有 UID,而 HAMi 自己的 Pod 缓存只收录持有 HAMi 设备的 Pod,所以新增常量 `podUIDIndex = "uid"` 和索引函数 `indexPodByUID`,在 `Start()` 里 `podInformer.AddIndexers` 注册,索引器存进新字段 `s.podIndexer`。`Scheduler` 结构体同时新增 `pdbLister`/`pdbSynced` 两个字段。
  <details><summary>代码依据 pkg/scheduler/scheduler.go</summary>

  ```diff
  +	// Preempt reads PodDisruptionBudgets, and looks up pods by UID.
  +	pdbLister  policylisters.PodDisruptionBudgetLister
  +	pdbSynced  cache.InformerSynced
  +	podIndexer cache.Indexer
  ...
  +	// Preempt looks up the victims of a request by UID.
  +	podInformer := informerFactory.Core().V1().Pods().Informer()
  +	if err := podInformer.AddIndexers(cache.Indexers{podUIDIndex: indexPodByUID}); err != nil {
  +		return fmt.Errorf("failed to index pods by UID: %w", err)
  +	}
  +	s.podIndexer = podInformer.GetIndexer()
  ```
  </details>

- **PDB informer 刻意"不等同步"启动,把失败面收窄到只影响抢占。** `Start()` 里 PDB informer 在主 `WaitForCacheSync` **之后**才建立并 `informerFactory.Start`,注释写明:缺 RBAC 时它永远同步不上,但那样只有抢占失败、调度器照常启动。代价是 `Preempt` 里一旦 `!s.pdbSynced()` 就返回 error、拒绝整个抢占请求(错误文案直接提示去查 `poddisruptionbudgets` 的 RBAC)—— 即"宁可不抢占,也不在没有 PDB 视图的情况下杀 Pod"。
  <details><summary>代码依据 pkg/scheduler/scheduler.go / pkg/scheduler/preempt.go / charts/hami/templates/scheduler/clusterrole.yaml</summary>

  ```diff
  +	// Only Preempt reads PodDisruptionBudgets. Their informer starts here and
  +	// is not waited for: without the RBAC rule it never syncs, and then only
  +	// preemption fails, not the start of the scheduler.
  +	pdbInformer := informerFactory.Policy().V1().PodDisruptionBudgets()
  +	s.pdbLister = pdbInformer.Lister()
  +	s.pdbSynced = pdbInformer.Informer().HasSynced
  +	informerFactory.Start(s.stopCh)
  ...
  +	if s.pdbLister == nil || s.pdbSynced == nil || !s.pdbSynced() {
  +		return nil, errors.New("the PodDisruptionBudget cache is not synced, check the RBAC of the scheduler for poddisruptionbudgets")
  +	}
  ...
  +  - apiGroups: ["policy"]
  +    resources: ["poddisruptionbudgets"]
  +    verbs: ["get", "list", "watch"]
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi 的 extender 抢占正在逐项补齐 kube-scheduler 原生抢占的语义面。** 本期补的是 PDB 这一项,且补法是"算出 `NumPDBViolations` 交回给 kube-scheduler 排序"而非自己决策排序 —— 说明方向是做 kube-scheduler 的忠实延伸,而不是另造一套抢占策略。依据:`proposed.NumPDBViolations += violations` 一行的注释、`newDisruptionBudgets` 里"As in policy/v1 and kube-scheduler 1.38"的对齐注释。**证据只覆盖 PDB 一项**:本期 diff 里没有出现原生抢占的其他要素(preemption policy `Never`、`PreemptionPolicy` 字段、受害者优雅终止宽限期、nominated node 的抢占重试退避),也看不出下一项补什么。
- **PDB 视图缺失走的是 fail-closed,这条取舍会外溢到升级流程。** `podDisruptionBudgets()` 的 error 会让整个 `Preempt` 返回失败,而 PDB informer 不进 `WaitForCacheSync`,等于把"RBAC 没给"从启动期错误挪成了运行期抢占失败。**证据只覆盖代码路径**:本期 diff 里没有任何 metrics、Event 或启动期告警去暴露"PDB 缓存未同步"这个状态,也没有 chart 的 upgrade hook / 版本门槛;运维上要怎么发现这个失败,diff 里看不到答案。

## Project-HAMi/HAMi-core: 5c844a31 -> 8dfdc4a8

- 比较: https://github.com/Project-HAMi/HAMi-core/compare/5c844a3165d450654ec423bd43d1fd05a24385f8...8dfdc4a8d968d1b08ade062e8b836b8f2138b3df | ahead=14 | files=19 | Release: —(该仓无 Release)
- 提交:9 个实质提交全部来自 PR #426 https://github.com/Project-HAMi/HAMi-core/pull/426 ,合并点 https://github.com/Project-HAMi/HAMi-core/commit/8dfdc4a8d968d1b08ade062e8b836b8f2138b3df 。关键几笔:`fix(allocator): add module memory quota and snapshot helpers` https://github.com/Project-HAMi/HAMi-core/commit/ce7b4a0bf903 ;`fix(cuda): account module loads, unloads, and context teardown` https://github.com/Project-HAMi/HAMi-core/commit/332f7ad824fd ;`fix(cuda): handle post-load cancel, nested gates, and graph sampling gaps` https://github.com/Project-HAMi/HAMi-core/commit/9a505d3197cf 。另 2 笔 dependabot(codeql-action 4.39.3→4.39.5)+ 3 笔 merge 为噪声。
- 说明:helper 节选把 `allocator.c`(+498/-73)截在第 80 行、`event.c`(+170/-13)截在第 80 行、`memory.c` 只露出 1 行。下面全部结论基于 compare API 补拉的全量 patch。

### AI 总结重点(源码 diff 为据)

- **`cuModuleLoad` 系列四个 hook 从一行透传改成"采样—准入—回滚"。** 改前 `cuModuleLoad` 就是 `return CUDA_OVERRIDE_CALL(...)`。改后每个入口都是同一骨架:`begin_module_load()` 取当前 ctx/dev 并采一次"未记账字节数"basline → 调真实驱动 → `finish_module_load()` 再采一次,差值 `after - before` 为正就当作该 module 占用的显存,送 `module_admit_loaded()` 走配额;**准入失败就调 `cuModuleUnload` 把刚加载的 module 卸掉、把 `*module` 置 NULL、返回配额错误码**。这是 HAMi-core 第一次让 `cuModuleLoad` 可能返回 OOM。
  <details><summary>代码依据 src/cuda/event.c</summary>

  ```diff
  -CUresult cuModuleLoad ( CUmodule* module, const char* fname ){
  -    LOG_DEBUG(" cuModuleLoad fname=%s",fname);
  -    return CUDA_OVERRIDE_CALL(cuda_library_entry,cuModuleLoad,module,fname);
  +CUresult cuModuleLoad(CUmodule *module, const char *fname) {
  +    module_load_scope_t scope = {0};
  +    pthread_cleanup_push(module_load_scope_cleanup, &scope);
  +    begin_module_load(&scope);
  +    res = CUDA_OVERRIDE_CALL(cuda_library_entry, cuModuleLoad, module, fname);
  +    res = finish_module_load(&scope, module, res);
  +    pthread_cleanup_pop(1);
  +    return res;
   }
  ...
  +    if (size > 0) {
  +        CUresult admit_res = module_admit_loaded(*module, scope->ctx,
  +                                                 scope->ctx_id, scope->dev, size);
  +        if (admit_res != CUDA_SUCCESS) {
  +            if (CUDA_FIND_ENTRY(cuda_library_entry, cuModuleUnload) != NULL) {
  +                CUresult unload_res = CUDA_OVERRIDE_CALL(cuda_library_entry,
  +                                                         cuModuleUnload, *module);
  ...
  +            *module = NULL;
  +            return admit_res;
  ```
  </details>

- **计量方式是"NVML 进程已用显存 − HAMi 已记账显存",即把此前所有漏记的字节都归给这次 module 加载。** 新函数 `sample_unaccounted_self_bytes()` 取 `get_process_gpu_memory()`(新导出,包了 NVML 的 `get_used_gpu_memory_by_pid`)减去 `get_self_device_memory_snapshot()`(新导出,从共享区自己的 proc slot 用 seqlock 读 `used[dev].total`)。**这是估算而非精确记账**:只要采样窗口内有别的未被 hook 的显存变化,就会被算进 module 账上。
  <details><summary>代码依据 src/cuda/event.c / src/utils.c / src/multiprocess/multiprocess_memory_limit.c</summary>

  ```diff
  +static int sample_unaccounted_self_bytes(CUdevice dev, int64_t *out) {
  +    memory_sampling_enter();
  +    if (get_self_device_memory_snapshot(dev, &hostpid, &tracked) == 0 &&
  +        get_process_gpu_memory(hostpid, dev, &nvml_used) == 0) {
  +        *out = (int64_t)nvml_used - (int64_t)tracked;
  ...
  +int get_process_gpu_memory(pid_t hostpid, int cudadev, uint64_t *used) {
  +    if (get_used_gpu_memory_by_pid(hostpid, cudadev, &raw) != NVML_SUCCESS) {
  +        return -1;
  +    }
  ...
  +int get_self_device_memory_snapshot(int cudadev, int32_t *hostpid, uint64_t *used_total) {
  +    do {
  +        while (1) {
  +            seq1 = atomic_load_explicit(&slot->seqlock, memory_order_acquire);
  +            if ((seq1 & 1) == 0) break;
  ...
  +        total = atomic_load_explicit(&slot->used[dev].total, memory_order_acquire);
  ```
  </details>

- **为了让上面那个减法成立,新增了两套"门闸 + 静默"原语,把采样和显存操作互斥开。** `memory_op_enter/leave` 是计数门(显存操作侧),`memory_sampling_enter/leave` 是静默侧:采样方把 `mem_op_sampling++` 后 **等所有 in-flight 显存操作归零**才读数,反之显存操作方在 `mem_op_sampling > 0` 时等待。同一对语义的 `module_graph_enter/leave` + `module_graph_quiesce_enter/leave` 用于 CUDA Graph 侧。两套都注册了 `pthread_atfork` 的 child handler 重置计数与 mutex,避免 fork 后继承到已占用的门闸。
  <details><summary>代码依据 src/allocator/allocator.c</summary>

  ```diff
  +void memory_op_enter(void) {
  +    if (mem_op_depth > 0) { mem_op_depth++; return; }
  +    pthread_mutex_lock(&mem_op_mutex);
  +    while (mem_op_sampling > 0) {
  +        pthread_cond_wait(&mem_op_cond, &mem_op_mutex);
  +    }
  +    /* No cancellation point between here and the count. */
  +    no_cancel_enter();
  +    mem_op_inflight++;
  +    mem_op_depth = 1;
  +}
  +void memory_sampling_enter(void) {
  +    pthread_mutex_lock(&mem_op_mutex);
  +    mem_op_sampling++;
  +    while (mem_op_inflight > 0) {
  +        pthread_cond_wait(&mem_op_cond, &mem_op_mutex);
  +    }
  ...
  +static void reset_memory_ops_after_fork(void) {
  +    mem_op_mutex = (pthread_mutex_t)PTHREAD_MUTEX_INITIALIZER;
  +    mem_op_inflight = 0;
  +    mem_op_sampling = 0;
  ```
  </details>

- **这两个门闸被铺到了几乎所有显存/graph 相关 hook 上,是本期改动面最广的部分。** `memory.c` 里 `check_oom`、`cuMemAllocManaged`、`cuMemAllocPitch_v2`、`cuMemFree_v2`、`cuMemCreate`、`cuMemRelease`、`cuMemMap`(本期新纳入,commit `1951b1f8` 标题即 `gate cuMemMap like cuMemUnmap and cuMemRelease`)、`cuMemUnmap`、`cuMemPoolTrimTo` 全部加了 `memory_op_enter/leave`;`allocator.c` 的 `add_chunk`/`remove_chunk`/`free_raw_async` 同样;`context.c` 的 `cuDevicePrimaryCtxRetain/Release/Reset`、`cuCtxDestroy_v2`、`cuGreenCtxDestroy`、`cuCtxSynchronize` 与 `stream.c` 的 `cuStreamSynchronize` 也加了。`graph.c` 侧的 `cuGraphInstantiate*`、`submit_graph`、`end_capture`、`cuGraphDestroy`、`cuGraphExecDestroy` 加的是 `module_graph_enter/leave`。
  <details><summary>代码依据 src/cuda/memory.c / src/cuda/graph.c</summary>

  ```diff
   CUresult cuMemMap( CUdeviceptr ptr, size_t size, size_t offset, CUmemGenericAllocationHandle handle, unsigned long long flags ) {
  +    memory_op_enter();
       vmm_map_entry *m = NULL;
       if (vmm_map_begin(handle, &m) != 0) {
  +        memory_op_leave();
           return CUDA_ERROR_OUT_OF_MEMORY;
       }
  ...
   CUresult cuMemFree_v2(CUdeviceptr dptr) {
  +    module_graph_enter();
  +    memory_op_enter();
       CUresult res = free_raw(dptr);
  ...
   CUresult cuGraphInstantiate(...) {
  +    module_graph_enter();
       CUresult res = graph_exec_prepare(hGraph, &state);
  -    if (res != CUDA_SUCCESS) return res;
  +    if (res != CUDA_SUCCESS) {
  +        module_graph_leave();
  +        return res;
  +    }
  ```
  </details>

- **module 配额与 CUDA Graph 内存池是联动的:module 加载失败会先去 trim graph 池再重试。** `reserve_module_memory()` 先无条件 `graph_reclaim(0)`,配额不过再算 `graph_trim_mask(dev, size)`、按 mask 回收一次、然后**重试一次**准入。也就是说 graph 持有的可回收显存会优先让位给 module 加载。
  <details><summary>代码依据 src/allocator/allocator.c</summary>

  ```diff
  +CUresult reserve_module_memory(CUdevice dev, size_t size) {
  +    graph_reclaim(0);
  +    CUresult ret = reserve_module_memory_impl(dev, size);
  +    if (ret != CUDA_SUCCESS) {
  +        unsigned int trim_mask = graph_trim_mask(dev, size);
  +        if (trim_mask != 0) graph_reclaim(trim_mask);
  +        ret = reserve_module_memory_impl(dev, size);
  +    }
  +    return ret;
  +}
  ```
  </details>

- **module 账本按 handle + context 代次挂账,三条退出路径都会退款。** 新的 `module_alloc_entry_t` 单链表记 `{handle, ctx, ctx_id, dev, size}`:`cuModuleUnload` 成功后 `module_release_unloaded(hmod)` 按 handle 摘链退款;`cuCtxDestroy_v2`/`cuGreenCtxDestroy` 后 `module_context_destroyed(ctx, id)` 按 ctx+代次批量退款;`cuDevicePrimaryCtxRelease/Reset` 后 `module_primary_context_released(dev, reset)` 处理 primary context,`reset=1` 时退款完再把同一 ctx 重新登记。链表也挂了 atfork + `reset_module_list_if_forked_locked()` 双保险,防止子进程退掉父进程的账。
  <details><summary>代码依据 src/allocator/allocator.c / src/cuda/context.c</summary>

  ```diff
  +void module_release_unloaded(CUmodule handle) {
  +    /* An unlinked entry must reach its refund in lock_shrreg. */
  +    no_cancel_enter();
  +    lock_module_list();
  +    while (*pp != NULL) {
  +        if ((*pp)->handle == handle) { victim = *pp; *pp = victim->next; break; }
  ...
  +    if (victim != NULL) {
  +        release_module_memory(victim->dev, victim->size);
  ...
       if (res == CUDA_SUCCESS) {
           graph_primary_context(dev, *pctx);
  +        module_primary_context(dev, *pctx);
  ...
       if (res == CUDA_SUCCESS) {
           graph_context_destroyed(ctx, id);
  +        module_context_destroyed(ctx, id);
       }
  ```
  </details>

- **PR 后半段(5 个提交)全是线程取消(pthread_cancel)安全加固,动机写在注释里:取消点落在 `lock_shrreg` 的 `sem_timedwait` 里会永久漏掉门闸计数或永久持有 `graph_mutex`。** 手法是引入按线程深度计数的 `no_cancel_enter/leave`(内部 `pthread_setcancelstate(PTHREAD_CANCEL_DISABLE)`),把 `graph_mutex` 的裸 `pthread_mutex_lock/unlock` 全量换成 `graph_lock()/graph_unlock()` 包装(allocator.c 里约 40 处),并给所有门闸配 `pthread_cleanup_push` 回滚函数。`event.c` 的 `finish_module_load` 额外把"二次采样 + 准入/回滚"整段包进 `allocator_no_cancel_enter/leave`,理由注释:**不能让一个已加载的 module 没挂上配额就留在显存里**。
  <details><summary>代码依据 src/allocator/allocator.c / src/cuda/event.c</summary>

  ```diff
  +/* Graph bookkeeping can wait in lock_shrreg with graph_mutex held. */
  +static void graph_lock(void) {
  +    no_cancel_enter();
  +    pthread_mutex_lock(&graph_mutex);
  +}
  +static void graph_unlock(void) {
  +    pthread_mutex_unlock(&graph_mutex);
  +    no_cancel_leave();
  +}
  ...
   static void graph_reclaim(unsigned int trim_mask) {
  -    pthread_mutex_lock(&graph_mutex);
  +    graph_lock();
       graph_poll_active();
  -    pthread_mutex_unlock(&graph_mutex);
  +    graph_unlock();
   }
  ...
  +    /* Keep post-load sampling and admission/rollback atomic under cancel so a
  +     * loaded module cannot remain resident without a quota charge. */
  +    allocator_no_cancel_enter();
  ```
  </details>

- **测试侧新增 `test/test_module_accounting.c`(1962 行,免 GPU)并扩了取消路径测试。** 原有的 `test_cuda_memory_compat.c`(+153)、`test_driver_admission_cancel.c`(+11)等也跟着改,commit `c5f62bacede5` 标题即 `test cancels during quota waits and sync bookkeeping`。这是该仓少见的"新能力自带大体量单测"。
  <details><summary>代码依据 helper 信号文件清单 / test/CMakeLists.txt</summary>

  ```diff
  + 1962  added     test/test_module_accounting.c
  +   21  modified  test/CMakeLists.txt
  +  153  modified  test/test_cuda_memory_compat.c
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi-core 的隔离边界正在从"我 hook 到的分配"扩张到"NVML 看到的进程总量"。** 本期用"NVML 已用 − HAMi 已记账"的差值去捞 module 显存,本质是承认 hook 覆盖不全,改用外部观测兜底。这套 `sample_unaccounted_self_bytes()` 原语一旦存在,就可以被复用到任何别的漏记来源(cuFFT/cuBLAS 的 workspace、JIT 编译缓存、cuDNN handle)。依据:`sample_unaccounted_self_bytes` 是独立的通用函数,签名里没有任何 module 语义;`memory_op_*`/`memory_sampling_*` 门闸也是通用命名、已铺到全部显存 hook 上。**证据只覆盖 module 加载这一个调用点**:本期没有第二个调用者,也没有周期性采样或"漏记总量"上报的代码。
- **"软隔离的显存配额"要开始变得更紧,这对现网是升级风险而非纯增益。** 同一个 `CUDA_DEVICE_MEMORY_LIMIT` 下,现在多出了 cubin 代码段与 context 全局量的开销,原本刚好跑得起来的任务可能在 `cuModuleLoad` 阶段拿到 OOM;且因为计量是"窗口内全部未记账差值",并发场景下有高估倾向。依据:`finish_module_load` 的准入失败路径直接卸载 module 并返回 `admit_res`;`sample_unaccounted_self_bytes` 的差值计算没有任何只归因 module 的过滤。**证据只覆盖 hook 内逻辑**:diff 里没有开关(没有新 env 变量、没有 `operatingMode` 分支)可以关掉 module 记账,也没有 HAMi 主仓侧配套的 device plugin / scheduler 改动去把这部分开销预留进 `deviceMemoryScaling` 之类的参数 —— 这个缺口要么在后续 PR 补,要么就得靠用户自己调高 limit。
- **CUDA Graph 显存池被明确定位成 module 加载的"可让位方"。** `reserve_module_memory` 的两阶段(先 `graph_reclaim(0)`,失败再 `graph_trim_mask` + reclaim + 重试)把 graph 池排在 module 之后的优先级上。依据:`reserve_module_memory()` 函数体本身。**证据只覆盖 module 这一条路径**:普通 `cuMemAlloc` 走的 `reserve_device_memory` 本期没有加同样的两阶段重试,所以这还不是统一的"显存回收优先级"机制。

## Project-HAMi/HAMi-WebUI: 12c3e132 -> bf6efda9

- 比较: https://github.com/Project-HAMi/HAMi-WebUI/compare/12c3e132742aba49aa66603b45be2140e3186dc3...bf6efda9d32f5c655894a69de979a6857a862b0a | ahead=2 | files=32 | Release: v1.3.0(未变)
- 提交:`refactor(server): remove dead legacy /v1 proto services, summary, and range monitor (#393)` https://github.com/Project-HAMi/HAMi-WebUI/commit/5629349b172f ;`chore(build): remove unused standalone frontend stages from Dockerfile (#394)` https://github.com/Project-HAMi/HAMi-WebUI/commit/bf6efda9d32f5c655894a69de979a6857a862b0a ;PR https://github.com/Project-HAMi/HAMi-WebUI/pull/393 、https://github.com/Project-HAMi/HAMi-WebUI/pull/394
- 说明:32 个文件里 28 个是净删除。helper 节选只给到 `monitor.proto` 和 `node.proto` 的前 80 行,其余为 compare API 补拉。

### AI 总结重点(源码 diff 为据)

- **三个 legacy gRPC service 定义被整体删除:`service Node`、`service Card`、`service Monitor`。** 对应消失的 HTTP 路由是 `POST /v1/summary`、`POST /v1/nodes`、`GET /v1/node`、`POST /v1/gpus`、`POST /v1/gpu-types`、`GET /v1/gpu`、`POST /v1/monitor/query/range-vector`、`POST /v1/monitor/query/instant-vector`、`POST /v1/monitor/summary`。request/reply message 大多保留(`GetAllNodesReq`、`GetGpuReq`、`QueryInstantRequest` 等还在,仍被 `/api/v1/*` 复用),被一起删掉的只有 legacy 专属的 `GetSummaryReq`/`DeviceSummaryReply`(含 `vgpu_used`/`core_total`/`node_count` 等 9 个字段)和 range 查询那一组 `Range`/`QueryRangeRequest`/`SamplePair`/`SampleStream`/`RangeResponse`。
  <details><summary>代码依据 server/api/v1/node.proto / card.proto / monitor.proto</summary>

  ```diff
  -service Node {
  -  rpc GetSummary (GetSummaryReq) returns (DeviceSummaryReply) {
  -      post: "/v1/summary"
  -  rpc GetAllNodes (GetAllNodesReq) returns (NodesReply) {
  -      post: "/v1/nodes"
  -  rpc GetNode (GetNodeReq) returns (NodeReply) {
  -      get: "/v1/node"
  -}
  -message DeviceSummaryReply {
  -  int32 vgpu_used = 1;
  -  int32 vgpu_total = 2;
  -  int32 core_used = 3;
  ...
  -service Card {
  -  rpc GetAllGPUs (GetAllGpusReq) returns (GPUsReply) { post: "/v1/gpus"
  -  rpc GetAllGPUTypes (GetAllGpusReq) returns (GPUsReply) { post: "/v1/gpu-types"
  ...
  -service Monitor {
  -  rpc QueryRange (QueryRangeRequest) returns (RangeResponse) {
  -      post: "/v1/monitor/query/range-vector"
  ```
  </details>

- **服务实现侧同步瘦身:三个 Service struct 都去掉了 `pb.Unimplemented*Server` 嵌入,构造函数签名跟着变。** `NodeService` 删掉 `summary *biz.SummaryUseCase` 字段与 `GetSummary` 方法,`NewNodeService` 从 4 参降到 3 参;`CardService` 删掉 `pb.UnimplementedCardServer` 与 `GetAllGPUTypes`(连同它的 provider 过滤 + 去重 + 按 Type 排序逻辑);`MonitorService` 从持有 `promClient + nodeUsecase + podUsecase` 三件套缩成只持有 `promClient`,`NewMonitorService` 从 3 参降到 1 参。
  <details><summary>代码依据 server/internal/service/node.go / card.go / monitor.go</summary>

  ```diff
   type NodeService struct {
  -	pb.UnimplementedNodeServer
  -	uc      *biz.NodeUsecase
  -	pod     *biz.PodUseCase
  -	summary *biz.SummaryUseCase
  -	source  resourceview.SnapshotSource
  +	uc     *biz.NodeUsecase
  +	pod    *biz.PodUseCase
  +	source resourceview.SnapshotSource
   }
  -func NewNodeService(uc *biz.NodeUsecase, pod *biz.PodUseCase, summary *biz.SummaryUseCase, source *resourceview.ObservedSnapshotSource) *NodeService {
  +func NewNodeService(uc *biz.NodeUsecase, pod *biz.PodUseCase, source *resourceview.ObservedSnapshotSource) *NodeService {
  ...
   type MonitorService struct {
  -	promClient  *prom.Client
  -	nodeUsecase *biz.NodeUsecase
  -	podUsecase  *biz.PodUseCase
  -	pb.UnimplementedMonitorServer
  +	promClient *prom.Client
   }
  ```
  </details>

- **range 查询的全部服务端逻辑(含两个保护性上限常量)随之消失。** 被删的有 `maxRangePointsPerSeries = 11000`、`maxRangeTotalPoints = 200000` 两个常量,`QueryRange` 方法,时间解析 `parseRangeTime`(RFC3339 优先、回退 server-local `DateTime`),以及补点逻辑 `fillLessSamplePoint` 和 Prometheus/VictoriaMetrics 对齐函数 `getSamplePointStartTime`。`QueryInstant` 保留。也就是说**服务端不再代理区间查询,前端要画趋势图只能自己打 Prometheus 或改走 `/api/v1`**。
  <details><summary>代码依据 server/internal/service/monitor.go</summary>

  ```diff
  -const (
  -	maxRangePointsPerSeries int64 = 11000
  -	maxRangeTotalPoints     int64 = 200000
  -)
  -func (s *MonitorService) QueryRange(ctx context.Context, req *pb.QueryRangeRequest) (*pb.RangeResponse, error) {
  ...
  -// Compatible with both Prometheus and VictoriaMetrics
  -func getSamplePointStartTime(startTime time.Time, step time.Duration, values []*pb.SamplePair) time.Time {
  ```
  </details>

- **业务层去掉了 Summary 用例和"组件健康"这一整条能力。** `biz.ProviderSet` 里移除 `NewSummaryUseCase`,`summary.go` 整文件删除;同时删掉 `ComponentTypeDeployment/StatefulSet/DaemonSet` 三个常量,以及 exporter 里依赖它们的 `systemComponentHealth()` —— 那个函数是用 `ALERTS{alertname="KubeDeploymentReplicasMismatch"}` / `kube_daemonset_status_desired_number_scheduled > ..._available` 这类 PromQL 判 HAMi 自身组件是否健康的。`queryInstantVal()` 因为失去唯一调用者也一起删了。
  <details><summary>代码依据 server/internal/biz/biz.go / server/internal/exporter/exporter.go</summary>

  ```diff
   var ProviderSet = wire.NewSet(
   	NewNodeUsecase,
   	NewPodUseCase,
  -	NewSummaryUseCase,
   	NewSchedulingUsecase,
   )
  -	ComponentTypeDeployment  = "deployment"
  -	ComponentTypeStatefulSet = "statefulset"
  -	ComponentTypeDaemonSet   = "daemonset"
  ...
  -func (s *MetricsGenerator) systemComponentHealth(ctx context.Context, componentType, componentName string) (float32, error) {
  -	case biz.ComponentTypeDeployment:
  -		query = fmt.Sprintf("ALERTS{alertname=\"KubeDeploymentReplicasMismatch\",deployment=\"%s\"} ", componentName)
  ```
  </details>

- **`/api/v1` 那一侧则在补 OpenAPI 文档:`resources.proto` 的 11 个 rpc 全部加上 `openapiv2_operation.summary`。** 这是本期 WebUI 唯一的净新增(+34/-0)。`generate-proto` 的 Makefile 目标还加了一行 `find api -type f \( -name '*_grpc.pb.go' -o -name '*_http.pb.go' \) -delete`,确保删掉 service 后生成的桩代码不会残留。
  <details><summary>代码依据 server/api/v1/resources.proto / server/Makefile</summary>

  ```diff
     rpc ListDevices (ListDevicesRequest) returns (GPUsReply) {
       option (google.api.http) = { get: "/api/v1/devices" };
  +    option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_operation) = {
  +      summary: "List accelerators";
  +    };
     }
  ...
     rpc GetDeviceConfig (GetDeviceConfigReq) returns (DeviceConfigReply) {
  +      summary: "Read the HAMi device configuration WebUI uses";
  ...
   generate-proto: check-proto-tools
  +	find api -type f \( -name '*_grpc.pb.go' -o -name '*_http.pb.go' \) -delete
   	kratos proto client .
  ```
  </details>

- **Dockerfile 删掉独立前端运行时(`web-entry-builder` / `frontend-runtime` / `frontend` 三个 stage,-38 行)。** 连带删掉的是 `scratch` 基础的前端镜像、`EXPOSE 3000`、`USER 65532:65532` 和 `HEALTHCHECK --interval=30s ... /apps/web-entry --healthcheck`。只保留 `unified-builder` 之后的统一镜像 —— 即前后端分离部署这条路被收掉了。
  <details><summary>代码依据 Dockerfile</summary>

  ```diff
  -FROM go-base AS web-entry-builder
  -COPY server/cmd/web-entry/ ./cmd/web-entry/
  -FROM scratch AS frontend-runtime
  -EXPOSE 3000
  -HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  -  CMD ["/apps/web-entry", "--healthcheck"]
  -ENTRYPOINT ["/apps/web-entry"]
  -FROM frontend-runtime AS frontend
   FROM go-base AS unified-builder
  ```
  </details>

### 后续发展方向 [AI]

- **WebUI 在做一次性的 API 面收口,从"legacy `/v1` + 新 `/api/v1` 双轨"并到单轨,并把 `/api/v1` 往可发布的 OpenAPI 规格上推。** 依据:同一个 PR 里一边删 `service Node/Card/Monitor` 的全部 `/v1` 路由,一边给 `resources.proto` 的 11 个 rpc 补 `openapiv2_operation.summary`;Makefile 还加了删除旧桩代码的清理步骤。**证据只覆盖 proto 与 server 代码**:本期 diff 里没有 `packages/web` 下的前端改动,所以"前端是否已全部切到 `/api/v1`"无法从这期 diff 验证,也看不到任何 deprecation 窗口或兼容层 —— 是直接删。
- **"HAMi 自身组件健康"这个观测维度被摘掉了,方向上看是把控制面健康判断交还给 kube-prometheus 体系。** 依据:`systemComponentHealth()` 及其三个 `ComponentType*` 常量被删,而它的实现本来就是在转译 `ALERTS{alertname="KubeDeploymentReplicasMismatch"}` 这类 kube-state-metrics/告警规则。**证据只覆盖删除动作**:diff 里没有替代实现(没有新的 health 相关 proto rpc、没有新 exporter 指标),所以"摘掉之后谁来显示组件健康"在本期没有答案。
- **镜像形态确定收敛到单体统一镜像。** 依据:`frontend-runtime`/`frontend` stage 与 `web-entry` 二进制的构建被删,commit 标题写明 `remove unused standalone frontend stages`。**证据只覆盖 Dockerfile**:`server/cmd/web-entry/` 源码目录是否也已删除、chart 里是否还有独立前端 Deployment,本期 diff 不涉及。

## 本期无实质改动(折叠)

<details><summary>2 个仓零新提交</summary>

- `Project-HAMi/volcano-vgpu-device-plugin`:HEAD 仍是 `8c77cb34`;Release `volcano-vgpu-device-plugin-1.13.0` 未变。
- `Project-HAMi/ascend-device-plugin`:HEAD 仍是 `9325759b`;Release `ascend-device-plugin-0.2.2` 未变。

</details>

## 对我们产品的启示

- **HAMi-core 的 module 显存记账要当成"升级会改变容量模型"的变更对待。** 如果我们的产品把 `CUDA_DEVICE_MEMORY_LIMIT`(或等价的 vGPU 显存规格)直接暴露给用户选规格,那么升级 HAMi-core 到含 PR #426 的版本后,同一个规格的可用显存会实际变小(多出 cubin + context 全局量),大模型推理镜像动辄加载几十个 module,累计量不小。建议:升级前用典型镜像实测 `cuModuleLoad` 阶段的增量,决定是否要在 `deviceMemoryScaling` 或规格表上留余量;另外注意本期**没有**提供关闭开关。
- **HAMi 抢占的 PDB 支持给了我们一个"企业级多租户抢占"的现成参照,但要盯紧 fail-closed 的运维可见性。** 它把 `NumPDBViolations` 回填给 kube-scheduler 而不自己排序,这个做法值得抄;但"PDB informer 不等同步 + 未同步就拒绝抢占"意味着 RBAC 漏配只会表现为"抢占莫名不生效",且本期没有任何 metrics/Event 暴露。我们自家若引入类似路径,应该补一个明确的就绪条件或告警指标。
- **HAMi-WebUI 的 `/v1` 清零说明它的 API 还没有兼容性承诺,不要在我们的控制台里直接依赖。** 一个 patch 版本内就删掉了 9 条路由和 `/v1/summary` 这种概览接口,且无 deprecation 窗口。若要集成,应只用 `/api/v1/*`(本期在补 OpenAPI summary,相对更像"对外"面),并自己做一层适配。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=132d6d2216f0d87effea7834b981eff576eaad42 branch=master release=v2.11.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=8dfdc4a8d968d1b08ade062e8b836b8f2138b3df branch=main release=— scanned=2026-12-01 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=8c77cb345fbef6c6070d6d47aae543788533677e branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-01 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=bf6efda9d32f5c655894a69de979a6857a862b0a branch=main release=v1.3.0 scanned=2026-12-01 -->
