# HAMi diff 雷达 2026-12-02

## 摘要

- **HAMi 调度器的抢占(extender `Preempt`)第一次有了指标和 Pod 事件(#3585)**:新增 `hami_scheduler_preemptions_total` / `hami_scheduler_preemption_failures_total`(按 `failure_reason` 分 `no_fit`/`lookup`/`internal`)/ `hami_scheduler_preemption_duration_seconds` 三个指标,以及 `PreemptionFailed`(Warning)/`PreemptionVictimsAdded`(Normal)两个事件原因。昨天 #3527 加的“PDB 缓存未同步就拒绝抢占”,现在会以 `internal` 失败计数并在 Pod 上打出带 RBAC 提示的 Warning 事件,可以排查了。
- **v2.11.1 发布(补丁版,未跨档)**:它来自 release 分支,不是 master 的快照。相对 v2.11.0 只做了两件事:回合 Hygon `resourcePrefix`(#3375);把 libvgpu 子模块推到 `3909484`,也就是 HAMi-core 当前 HEAD,包含昨天报的 #426 module 显存记账。**也就是说 #426 已经进了正式发版镜像**。master 侧也同步做了这次 bump(#3592)。
- **HAMi 设备层收敛**:NVIDIA/Cambricon/AMD 三家各自复制的 `fitQuota` 合并成 `device.FitPodQuota` / `device.PodQuotaUsage`(#3597,行为保持);AWS Neuron 的 `CheckHealth` 原来恒返回 `(true,true)`,现在改为读 allocatable 判健康、用指纹决定是否重新注册(#3569)。HAMi-core、volcano-vgpu 只有 CI 改动;ascend-device-plugin 和 WebUI 没有新提交。

## 当日重要改变

严格信号表本期**未命中**:5 个仓的 API/CRD 探测都是 0 命中;没有新增顶层 package 或 proposal;提交标题里没有 deprecate/remove/drop;HAMi 从 v2.11.0 到 v2.11.1 只是 patch,不算跨档。下面两条按旧例用非严格口径列出:

- Project-HAMi/HAMi [可观测性/抢占] `Preempt` 改成具名返回 `err`,并用 `defer recordPreemption` 保证每个请求恰好记录一次。新增 3 个 Prometheus 指标和 2 个事件原因。证据:`pkg/scheduler/preempt.go`、`pkg/metrics/scheduler.go`、`pkg/scheduler/event.go` — https://github.com/Project-HAMi/HAMi/pull/3585
- Project-HAMi/HAMi [发版内容] v2.11.1 = v2.11.0 + Hygon `resourcePrefix` 回合 + libvgpu `d464701→3909484`。这个 libvgpu 区间共 26 个提交,含 HAMi-core #426 module 显存记账,以及 #444/#449/#450/#452/#454 等 NULL/越界/加锁修复。chart 的 `devices.hygon` 删除了 `resourceCountName/resourceMemoryName/resourceCoreName` 三个默认值,改为 `resourcePrefix: "hcu"` 推导。证据:`libvgpu`、`charts/hami/values.yaml`、`pkg/device/hygon/device.go` — https://github.com/Project-HAMi/HAMi/compare/v2.11.0...v2.11.1 、https://github.com/Project-HAMi/HAMi/releases/tag/v2.11.1

## Project-HAMi/HAMi: 132d6d22 -> 52e5272d

- 比较: https://github.com/Project-HAMi/HAMi/compare/132d6d2216f0d87effea7834b981eff576eaad42...52e5272d60dcc8abcb982341169f13eae94fd2f3 | ahead=7 | files=19 | Release: v2.11.1(上期 v2.11.0,patch 级)
- 实质提交:
  - #3585 https://github.com/Project-HAMi/HAMi/commit/e3648c9953ef5b495c57c89b9c89a2ade5b0c43b
  - #3569 https://github.com/Project-HAMi/HAMi/commit/be809363777520281997d67f3eb074cb946af3ab
  - #3597 https://github.com/Project-HAMi/HAMi/commit/52e5272d60dcc8abcb982341169f13eae94fd2f3
  - #3593(govulncheck CI)https://github.com/Project-HAMi/HAMi/commit/bdaefce8db0edcc612ed019b40993b9d843184a4
- 被 helper 过滤、用 compare API 全量核对出来的 bump 提交:
  - libvgpu `d464701→3909484`(#3592)https://github.com/Project-HAMi/HAMi/commit/3347bc83dc38e0e243e267b4a6760452937b9dd5
  - k8s.io/* `v0.37.2→v0.37.3`(#3589)
  - go-safecast `v2.0.1→v2.1.0`(#3590)
- 说明:helper 节选把 `preempt.go` 和 `metrics/scheduler.go` 截在第 80 行。下文中的 `recordPreemption`、`ObservePreemption*` 两个方法,以及 `nominatedReservations` 的日志,都来自 compare API 补拉的全量 patch。`deviceTypeForRequests` 不在本次 diff 内,是从 HEAD 的 `pkg/scheduler/scheduler.go` 读到的已有函数。v2.11.1 的内容来自 `compare/v2.11.0...v2.11.1`;release notes 正文为空。

### AI 总结重点(源码 diff 为据)

- **`Preempt` 用 `preemptionOutcome` 记录结果,`defer` 统一出口。**
  - 签名改成 `(_ *ExtenderPreemptionResult, err error)`。入口初始化 `outcome{deviceType:"unknown", failure:FailureReasonInternal}`。
  - `authoritativePod` 失败时把 `failure` 改成 `Lookup`。查到 live pod 后才填 `outcome.pod`,所以 UID 不符或没带 pod 的请求不会产生事件。
  - 节点循环里分别累计 `leftOut`(连低优 Pod 全清也放不下)、`extended`(追加了受害者的节点数)、`added`(追加的受害者总数)。

  `recordPreemption` 分三支:
  - `err != nil`:计 `preemption_failures{failure_reason=outcome.failure}`,并打 Warning `PreemptionFailed`,消息就是 err 原文。
  - 所有候选节点都被 `leftOut`:计 `no_fit` 失败,Warning 消息为 “devices fit on none of the N candidate node(s)…”。
  - 其他情况:计成功;如果 `added>0`,再打 Normal `PreemptionVictimsAdded`。

  每个请求都会写入耗时直方图,桶上限 30s,对齐 extender 默认 HTTP 超时。
  <details><summary>代码依据 pkg/scheduler/preempt.go</summary>

  ```diff
  -func (s *Scheduler) Preempt(args extenderv1.ExtenderPreemptionArgs) (*extenderv1.ExtenderPreemptionResult, error) {
  +func (s *Scheduler) Preempt(args extenderv1.ExtenderPreemptionArgs) (_ *extenderv1.ExtenderPreemptionResult, err error) {
  +	start := time.Now()
  +	outcome := preemptionOutcome{deviceType: "unknown", failure: metrics.FailureReasonInternal}
  +	// However Preempt returns, the request is recorded once.
  +	defer func() { s.recordPreemption(start, outcome, err) }()
  ...
  +		outcome.failure = metrics.FailureReasonLookup
  ...
  +func (s *Scheduler) recordPreemption(start time.Time, outcome preemptionOutcome, err error) {
  +	s.GetAllocationMetrics().ObservePreemptionDuration(outcome.deviceType, time.Since(start).Seconds())
  +	switch {
  +	case err != nil:
  +		s.GetAllocationMetrics().ObservePreemptionFailure(outcome.deviceType, outcome.failure)
  +		s.recordPreemptionResultEvent(outcome.pod, "", err)
  +	case outcome.candidates > 0 && outcome.leftOut == outcome.candidates:
  +		s.GetAllocationMetrics().ObservePreemptionFailure(outcome.deviceType, metrics.FailureReasonNoFit)
  +		s.recordPreemptionResultEvent(outcome.pod, "", fmt.Errorf(
  +			"devices fit on none of the %d candidate node(s), even without lower priority pods", outcome.candidates))
  +	default:
  +		s.GetAllocationMetrics().ObservePreemption(outcome.deviceType)
  +		if outcome.added > 0 {
  ```
  </details>

- **成功计数的口径会虚高,做看板要注意。**
  - Pod 根本没申请 HAMi 设备时,`hasDeviceRequest` 为 false,直接原样返回候选,`err=nil`。这种请求落入 `default` 分支,记为 `preemptions_total{device_type="unknown",failure_reason="none"}` +1。
  - 候选节点数为 0 时同样记为成功。
  - 设备请求非法(`device.Resourcereqs` 报错)时没有改写 `failure`,会被记成 `internal`。

  也就是说,`preemptions_total` 不等于“HAMi 设备抢占成功次数”。新增测试用例对这三种情况都有断言。
  <details><summary>代码依据 pkg/scheduler/preempt_metrics_test.go</summary>

  ```diff
  +			name: "the pod asks for no HAMi device",
  +			...
  +			wantType: "unknown",
  +		},
  +		{
  +			name: "the PodDisruptionBudgets cannot be read",
  +			...
  +			wantErr:    "not synced",
  +			wantType:   "NVIDIA",
  +			wantReason: "internal",
  +			wantEvents: []string{"Warning PreemptionFailed the PodDisruptionBudget cache is not synced, check the RBAC of the scheduler for poddisruptionbudgets"},
  ```
  </details>

- **抢占指标与分配指标共用同一套标签契约,并在启动时预置为 0。** `SchedulerOutcomeMetrics` 新增 `preemptions`、`preemptionFailures`、`preemptionDuration` 三个字段,`phase` 固定为 `"preempt"`。`InitDeviceType` 会对每种 deviceType 预先 `.Add(0)` 成功计数和 3 个失败原因,看板上不会出现“无数据”。`nominatedReservations` 丢弃超时的抢占计划时,新增一条 Info 日志。
  <details><summary>代码依据 pkg/metrics/scheduler.go</summary>

  ```diff
  +// preemptionDurationBuckets stop at the default extender HTTP timeout (30s).
  +var preemptionDurationBuckets = []float64{0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1, 2.5, 5, 10, 30}
  +var preemptionFailureReasons = []SchedulerFailureReason{FailureReasonNoFit, FailureReasonLookup, FailureReasonInternal}
  +		preemptions:        newSchedulerCounter("hami_scheduler_preemptions_total", "Successful HAMi preemption requests."),
  +		preemptionFailures: newSchedulerCounter("hami_scheduler_preemption_failures_total", "HAMi preemption request failures."),
  +			Name:    "hami_scheduler_preemption_duration_seconds",
  +	m.preemptions.With(m.labels(preemptPhase, deviceType, FailureReasonNone)).Add(0)
  +	for _, reason := range preemptionFailureReasons {
  +		m.preemptionFailures.With(m.labels(preemptPhase, deviceType, reason)).Add(0)
  +	}
  ```
  </details>

- **配额核算从三份拷贝收敛为 `device` 包的一个函数(#3597,行为保持)。**
  - `pkg/device/quota.go` 的 `FitPodQuota` 拆成两步:先由 `PodQuotaUsage` 返回 `(mem, core)`,再调用 `FitQuotaForPod`。
  - NVIDIA、Cambricon 删掉各自约 30 行的 `fitQuota`,构造 `ContainerDevice` 候选后直接调用 `device.FitPodQuota`。NVIDIA 的 `fitQuotaForDevices` 去掉了没用到的 `ns` 参数。
  - AMD 保留自己的 `fitQuota`,因为它只核算显存:core 字段存的是 CU 位掩码,不能按数值累加。现在它改用 `PodQuotaUsage` 取 mem,丢弃 core。
  <details><summary>代码依据 pkg/device/quota.go / pkg/device/amd/device.go</summary>

  ```diff
   func FitPodQuota(pod *corev1.Pod, allocated *PodDevices, devType string, tentative ContainerDevices, candidates ...ContainerDevice) bool {
  +	mem, core := PodQuotaUsage(pod, allocated, devType, tentative, candidates...)
  +	return GetLocalCache().FitQuotaForPod(pod, mem, core, devType)
  +}
  +func PodQuotaUsage(pod *corev1.Pod, allocated *PodDevices, devType string, tentative ContainerDevices, candidates ...ContainerDevice) (mem, core int64) {
  ...
  -	return GetLocalCache().FitQuotaForPod(pod, mem, core, devType)
  +	return mem, core
  ---- amd/device.go
  -func fitQuota(pod *corev1.Pod, tmpDevs map[string]device.ContainerDevices, allocated *device.PodDevices, ns, devUUID string, memreq int64) bool {
  +func fitQuota(pod *corev1.Pod, allocated *device.PodDevices, tentative device.ContainerDevices, candidate device.ContainerDevice) bool {
  +	mem, _ := device.PodQuotaUsage(pod, allocated, AMDDevice, tentative, candidate)
  +	return device.GetLocalCache().FitQuotaForPod(pod, mem, 0, AMDDevice)
  ```
  </details>

- **AWS Neuron 的 `CheckHealth` 从空实现改为真实判定(#3569)。** 旧实现恒返回 `(healthy=true, needUpdate=true)`。新实现:
  - `node==nil` 时返回 `(false,false)`。
  - 取 allocatable 中 neuron 数和 neuroncore 数的较小值作为 `usable`,任一项降到 0 即判为不健康;部分下降仍可调度。
  - 用 capacity 两项加 `node.kubernetes.io/instance-type` 标签拼成指纹,交给已有的 `device.AllocatableHealth` 判断是否需要重新注册。

  因为 `graphSelect` 依赖 instance-type,指纹也纳入了这个标签。
  <details><summary>代码依据 pkg/device/awsneuron/device.go</summary>

  ```diff
   func (dev *AWSNeuronDevices) CheckHealth(devType string, n *corev1.Node) (bool, bool) {
  -	return true, true
  +	if n == nil {
  +		return false, false
  +	}
  +	usable := min(count, coreAlloc.Value())
  +	fingerprint := fmt.Sprintf("%d/%d/%s", countCap.Value(), coreCap.Value(), n.Labels["node.kubernetes.io/instance-type"])
  +	return device.AllocatableHealth(devType, n.Name, usable, count, fingerprint)
  ```
  </details>

- **v2.11.1 发版内容(来自 release 分支 compare)。**
  - Hygon 后端把 `HandshakeAnnos`/`RegisterAnnos`/`HCUInUse`/`HCUNoUse` 从 const 改为 var,由新增的 `HygonConfig.ResourcePrefix` 经 `Apply()` 推导;只接受 `^[a-z0-9]+$` 且包含 `cu` 的值。
  - 新增 `device.PodDeviceAnnoAliases`,保证前缀切换后,按旧 hcu/dcu 注解调度的存量 Pod 仍能被计入。
  - chart 删除 `devices.hygon.resource*Name` 三个默认值。前缀不是 hcu 时,即使显式设成旧的 `hygon.com/hcu*` 默认名也会被忽略。

  这部分 master 在 11-18 已经报过(#3375),本期只是确认它进了 v2.11.1。
  <details><summary>代码依据 charts/hami/values.yaml / pkg/device/hygon/device.go(v2.11.0...v2.11.1)</summary>

  ```diff
  -    resourceCountName: "hygon.com/hcunum"
  -    resourceMemoryName: "hygon.com/hcumem"
  -    resourceCoreName: "hygon.com/hcucores"
  +    resourcePrefix: "hcu"
  ---- hygon/device.go
   type HygonConfig struct {
  +	ResourcePrefix     string `yaml:"resourcePrefix,omitempty"`
  +	// Prefixes already applied in this process, plus the historical hcu and dcu
  +	// keys, stay readable after resourcePrefix changes.
  +	seenHygonRequestKeys   []string
  ---- libvgpu
  -Subproject commit d4647013f3c0c451274a0dec7ad0af8646ad604c
  +Subproject commit 39094848e371a0e4bae7a75a43e3597be918f871
  ```
  </details>

### 后续发展方向 [AI]

- **抢占链路在补齐“可运维性”。** 时间线是:11-30 做拓扑放置,12-01 做 PDB 感知(#3527),今天补上指标和事件(#3585)。HAMi 的 extender 抢占正在从“能用”走向“可观测、可排障”。`failure_reason` 已经把 PDB 未同步和 lookup 失败分开,下一步大概率是给抢占计划超时(`preemptionPlanTimeout`,目前只有日志)补指标。证据只覆盖 `preempt.go`/`metrics`/`event.go` 的 diff,没有看到对应的 Grafana 面板或告警规则。
- **设备后端在做公共层下沉。** `FitPodQuota`/`PodQuotaUsage`(配额)和 `AllocatableHealth`(健康判定)正在成为各厂商后端共用的件。本期 NVIDIA/Cambricon/AMD 已经收敛到配额公共函数,Neuron 接入了健康公共函数。证据只覆盖这 4 个后端;Hygon、Ascend、Enflame 等后端的 `fitQuota`/`CheckHealth` 是否也会迁移,本期 diff 看不到。
- **软隔离内核随发版下沉。** v2.11.1 让 HAMi-core 的 module 显存记账(属于软切分 hook 路径,不是 DRA)进入正式镜像。补丁版就吞入一个大行为变更(cuModuleLoad 超额会返回 OOM),说明社区把 #426 当作缺陷修复而非新特性。证据只覆盖子模块 sha 和 compare 提交列表,没有在发版说明里看到明示,release notes 正文为空。

## 本期无实质改动(折叠)

- Project-HAMi/HAMi-core `8dfdc4a8 -> 39094848`:只有 `ci: group codeql-action updates in dependabot (#459)`,改 `.github/dependabot.yml`。https://github.com/Project-HAMi/HAMi-core/compare/8dfdc4a8d968d1b08ade062e8b836b8f2138b3df...39094848e371a0e4bae7a75a43e3597be918f871
- Project-HAMi/volcano-vgpu-device-plugin `8c77cb34 -> 6282cc15`:5 个提交全是 CI 或依赖改动,包括 govulncheck、dependabot 分组、codeql-action 4.39.5、cosign-installer 4.1.4、k8s.io 模块 bump(go.mod +4/-4)。Release 仍为 1.13.0。https://github.com/Project-HAMi/volcano-vgpu-device-plugin/compare/8c77cb345fbef6c6070d6d47aae543788533677e...6282cc15c2e3cebb5b58ff21b49e46f7b6728d4b
- Project-HAMi/ascend-device-plugin `9325759b`:无新提交,Release 为 ascend-device-plugin-0.2.2。
- Project-HAMi/HAMi-WebUI `bf6efda9`:无新提交,Release 为 v1.3.0。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=52e5272d60dcc8abcb982341169f13eae94fd2f3 branch=master release=v2.11.1 scanned=2026-12-02 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=39094848e371a0e4bae7a75a43e3597be918f871 branch=main release=— scanned=2026-12-02 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=6282cc15c2e3cebb5b58ff21b49e46f7b6728d4b branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-02 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=bf6efda9d32f5c655894a69de979a6857a862b0a branch=main release=v1.3.0 scanned=2026-12-02 -->
