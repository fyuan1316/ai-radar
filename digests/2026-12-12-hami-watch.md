# HAMi diff 雷达 2026-12-12

## 摘要
- HAMi 主仓 2 个小修复,都是"让已有能力在边界场景下不出错":天数智芯(iluvatar)/摩尔线程(mthreads)准入改写多卡 core limit 时同步改 request,修复带显式 core request 的多卡 Pod 被 API Server 以 "must be equal to limit" 拒绝;监控侧把 v2.9.0 之前格式的 GPU 分配注解按 init 容器对齐,防止把应用容器进程误判为"未知进程"。
- HAMi-WebUI 1 个连续性修复(#420):普通 watch 流量不再把已经一致的资源快照判为过期;降级只标到出问题的那个源(node/pod informer 或 device catalog);首页 Inventory 遇到瞬时连续性原因会自动重试一次(50ms)。解决的是总览页分配量"假掉线"。
- HAMi-core 只改测试和 OWNERS(graph 显存测试改为读共享缓存做核算;新增 approver maverick-woo),hook 内核 libvgpu 本身没变,Vulkan 软切分依旧未落地。另外 2 个仓无新提交。

## 当日重要改变
- HAMi-core [弃用/移除] 提交标题含 "drop":"test: share graph cache validation and drop the free-memory check"。只涉及 test/test_graph_persistent_gpu.c,净 diff 里看不到产品代码删除,对软切分能力无影响,按规则列出。https://github.com/Project-HAMi/HAMi-core/commit/3ac1eaf069
- 其余仓未命中信号:无 API/CRD/proposal 路径改动,Release 没有变化(HAMi v2.11.1、WebUI v1.3.0)。

## Project-HAMi/HAMi: 4fd1b56a -> 7f889fae
- 比较: 4fd1b56a2314745b5cc3a869701babda436a967c -> 7f889fae | ahead=2 | files=6 | Release: v2.11.1
- https://github.com/Project-HAMi/HAMi/compare/4fd1b56a2314745b5cc3a869701babda436a967c...7f889fae07106f58df6f35a175d9d8f9d73bc8c6

### AI 总结重点(源码 diff 为据)
- **iluvatar / mthreads `MutateAdmission`:改写 core limit 时同步 request**(#3699,https://github.com/Project-HAMi/HAMi/commit/7f889fae07)。
  - 修复前:`count>1` 时把 `ResourceCoreName` 的 limit 改成 `count×100`(iluvatar)或 `count×coresPerMthreadsGPU`(mthreads),request 不动。
  - 问题在于 API Server 做 defaulting 时不会覆盖已有的 request,而扩展资源要求 request 等于 limit。所以用户显式写了 core request 的多卡 Pod 会被拒,报 "must be equal to <core> limit"。
  - 修复后:只有原本就带 core request 的容器,才把 request 改成和新 limit 相同;没有 core request 的,不会凭空加一个。
  - mthreads 把两处改写(多卡,以及单卡不带 sgpu-memory)收进 `setCores` 闭包。
  - 测试覆盖的场景:iluvatar 两卡 50→200;mthreads 两卡 8→32、单卡 8→16。
  <details><summary>代码依据 pkg/device/iluvatar/device.go</summary>

  ```diff
  -			ctr.Resources.Limits[corev1.ResourceName(dev.config.ResourceCoreName)] = *resource.NewQuantity(count.Value()*int64(100), resource.DecimalSI)
  +			coreName := corev1.ResourceName(dev.config.ResourceCoreName)
  +			cores := *resource.NewQuantity(count.Value()*int64(100), resource.DecimalSI)
  +			ctr.Resources.Limits[coreName] = cores
  +			if _, exists := ctr.Resources.Requests[coreName]; exists {
  +				ctr.Resources.Requests[coreName] = cores
  +			}
  ```
  </details>
  <details><summary>代码依据 pkg/device/mthreads/device.go</summary>

  ```diff
  +		setCores := func(value int64) {
  +			coreName := corev1.ResourceName(MthreadsResourceCores)
  +			cores := *resource.NewQuantity(value, resource.DecimalSI)
  +			ctr.Resources.Limits[coreName] = cores
  +			if _, exists := ctr.Resources.Requests[coreName]; exists {
  +				ctr.Resources.Requests[coreName] = cores
  +			}
  +		}
  ...
  -			ctr.Resources.Limits[corev1.ResourceName(MthreadsResourceCores)] = *resource.NewQuantity(count.Value()*coresPerMthreadsGPU, resource.DecimalSI)
  +			setCores(count.Value() * coresPerMthreadsGPU)
  ...
   		if !memok {
  -			ctr.Resources.Limits[corev1.ResourceName(MthreadsResourceCores)] = *resource.NewQuantity(count.Value()*coresPerMthreadsGPU, resource.DecimalSI)
  +			setCores(count.Value() * coresPerMthreadsGPU)
  ```
  </details>

- **监控 `allocatedProcessOwners`:旧格式分配注解先按 init 容器对齐再归属进程**(#3695,https://github.com/Project-HAMi/HAMi/commit/c5d6318b36)。
  - 修复前:注解解码后直接按 `InitContainerStatuses ++ ContainerStatuses` 的下标对应分配槽位。v2.9.0 之前写入的注解只给 app 容器留了槽位,所以对含 init(sidecar)容器的 Pod,下标会整体错位:app 容器的 GPU 进程算到 init 名下,app 本身的进程反被计为 unknown process。
  - 修复后:先调用 `device.AlignLegacyInitSlots`。这个函数不在本期 diff 中,是在 HEAD 的 `pkg/device/initContainer.go` 里读到的:它判断槽位数是否等于 `len(Containers)+1`,是就说明注解是旧格式,在前面补 `numInit` 个空槽。
  - 新测试的断言:旧格式下 app 进程 unknown=0、未分配 GPU 的 init 进程 unknown=1;新格式的归属不受影响。
  <details><summary>代码依据 pkg/monitor/nvidia/unknown_processes.go</summary>

  ```diff
   		if err != nil {
   			return nil, fmt.Errorf("decode GPU allocation: %w", err)
   		}
  +		device.AlignLegacyInitSlots(pod, allocations)
   		statuses := append(append([]corev1.ContainerStatus{}, pod.Status.InitContainerStatuses...), pod.Status.ContainerStatuses...)
  ```
  </details>

### 后续发展方向 [AI]
- **国产卡准入在补"多卡整卡"这条路径的 K8s 语义一致性。** 上期刚把 remotegpu 整数校验移进 MutateAdmission、准入失败改为 Denied,这期又修 request 与 limit 不一致。方向是让 webhook 改写后的 Pod 一定能过 API Server 校验,把问题挡在准入阶段,而不是 Pod 创建失败。
  - 证据边界:只覆盖 iluvatar 和 mthreads 两个 hunk。没核对 metax、mlu、hygon、enflame 等其他厂商的 `MutateAdmission` 是否也有"改 limit 不改 request"的同类写法。
  - 对我们的启示:如果自研 webhook 也改写扩展资源,request 要同步改。
- **监控层开始给存量 Pod 做跨版本注解兼容。** 只要集群里还跑着 v2.9.0 之前调度的 Pod,unknown process 指标就会误报,这期是在给这个升级场景收尾。
  - 证据边界:只看了 monitor 的这一处调用。scheduler 和 numa_refit_handler 里也引用了 `AlignLegacyInitSlots`,是在 base 之前就已存在,还是本期新增,未逐个核对。

## Project-HAMi/HAMi-WebUI: 49f53b99 -> a2600cb5
- 比较: 49f53b994da5fb0ea098c356aa3cad283581ff95 -> a2600cb5 | ahead=1 | files=10 | Release: v1.3.0
- https://github.com/Project-HAMi/HAMi-WebUI/commit/a2600cb54b(#420)

### AI 总结重点(源码 diff 为据)
- **`resourceSnapshotSource.Capture`:把连续性校验的时点提前到"刚读完 ledger"那一刻。**
  - 修复前:等 `providerfacts.Build` 聚合完以后才调 `nodeTracker.unchanged` / `podTracker.unchanged`。聚合期间只要来一条普通 watch 事件,整份快照就会被判为 `source_changed_during_snapshot`。
  - 修复后:新增 `Ledger.AllocationSnapshotAfterRead(afterRead)`,在释放读锁、拿到不可变 entry 指针之后、clone/排序之前立即执行回调,记录 unchanged 结果和 `snapshotAt`;`Build` 的时间戳也改用 `snapshotAt`,不再用 `time.Now()`。
  <details><summary>代码依据 server/internal/data/resource_facts.go / podfacts/ledger.go</summary>

  ```diff
  -	pods := r.pods.AllocationSnapshot()
  +	pods := r.pods.AllocationSnapshotAfterRead(func() {
  +		nodeUnchanged = nodeTracker.unchanged(nodeProof)
  +		podUnchanged = podTracker.unchanged(podProof)
  +		snapshotAt = time.Now()
  +	})
  ...
  -	out := providerfacts.Build(nodes, catalog, pods, r.selectors, r.log, time.Now(), nodeCoverage, ...)
  +	out := providerfacts.Build(nodes, catalog, pods, r.selectors, r.log, snapshotAt, nodeCoverage, ...)
  // ledger.go
   	l.mu.RUnlock()
  +	if afterRead != nil {
  +		afterRead()
  +	}
  ```
  </details>

- **Build 之后的降级改成"按源、按原因"。** 判据有两处变化。
  - 降级触发条件:从"序列号有任何变化"改成新增的 `informerContinuity.watchHealthy`。它比较 `watchGeneration`,只在 watch 断开或 relist 时返回 false,并带上 tracker 自己的 reason。
  - Bookmark 事件:不再 `s.sequence++`,所以心跳 bookmark 也不会被当作对象变化。
  - 原来的 `incompleteCoverage` 会把所有 Known 源一刀切成 unverified;现在换成 `degradeInventory` / `degradeCoverageSource(c, sourceName, reason)`,只改名字匹配的那个源,源不存在就追加。reason 以 `_forbidden` / `_unauthorized` 结尾时,状态标成 `no_permission`,不再是 `unverified`。
  - 调整前,pod 侧一断,inventory 也会连带降级;调整后,pod 断只影响 `AllocationCoverage`,catalog 换版只影响 `device_catalog` 源。
  <details><summary>代码依据 server/internal/data/resource_facts.go / informer_continuity.go</summary>

  ```diff
  -	inventoryChanged := !nodeTracker.unchanged(nodeProof) || r.catalog.Snapshot() != catalog
  -	if inventoryChanged {
  -		incompleteCoverage(out.NodeCoverage, "source_changed_during_snapshot")
  +	catalogChanged := r.catalog.Snapshot() != catalog
  +	nodeHealthy, nodeReason := nodeTracker.watchHealthy(nodeProof)
  +	podHealthy, podReason := podTracker.watchHealthy(podProof)
  +	if !nodeHealthy {
  +		degradeInventory(out, "shared_node_informer", nodeReason)
  +	}
  +	if catalogChanged {
  +		degradeInventory(out, "device_catalog", "source_changed_during_snapshot")
   	}
  -	if inventoryChanged || !podTracker.unchanged(podProof) {
  +	if !podHealthy {
  +		degradeCoverageSource(pods.Coverage, "shared_pod_informer", podReason)
  ...
  +	stateReason := "unverified"
  +	if strings.HasSuffix(reason, "_forbidden") || strings.HasSuffix(reason, "_unauthorized") {
  +		stateReason = "no_permission"
  +	}
  // informer_continuity.go
   	if event.Type == watch.Bookmark {
   		s.rv = obj.GetResourceVersion()
  -		s.sequence++
   		return true
  ...
  +func (s *informerContinuity) watchHealthy(v continuitySnapshot) (bool, string) {
  +	if s.ready && s.watchGeneration == v.watchGeneration {
  +		return true, ""
  +	}
  ```
  </details>

- **"瞬时连续性"判定从 exporter 私有函数上移到 `resourceview`,判据也变严了,首页据此有限重试一次。**
  - 修复前:`exporter.transientContinuityScope` 只要 coverage 里有任意一个源带瞬时 reason 就返回 true。
  - 修复后:公共的 `resourceview.TransientContinuityScope` 要求所有非 Known 的源都是瞬时原因才算瞬时(有一个例外:`dependent_fact_replay_pending` 期间允许 `hami_allocation_annotations` 源出现 `unmatched_allocation_identity`)。断连、RBAC 这类非瞬时原因不再被当作"可重试"。
  - `OverviewService.GetInventory` 新增 `shouldRetryOverviewSnapshot`:命中就等 `overviewSnapshotRetryDelay=50ms` 再取一次快照,且尊重 ctx deadline。
  <details><summary>代码依据 server/internal/resourceview/state.go / service/overview.go</summary>

  ```diff
  +func coverageHasOnlyTransientContinuity(c *viewv1.Coverage) bool {
  ...
  +		if IsTransientContinuityReason(source.GetParams()["continuity"]) {
  +			sawTransient = true
  +			continue
  +		}
  ...
  +		return false
  +	}
  +	return sawTransient
  // overview.go
  +const overviewSnapshotRetryDelay = 50 * time.Millisecond
  +	if shouldRetryOverviewSnapshot(snapshot) {
  +		...
  +		if deadline, ok := ctx.Deadline(); !ok || time.Until(deadline) > delay {
  +			timer := time.NewTimer(delay)
  ```
  </details>

### 后续发展方向 [AI]
- **WebUI 后端在把"数据完整性"做成可分源、可分原因的一等语义。** 前几期做的是 Coverage/SourceState 结构,这期让它在真实集群持续 watch 流量下不再误报。
  - 方向判断:控制台上的"数据不全"提示会细化到具体是哪个 informer、因为什么(断连、权限还是 catalog 换版),而不是笼统一句"数据过期"。
  - 对我们产品的启示:多副本控制台从 informer 聚合 GPU 分配量时,"快照一致性校验放在哪一步"和"降级粒度"决定了总览页会不会抖动。这里的做法(锁外回调取证、按源降级、有界重试一次)可以直接借鉴。
  - 证据边界:看到了 resource_facts、informer_continuity、state、overview、ledger 的 hunk(resource_facts 有截断)。667 行测试只读到 fixture 开头,没看前端怎么展示 `no_permission` 和 `unverified` 的区别。

## Project-HAMi/HAMi-core: f0288c05 -> b13e30a8
- 比较: f0288c05339a5bbd568e534141688978a2b45c4f -> b13e30a8 | ahead=6 | files=3 | Release: —
- https://github.com/Project-HAMi/HAMi-core/compare/f0288c05339a5bbd568e534141688978a2b45c4f...b13e30a8b16ae51d48b6d203b07ee114367c193e(PR #467 graph 测试、#479 OWNERS)

### AI 总结重点(源码 diff 为据)
- **graph 持久显存测试 `test_graph_persistent_gpu.c` 的核算改了口径,本期只改测试,src 未动。**
  - 修复前:靠 `dlsym` 取 libvgpu 导出的 `get_current_device_memory_usage/limit`,配额固定为 `CUDA_DEVICE_MEMORY_LIMIT=1024m`。
  - 修复后:配额先设为 `0`(即不限),子进程直接 mmap 共享缓存文件读核算(`map_test_cache` 会校验文件大小、magic、版本号、proc_num==1、pid==自身)。先量出 primary context 的占用,再用 `set_test_limit(usage + allowance)` 写入配额:retired-root 模式给 1024MiB,其余模式给 768MiB。
  - 新增 `native_graph_headroom`:不经过 HAMi,先用原生驱动试分配 2×512MiB 的 graph 内存节点,失败就以 77 跳过。
  - CTest 超时从 30s 调到 90s。
  - 目的:消除 Release 构建和不同卡上 context 基础开销带来的误判。不涉及 hook 行为变化。
  <details><summary>代码依据 test/test_graph_persistent_gpu.c(hunk 截断,未覆盖全部)</summary>

  ```diff
  -    setenv("CUDA_DEVICE_MEMORY_LIMIT", "1024m", 1);
  +    /* The child measures its primary-context charge before setting its quota. */
  +    setenv("CUDA_DEVICE_MEMORY_LIMIT", "0", 1);
  ...
  -    uint64_t (*usage)(int) = dlsym(RTLD_DEFAULT, "get_current_device_memory_usage");
  -    uint64_t (*limit)(int) = dlsym(RTLD_DEFAULT, "get_current_device_memory_limit");
  +    if (read_accounting(&usage, &limit) != 0) return 1;
  +    uint64_t allowance = (strcmp(argv[1], "retired-root") == 0 ? 1024ull : 768ull) * MIB;
  +    if (usage > UINT64_MAX - allowance || set_test_limit(usage + allowance) != 0) return 1;
  ```
  </details>
- **OWNERS:approvers 新增 `maverick-woo`。**
  <details><summary>代码依据 OWNERS</summary>

  ```diff
   approvers:
     - archlitchi
  +  - maverick-woo
     - moezdil
  ```
  </details>

### 后续发展方向 [AI]
- 软切分内核这几期都在补 CUDA Graph 显存核算的测试,说明上游把 graph 内存池纳入配额当作正式承诺,而且要求在 Release 构建下也可靠。
  - 证据边界:本期只有测试 diff。graph 核算的实现(src/)这期没有改动,Dockerfile 也没变,仍只拷 `libvgpu.so`,Vulkan 软切分未落地。

## 本期无实质改动

<details><summary>展开</summary>

- Project-HAMi/volcano-vgpu-device-plugin:c0032095,无新提交
- Project-HAMi/ascend-device-plugin:11b04448,无新提交

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=7f889fae07106f58df6f35a175d9d8f9d73bc8c6 branch=master release=v2.11.1 scanned=2026-12-12 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=b13e30a8b16ae51d48b6d203b07ee114367c193e branch=main release=— scanned=2026-12-12 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-12 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-12 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=a2600cb54b90b805b06d503e42150618480e4d73 branch=main release=v1.3.0 scanned=2026-12-12 -->
