# HAMi diff 雷达 2026-11-30

## 摘要

- **HAMi 调度器的拓扑感知调度开始真正影响选点(PR-2,#3548)**:此前 `topologyView` 只维护拓扑缓存、不参与决策。本期新增 `applyTopologyFilter`(hard 模式剔除节点)和 `applyTopologyScore`(soft 模式按与同组已落点节点的 LCA 距离加分),接入 `calcScoreWithOptions`。功能**按 Pod 显式开启**:Pod 需带 `hami.io/topology-mode` 或 `hami.io/topology-highest-tier-allowed` 注解,并能识别出所属作业组。gang 准入仍未实现,代码注释写明"lands in a later PR"。
- **ResourceQuota 补洞推进到 remotegpu(#3571)**:昨天的 digest 记了 remotegpu `device.go` 里完全没有配额检查,本期在 `RemoteGPUDevices.Fit()` 成功分支里补上了 `device.FitPodQuota`。仍没看到配额检查的后端:biren / tecorigin / vastai / awsneuron。
- **HAMi-core 修了一批内存安全和并发问题(#444/#449/#450/#452/#454)**:NVML 设备数超过 `CUDA_DEVICE_MAX_COUNT` 时会越界写进共享区的 `limit[]`;allocator 的链表读写此前不加锁;`cuLaunchKernelEx`/`cuMemCreate` 收到 NULL 参数会解引用崩溃;`nvmlDeviceGetMemoryInfo(NULL)` 错误地返回 SUCCESS。另外 volcano-vgpu 插件开始在启动时探测内核 `dmem` cgroup 的 NVIDIA 显存区域(#278),目前只打日志。

## 当日重要改变

> 严格信号表(弃用/移除、API/CRD、架构 proposal、版本跨档、新包)本期**均未命中**:helper 的 API/CRD 探测三仓都是 0;`pkg/scheduler/topology/` 和 volcano 的 `pkg/info/` 都是已有目录;三仓 Release 不变。下面两条沿用 11-22 期的 `[行为变更]` 口径列出,因为它们改变了现网调度结果。

- Project-HAMi/HAMi [行为变更] 拓扑 hard 模式:Pod 声明 `hami.io/topology-mode=hard` 加 `hami.io/topology-highest-tier-allowed=N` 后,调度器会剔除与同组已落点节点的最低公共祖先(LCA)层级大于 N 的节点,失败原因记为新常量 `HyperNodeTierNotFit`。同组还没有任何 Pod 落点时,不在拓扑模型里的节点也会被剔除。新增 flag `--topology-mode`(默认 soft)和 `--topology-score-weight`(默认 20)。证据:`pkg/scheduler/topology_placement.go`、`pkg/util/types.go`、`cmd/scheduler/main.go` — https://github.com/Project-HAMi/HAMi/pull/3548
- Project-HAMi/HAMi [行为变更] remotegpu 的 `Fit()` 开始执行命名空间 ResourceQuota。不写显存的整卡请求按整卡显存计入配额,超额时返回 `ResourceQuotaNotFit`;此前 remotegpu Pod 不受配额约束。证据:`pkg/device/remotegpu/device.go` — https://github.com/Project-HAMi/HAMi/pull/3571

## Project-HAMi/HAMi: 11fb0e74 -> e7f33bcd
- 比较: https://github.com/Project-HAMi/HAMi/compare/11fb0e74548665f0ea71a6cc37c2b19121fecfda...e7f33bcd65b6f290f13f050dfa1f279590332bc3 | ahead=4 | files=16 | Release: v2.11.0(未变)
- 提交:#3548 https://github.com/Project-HAMi/HAMi/commit/e7f33bcd65b6f290f13f050dfa1f279590332bc3 ;#3571 https://github.com/Project-HAMi/HAMi/commit/8e8de63900de5086291a110b4239ca822f28aa8c ;#3568(kunlun 单测)https://github.com/Project-HAMi/HAMi/commit/093301add03cc2066a1b7ef07cb5c4566643d66f ;#3554(vastai ScoreNode 单测)https://github.com/Project-HAMi/HAMi/commit/60ad2cdc077ed4054d90be6d24dde84247bf74d5
- 说明:helper 的节选把 `topology_placement.go` 截在了第 80 行。下面引用的 `applyTopologyFilter`、`applyTopologyScore`、`topologyGroupKey` 等函数是用 compare API 补拉的全量 patch;`main.go`/`common.go` 两个小文件也是补拉的。

### AI 总结重点(源码 diff 为据)

- **拓扑能力从"只维护缓存"变成"参与 Filter 和 Score"。** `calcScoreWithOptions` 在并发逐节点打分之前先算出 `topoPlan := s.topologyPlanFor(task)`,然后调 `applyTopologyFilter`,直接从 `nodes` map 里删掉不合格节点。打分完成、做完 taint 打分之后,再调 `applyTopologyScore`。`topology_model.go` 的注释也从"Placement decisions … land in later PRs"改成了"Soft scoring and hard filtering consume this view; gang admission lands in a later PR"。
  <details><summary>代码依据 pkg/scheduler/score.go / topology_model.go</summary>

  ```diff
  +	// Soft/hard topology rules for this pod. The plan is nil, and both calls
  +	// then do nothing, unless the pod opted in and belongs to a group.
  +	topoPlan := s.topologyPlanFor(task)
  +	s.applyTopologyFilter(topoPlan, task, nodes, failedNodes, recordEvents)
  ...
   	s.applyTaintTolerationScore(&res, task)
  +	s.applyTopologyScore(topoPlan, task, &res)
  -// built from node labels. Placement decisions that consume this view land in
  -// later PRs; this file only keeps the cache fresh.
  +// built from node labels. Soft scoring and hard filtering consume this view;
  +// gang admission lands in a later PR.
  ```
  </details>

- **按 Pod 开启,共三个新注解。** `topologyRequirement` 的解析规则:
  - 两个注解都不带:不启用拓扑规则,行为与改动前一致。
  - 只带 mode、不带 tier:返回 `unlimitedTier = -1`,只排序不剔除。
  - tier 非法(非数字或负数)且有效 mode 是 hard:不放弃约束,而是收紧到 tier=0,即只允许与同组落在同一节点(注释原话 "Hard mode must not fail open")。
  - tier 非法且是 soft:放弃拓扑规则。

  另有 `hami.io/topology-group` 可以手工指定作业组。
  <details><summary>代码依据 pkg/util/types.go / pkg/scheduler/topology_placement.go</summary>

  ```diff
  +	TopologyModeAnnotationKey = "hami.io/topology-mode"
  +	TopologyHighestTierAnnotationKey = "hami.io/topology-highest-tier-allowed"
  +	TopologyGroupAnnotationKey = "hami.io/topology-group"
  ...
  +	tier, err := strconv.Atoi(raw)
  +	if err != nil || tier < 0 {
  +		// Hard mode must not fail open: keep the pod constrained to the
  +		// tightest valid cap (the node itself) instead of dropping topology.
  ...
  +		if effectiveMode == util.TopologyModeHard {
  +			klog.ErrorS(nil, "Invalid topology highest tier; falling back to node-only hard topology",
  +				"pod", klog.KObj(pod), "tier", raw)
  +			return 0, util.TopologyModeHard, true
  ```
  </details>

- **作业组怎么认定。** `topologyGroupKey` 按以下优先级取组:
  1. `hami.io/topology-group` 注解;
  2. 依次匹配标签 `job-name`、`training.kubeflow.org/job-name`、`volcano.sh/job-name`、`util.PodGroupLabel`(scheduler-plugins 的 PodGroup);
  3. 控制器 OwnerReference(Kind+UID)。

  组键都带 namespace 前缀,所以**不会跨命名空间成组**。同组已落点节点由 `topologyGroupPlacement` 取并集,来源有两个:informer 里已绑定的 Pod,以及 `podManager` 中本调度器预留、但 API server 还没观察到的 Pod。这样同一调度轮里先调度的兄弟 Pod 也能约束后面的 Pod。
  <details><summary>代码依据 pkg/scheduler/topology_placement.go</summary>

  ```diff
  +var topologyGroupLabels = []string{
  +	"job-name",
  +	"training.kubeflow.org/job-name",
  +	"volcano.sh/job-name",
  +	util.PodGroupLabel,
  +}
  ...
  +	for _, owner := range pod.OwnerReferences {
  +		if owner.Controller != nil && *owner.Controller {
  +			return pod.Namespace + "/" + owner.Kind + "/" + string(owner.UID)
  ...
  +	for _, info := range s.podManager.ListPodsInfo() {
  +		if info.Pod == nil || info.UID == task.UID || info.Namespace != task.Namespace {
  ```
  </details>

- **hard 模式的剔除规则和事件策略。** `Tree.CheckCandidate` 逐个比较候选节点与同组已落点节点:LCA 层级 > `highestTierAllowed` 就判违规;与已落点节点没有任何公共拓扑域(`UnknownTier`)时,即使上限设得很大也一律剔除。同组首个 Pod 没有参照节点,这时只剔除 `!tree.InModel(nodeID)` 的节点,也就是没打拓扑 tier 标签的节点。只有把候选节点全部剔光时才记 Event,部分剔除只写进 failedNodes 和日志。
  <details><summary>代码依据 pkg/scheduler/topology/topology.go / topology_placement.go</summary>

  ```diff
  +func (t *Tree) CheckCandidate(candidate string, placed []string, highestTierAllowed int) *Violation {
  ...
  +		tier := t.TierOf(candidate, peer)
  +		unknown := tier == t.UnknownTier()
  +		if !unknown && tier <= highestTierAllowed {
  +			continue
  +		}
  ...
  +		if len(plan.placed) == 0 {
  +			if plan.view.tree.InModel(nodeID) {
  +				continue
  +			}
  +			delete(*nodes, nodeID)
  +			failedNodes[nodeID] = common.GenReason(map[string]int{common.HyperNodeTierNotFit: 1}, 1)
  ...
  +	if recordEvents && len(*nodes) == 0 {
  +		s.recordFilteringFailures(task, map[string][]string{common.HyperNodeTierNotFit: rejected})
  ```
  </details>

- **soft 模式打分。** `Tree.Locality` 计算候选节点对每个已落点节点的 `(UnknownTier - TierOf)/UnknownTier`,再取均值,范围 0 到 1。加分为 `TopologyScoreWeight × locality`,默认权重 20,注释说明这是"两倍常规设备分步长,足以压过单一 packing 维度"。spread 策略下加分取反,因为 spread 挑最低分,取反后仍然倾向更近的节点。启动时校验 `--topology-mode` 只接受 hard/soft,权重必须有限且非负。
  <details><summary>代码依据 pkg/scheduler/topology_placement.go / config/config.go / cmd/scheduler/scheduler_options.go</summary>

  ```diff
  +		bonus := config.TopologyScoreWeight * float32(locality)
  +		if policy.NodePolicyUsesSpread(nodeScores.Policy) {
  +			bonus = -bonus
  +		}
  +		nodeScore.Score += bonus
  ...
  +const DefaultTopologyScoreWeight float32 = 20
  ...
  +	if math.IsNaN(weight) || math.IsInf(weight, 0) || config.TopologyScoreWeight < 0 {
  +		return fmt.Errorf("--topology-score-weight must be finite and non-negative, got %v", config.TopologyScoreWeight)
  ```
  </details>

- **remotegpu 接入配额。** `RemoteGPUDevices.Fit` 在 `fit==true` 返回之前,对 `tmpDevs[request.Type]` 调用 `device.FitPodQuota`,不通过就返回空分配和 `ResourceQuotaNotFit`。新单测 `TestFit_RespectsMemoryQuota` 用的 quota 资源名是 `limits.` + `RemoteGPUResourceMemory`,并覆盖了以下用例:整卡请求超配额、同一 Pod 内前一个容器已占 2000MiB 后的累计。
  <details><summary>代码依据 pkg/device/remotegpu/device.go</summary>

  ```diff
   	if fit {
  +		if !device.FitPodQuota(pod, allocated, RemoteGPUDevice, tmpDevs[request.Type]) {
  +			klog.V(3).InfoS(common.ResourceQuotaNotFit, "pod", klog.KObj(pod), "devices", tmpDevs[request.Type])
  +			return false, map[string]device.ContainerDevices{}, common.GenReason(map[string]int{common.ResourceQuotaNotFit: len(devices)}, len(devices))
  +		}
   		return true, tmpDevs, ""
  ```
  </details>

- kunlun(#3568)和 vastai(#3554)两个提交只加了 `device_test.go`,没有改生产代码。

### 后续发展方向 [AI]

- **HAMi 在扩展器里自己实现了一套类 HyperNode 的网络拓扑调度,与 Volcano HyperNode、K8s 的 TAS/Kueue 路线并行。** 依据:失败原因直接命名为 `HyperNodeTierNotFit`;组识别同时兼容 Kubeflow、Volcano、PodGroup 标签。下一步按注释是 gang admission,也就是整组一次性准入。在那之前,hard 模式只约束后到的 Pod;首个 Pod 只要求落在拓扑模型内,选在哪个域没有全局最优。证据只覆盖本期 diff,没有看 #3548 的 PR 讨论和 PR-1 的设计文档。
- **这条路径属于 HAMi extender 调度,与 DRA 原生路径无关。** 拓扑信息完全来自节点标签(`--topology-tier-labels`),没有 ResourceSlice 或设备属性参与。
- **配额补洞还剩 4 家后端。** 截至本期,按 11-22、11-29 和本期累计,仍未在 `Fit()` 里看到配额检查的有 biren、tecorigin、vastai、awsneuron。vastai 本期只加了 ScoreNode 测试,没有动 Fit。

## Project-HAMi/HAMi-core: d4647013 -> 5c844a31
- 比较: https://github.com/Project-HAMi/HAMi-core/compare/d4647013f3c0c451274a0dec7ad0af8646ad604c...5c844a3165d450654ec423bd43d1fd05a24385f8 | ahead=11(5 个 PR + 1 个测试整理,其余为 merge)| files=11 | Release: —
- PR:https://github.com/Project-HAMi/HAMi-core/pull/444 、https://github.com/Project-HAMi/HAMi-core/pull/449 、https://github.com/Project-HAMi/HAMi-core/pull/450 、https://github.com/Project-HAMi/HAMi-core/pull/452 、https://github.com/Project-HAMi/HAMi-core/pull/454

### AI 总结重点(源码 diff 为据)

- **共享区越界写修复(#452)。** `init_device_info` 原先直接用 `nvmlDeviceGetCount_v2` 返回的设备数循环填 `uuids[]`。新测试注释说明:`shared_region_t` 里 `uuids[CUDA_DEVICE_MAX_COUNT]` 紧挨着 `limit[CUDA_DEVICE_MAX_COUNT]`,设备数超上限时会**越界写进显存限额数组**,也就是可能改写软隔离的配额值。现在超过上限时会截断并打 WARN。
  <details><summary>代码依据 src/multiprocess/multiprocess_memory_limit.c</summary>

  ```diff
   	CHECK_NVML_API(nvmlDeviceGetCount_v2(&nvmlDevicesCount));
  +	if (nvmlDevicesCount > CUDA_DEVICE_MAX_COUNT) {
  +		LOG_WARN("NVML device count %u exceeds CUDA_DEVICE_MAX_COUNT (%d); clamping",
  +		         nvmlDevicesCount, CUDA_DEVICE_MAX_COUNT);
  +		nvmlDevicesCount = CUDA_DEVICE_MAX_COUNT;
  +	}
   	region_info.shared_region->device_num=nvmlDevicesCount;
  ```
  </details>

- **`nvml_to_cuda_map` 的错误处理(#450)。** 改动前,NVML 调用出错时走 `CHECK_NVML_API`;函数返回类型是 unsigned,未命中时却 `return -1`。改动后,NVML 出错打 WARN 并返回显式哨兵值 `~0u`,循环上限也截到 `CUDA_DEVICE_MAX_COUNT`。这个函数被 utilization watcher 调用,所以影响的是算力限流(时分)那一侧的设备索引映射。
  <details><summary>代码依据 src/multiprocess/multiprocess_utilization_watcher.c</summary>

  ```diff
  -    CHECK_NVML_API(nvmlDeviceGetCount_v2(&devcount));
  ...
  -    return -1;
  +    nvmlReturn_t status = nvmlDeviceGetCount_v2(&devcount);
  +    if (status != NVML_SUCCESS) {
  +        LOG_WARN("NVML error in nvml_to_cuda_map: %d", status);
  +        return ~0u;
  +    }
  +    if (devcount > CUDA_DEVICE_MAX_COUNT) {
  +        devcount = CUDA_DEVICE_MAX_COUNT;
  +    }
  ...
  +    return ~0u;
  ```
  </details>

- **allocator 链表加锁(#449)。** 三处遍历或修改 `device_overallocated` 链表的地方此前都不持锁:
  - `check_memory_type` 完全不加锁,现在加了;
  - `remove_chunk` 原先在判断 `length==0` 之后才加锁,现在挪到判断之前;
  - `remove_chunk_only` 完全不加锁,现在包住整个遍历和 `LIST_REMOVE`。

  影响:多线程同时分配和释放显存时,链表可能被并发修改,进而导致显存记账错误甚至崩溃。
  <details><summary>代码依据 src/allocator/allocator.c</summary>

  ```diff
  +    pthread_mutex_lock(&mutex);
       if (a_list->length == 0) {
  +        pthread_mutex_unlock(&mutex);
           return -1;
       }
  ...
               rm_gpu_device_memory_usage(getpid(), t_dev, t_size, 2);
  +            pthread_mutex_unlock(&mutex);
               return 0;
  ```
  </details>

- **NULL 参数直通(#454,#444)。** `cuLaunchKernelEx(config=NULL)` 和 `cuMemCreate(prop/handle=NULL)` 原先会直接解引用 `config->hStream` 或 `prop->location.id`,现在改为跳过记账和限流,原样转给真实驱动,让驱动返回标准错误码;真实驱动里没有该入口时返回 `CUDA_ERROR_NOT_SUPPORTED`。另外 `_nvmlDeviceGetMemoryInfo(memory==NULL)` 的返回值从 `NVML_SUCCESS` 改为 `NVML_ERROR_INVALID_ARGUMENT`,与原生 NVML 语义对齐。
  <details><summary>代码依据 src/cuda/memory.c / src/nvml/hook.c</summary>

  ```diff
   CUresult cuLaunchKernelEx(const CUlaunchConfig *config, CUfunction f, void **kernelParams, void **extra) {
       ENSURE_RUNNING();
  +    if (config == NULL) {
  +        if (CUDA_FIND_ENTRY(cuda_library_entry, cuLaunchKernelEx) == NULL) {
  +            return CUDA_ERROR_NOT_SUPPORTED;
  +        }
  +        return CUDA_OVERRIDE_CALL(cuda_library_entry, cuLaunchKernelEx, config, f, kernelParams, extra);
  +    }
  ...
       if (memory == NULL) {
  -        return NVML_SUCCESS;
  +        return NVML_ERROR_INVALID_ARGUMENT;
       }
  ```
  </details>

- 四个新增测试文件(`test_cuda_null_args.c` 等)都是不需要 GPU 的 stub 测试,在 `test/CMakeLists.txt` 里各自单独链接被测的源文件。

### 后续发展方向 [AI]

- **HAMi-core 处在"硬化期"。** 连续几期没有新的 hook 类型,改动集中在边界检查、加锁、错误码对齐,并且每个修复都配了一个不需要 GPU 的回归测试。这说明软隔离内核的主要风险已经从"缺功能"转到"异常路径会破坏隔离":本期的越界写会改写 `limit[]`,链表竞争会让显存记账出错。证据只覆盖本期 5 个 PR 的 diff,没有逐个展开 PR 讨论,也不确定是否有 CVE 或 issue 背景。

## Project-HAMi/volcano-vgpu-device-plugin: 4781e41d -> 8c77cb34
- 比较: https://github.com/Project-HAMi/volcano-vgpu-device-plugin/compare/4781e41df9edac3c30e882a5183409601643c644...8c77cb345fbef6c6070d6d47aae543788533677e | ahead=1 | files=5 | Release: volcano-vgpu-device-plugin-1.13.0(未变)
- PR:https://github.com/Project-HAMi/volcano-vgpu-device-plugin/pull/278

### AI 总结重点(源码 diff 为据)

- **新增 `info.NvidiaVidmemCapacity(fs.FS)`。** 这个函数读取 cgroup v2 根目录的 `dmem.capacity`(内核 dmem 控制器),只解析 `nvidia/<PCI>/vidmem <bytes>` 形式的条目,返回 PCI 地址到显存字节数的 map。读取结果分三种:
  - 老内核没有这个文件:返回 nil 且不报错;
  - cgroup 根目录本身不可访问:报错;
  - 条目格式非法:报错。
  <details><summary>代码依据 pkg/info/dmem.go</summary>

  ```diff
  +func NvidiaVidmemCapacity(root fs.FS) (map[string]uint64, error) {
  +	data, err := fs.ReadFile(root, "dmem.capacity")
  +	if errors.Is(err, fs.ErrNotExist) {
  +		_, rootErr := fs.Stat(root, ".")
  +		return nil, rootErr
  +	}
  ...
  +		if len(parts) != 3 || parts[0] != "nvidia" || parts[2] != "vidmem" {
  +			continue
  +		}
  ```
  </details>

- **启动时只探测、只打日志。** `start()` 里先查 NVML 驱动版本,再从 `/host-cgroup` 读 dmem 区域,然后打一条 `"NVIDIA backend probe"` 日志,内容是 driverVersion、vidmemCapacityBytes、operatingMode。读取失败只打 Warning,不影响启动。为此 Helm chart 和静态 yml 都新增了只读 hostPath 挂载:`/sys/fs/cgroup` 挂到 `/host-cgroup`。
  <details><summary>代码依据 cmd/vgpu/main.go / deployments/helm/.../daemonset.yaml</summary>

  ```diff
  +	regions, probeErr := info.NvidiaVidmemCapacity(os.DirFS("/host-cgroup"))
  +	if probeErr != nil {
  +		klog.Warningf("Cannot read NVIDIA dmem regions from /host-cgroup: %v", probeErr)
  +	} else {
  +		klog.InfoS("NVIDIA backend probe", "driverVersion", driver, "vidmemCapacityBytes", regions, "operatingMode", config.Mode)
  +	}
  ...
  +      - name: host-cgroup
  +        hostPath:
  +          path: {{ .Values.hostPaths.sys }}/fs/cgroup
  +          type: Directory
  ```
  </details>

### 后续发展方向 [AI]

- **可能在为"内核 dmem cgroup 做显存限额"铺路。** 这会成为 HAMi-core 用户态 CUDA hook 之外的第二条显存隔离后端。依据:探测结果和 `operatingMode` 打在同一条日志里,命名也叫"backend probe"。**证据只覆盖探测加日志**:本期没有任何代码读取 `regions` 去设置限额、选择模式或上报节点注解,也没有写 `dmem.max`。这条路径需要较新的内核和 NVIDIA 驱动支持 dmem,后续要看是否出现写 `dmem.max` 的代码,或者新增一个 operatingMode。

## 本期无实质改动(折叠)

<details><summary>2 个仓零新提交</summary>

- `Project-HAMi/ascend-device-plugin`:HEAD 仍是 `9325759b`;Release `ascend-device-plugin-0.2.2` 未变。
- `Project-HAMi/HAMi-WebUI`:HEAD 仍是 `12c3e132`;Release `v1.3.0` 未变。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=e7f33bcd65b6f290f13f050dfa1f279590332bc3 branch=master release=v2.11.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=5c844a3165d450654ec423bd43d1fd05a24385f8 branch=main release=— scanned=2026-11-30 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=8c77cb345fbef6c6070d6d47aae543788533677e branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-11-30 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=12c3e132742aba49aa66603b45be2140e3186dc3 branch=main release=v1.3.0 scanned=2026-11-30 -->
