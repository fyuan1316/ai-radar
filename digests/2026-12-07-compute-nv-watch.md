# NVIDIA 算力栈 diff 雷达 2026-12-07

## 摘要
- **KAI-Scheduler 修正抢占/回收时弹性作业被跨节点误驱逐(#2823)**:`ByNodeScenario.VictimsTasksFromNodes` 原来会把"在该节点上有 pod 的作业"的**所有批次**都算作受害者，所以 NodeLocalGreedy 只为腾出一个节点，弹性作业却在所有节点上被驱逐。现在只取在目标节点上确实有 pod 的批次，并跳过已记录的受害者。另外，在 `solvePartialJob` 里新增 `addVictimsLeftStale`(只对 Preempt/Reclaim 生效):如果驱逐会让作业剩下的运行 pod 跌破 minAvailable 而变成 stale,就把这些剩余 pod 一并列为受害者，交给仿真和校验。这样所有 generator(包括 MultiNodeGang 的子场景)都共用这一个检查。
- KAI 同一天补了 4 篇插件文档(gpupack/gpuspread/nodeplacement/taskorder),把分数公式写清楚了:gpupack/gpuspread 按显存占比给分数卡排序，两者的分数相加恒为 1,同时开启会互相抵消。gpu-operator 只把 validator 基础镜像 distroless/cc 从 v4.2.4 升到 v4.2.5(#3318)。
- 其余 7 仓(toolkit、driver-container、device-plugin、dra-driver、dcgm-exporter、DCGM、mig-parted)都没有新提交。没有仓改到 CRD,`clusterpolicy_types.go` 未变。

## 当日重要改变
五类官方信号都没有命中:
- `[API/CRD变更]`:本期两个有改动的仓都没有改到 `_types.go`/`config/crd`/`/crds/`/`apis/`。
- `[版本跨档]`:9 个仓的 Release 都和上期相同。KAI 的 releases 列表最大 semver 仍是 v0.19.1(已拉列表核对，前 10 个 tag 都 ≤ v0.19.1)。
- `[弃用/移除]`、`[架构方向]`、`[新能力]`:没有命中。KAI 新增的是 `docs/plugins/*.md` 用户文档，不在 `docs/proposals`/`design` 下。

需要知道的行为变更(不属于官方信号，单独列出):
- kai-scheduler/KAI-Scheduler [行为变更·抢占/回收] 弹性作业在 preempt/reclaim 中不再因为腾一个节点而在所有节点上被驱逐;同时，驱逐后作业会跌破 minAvailable 的，其剩余 pod 会被一并计为受害者(不再留下 stale 的半截作业)。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2823

## kai-scheduler/KAI-Scheduler: 80fdef63 -> f02caaa0
- 比较: 80fdef6373cedf3cec052b2942b8da82bce576db -> f02caaa0 | ahead=3 | files=13 | Release: v0.19.1
- https://github.com/kai-scheduler/KAI-Scheduler/compare/80fdef6373cedf3cec052b2942b8da82bce576db...f02caaa0633bc131e2fa603c17c6a028fc2b13cb
- 全量提交标题已核对(compare API,3 个提交):#2823 https://github.com/kai-scheduler/KAI-Scheduler/pull/2823 (代码);#2733 https://github.com/kai-scheduler/KAI-Scheduler/pull/2733 、#2710 https://github.com/kai-scheduler/KAI-Scheduler/pull/2710 (只有文档)。
- #2823 接手了 #2499(保留原作者的首个提交),修复 issue #2427 和 #2299。changelog fragment 的说法("NodeLocalGreedy no longer evicts an elastic job's pods on other nodes when freeing one node")已经和下面的 patch 核对过，属实。注意：标题说"not in NodeLocalGreedy",本期 compare **没有改动** `pkg/scheduler/plugins/nodelocalgreedy/`,修复放在了 solver 公共层。

### AI 总结重点(源码 diff 为据)
- **`ByNodeScenario.VictimsTasksFromNodes` 的受害者范围从"整个作业"收窄为"目标节点上的批次"**:原来对 `potentialVictimsJobsFromNodes` 返回的每个作业，把它在 `victimsJobsTaskGroups` 里的**所有批次**展开成受害者。现在加了两道过滤:`hasTaskOnNodes(batch, nodeNames)`,批次里至少要有一个 pod 在目标节点上;`slices.Contains(bns.recordedVictimsRepresentatives, batch)`,已记录的受害者不再重复返回。
  <details><summary>代码依据 pkg/scheduler/actions/common/solvers/scenario/by_node_scenario.go</summary>

  ```diff
  -	victimsJobs := bns.potentialVictimsJobsFromNodes(nodeNames)
  -
  -	for _, jobID := range victimsJobs {
  -		for _, jobTaskGroup := range bns.victimsJobsTaskGroups[jobID] {
  -			tasks = append(tasks, maps.Values(jobTaskGroup.GetAllPodsMap())...)
  +	for _, jobID := range bns.potentialVictimsJobsFromNodes(nodeNames) {
  +		for _, batch := range bns.victimsJobsTaskGroups[jobID] {
  +			if !hasTaskOnNodes(batch, nodeNames) || slices.Contains(bns.recordedVictimsRepresentatives, batch) {
  +				continue
  +			}
  +			for _, task := range batch.GetAllPodsMap() {
  +				tasks = append(tasks, task)
  +			}
  ```
  </details>
- **新增 `solvers/stale_victims.go`,在 solver 层补"会变 stale 就整作业驱逐"的检查**:`jobsThatMayGoStale` 按 PodSet(有 SubGroup 时按 SubGroup)统计将被驱逐的活跃 pod 数。只有当 `GetNumActiveUsedTasks() - 驱逐数 == MinAvailable - 1`(刚好跌破下限)时，才把作业列为候选，所以只放弃多余 pod 的弹性作业只需计数，不必 clone。`runningPodsLeftStale` 对候选作业用 `CloneWithTasks(kept).IsStale()` 判断剩下的 pod 是否 stale,如果是，就把剩下的 `IsActiveAllocatedStatus` pod 返回;作业本来就 stale 时直接跳过。
  <details><summary>代码依据 pkg/scheduler/actions/common/solvers/stale_victims.go</summary>

  ```diff
  +func addVictimsLeftStale(session *framework.Session, sn *scenario.ByNodeScenario) {
  +	for _, job := range jobsThatMayGoStale(session, sn) {
  +		if left := runningPodsLeftStale(job, sn); len(left) > 0 {
  +			sn.AddPotentialVictimsTasks(left)
  +		}
  +	}
  +}
  ...
  +			if podSet.GetNumActiveUsedTasks()-*n == int(podSet.GetMinAvailable())-1 &&
  +				!slices.Contains(mayGoStale, job) {
  +				mayGoStale = append(mayGoStale, job)
  ...
  +	if len(left) == 0 || !job.CloneWithTasks(kept).IsStale() {
  +		return nil
  +	}
  +	return left
  ```
  </details>
- **挂载点在 `JobSolver.solvePartialJob`,只对 Preempt/Reclaim 生效，并且在计算场景指纹之前执行**:每个 generator 给出场景后，先扩充受害者，再算 fingerprint。这样两个场景扩充后如果受害者集合相同，只会仿真一次。consolidation 不走这条路径(按 PR 描述，原因是 consolidation 是迁移受害者，不会让作业 stale)。
  <details><summary>代码依据 pkg/scheduler/actions/common/solvers/job_solver.go</summary>

  ```diff
   		if scenarioToSolve == nil {
   			break
   		}
  +		if s.actionType == framework.Preempt || s.actionType == framework.Reclaim {
  +			addVictimsLeftStale(ssn, scenarioToSolve)
  +		}
   		generatorName := portfolio.CurrentGeneratorName()
  ```
  </details>
- **测试锁定的语义**:`by_node_scenario_gang_test.go` 覆盖了 4 种情况:核心 pod 被驱逐时，余下的多余 pod 仍满足 min 就不连带驱逐;可选 SubGroup(`MinSubGroup=0`)只在本节点驱逐;已记录的多余 pod 不再重复返回;已记录在本节点的 pod 不再返回。`reclaim_node_local_elastic_test.go` 用 4×2、16×4 GPU 两种规模验证：在单个 minAvailable=1 的弹性 PodGroup 占满所有节点时，回收只驱逐一个节点上的 `reclaimerGPUs` 个 pod(preempt 有对应的测试)。
  <details><summary>代码依据 pkg/scheduler/actions/common/solvers/scenario/by_node_scenario_gang_test.go</summary>

  ```diff
  +	bns.AddPotentialVictimsTasks([]*pod_info.PodInfo{surplusNode2})
  +	bns.AddPotentialVictimsTasks([]*pod_info.PodInfo{coreNode1})
  +
  +	got := victimNames(bns.VictimsTasksFromNodes([]string{"node1"}))
  +	want := map[string]bool{"core-node1": true}
  ```
  </details>
- **文档(#2733/#2710,不涉及代码)**:新增 `docs/plugins/{gpupack,gpuspread,nodeplacement,taskorder}.md`。要点：分数卡插件只作用于分数 GPU 请求，分数是"已用显存 / 单卡显存"(gpupack)或 1 减去它(gpuspread),候选卡要求计算共享模式(`time-slicing`/`sm-sharing`)一致;两个插件同时开启时分数和恒为 1、互相抵消。nodeplacement 的 binpack 分数范围是 0–9,spread 是 0–1,所以 spread 在总分里权重更小;任何不是 `spread` 的值(包括拼错)都按 binpack 处理。taskorder 按 `kai.scheduler/task-priority` 标签决定同一 PodGroup 内的放置顺序，优先级排在 kubeflow/ray 插件之后。这些是对现有行为的说明，本期没有对应代码改动。

### 后续发展方向 [AI]
- **抢占/回收正在从"按 generator 各自处理"收敛到"solver 统一处理 gang/弹性语义"**:stale 判定放在 solver 公共层，所有 generator 都共享，包括原来没有 stale 检查的 MultiNodeGang 子场景;而且是按 PodSet/SubGroup 粒度计数。由此推断，后续层级 SubGroup(`MinSubGroup`)的抢占语义会继续在这一层细化。证据只覆盖 solvers/scenario 两处，未见 nodelocalgreedy 插件本身或 portfolio 预算的改动。
- **文档补齐在为 SchedulingShard `placementStrategy` 配置面做铺垫**:4 篇文档都以 `placementStrategy.gpu/cpu` 加插件开关为入口，说明这是对外推荐的调优接口。本期没有 CRD 变更，只是文档化。

### 对我们产品的启示
- 如果我们的调度器支持弹性作业(minAvailable < replicas)参与抢占，要检查是否也存在"为腾一个节点而跨节点驱逐整个作业"的问题，以及"驱逐后作业残留在 minAvailable 以下"的问题。KAI 的做法是在仿真前统一扩充受害者集合，可以直接参考它的测试用例来构造回归测试。
- KAI 公开的 gpupack/gpuspread 分数公式是"只看显存，不看算力"。我们做分数卡调度时，可以把"同时考虑算力占用"作为差异点，但也要像它一样说明两种策略不能同时开启。

## NVIDIA/gpu-operator: 62dec25c -> 12847663
- 比较: 62dec25cbffa2db8e1b321509f364c589a812a0b -> 12847663 | ahead=2 | files=1 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/pull/3318

### AI 总结重点(源码 diff 为据)
- 只有 renovate 升级：`docker/Dockerfile` 中 CUDA vectorAdd 验证镜像的基础镜像从 `nvcr.io/nvidia/distroless/cc:v4.2.4` 升到 `v4.2.5`(digest 同时更新)。没有改动 operator 逻辑、manifests 或 CRD。
  <details><summary>代码依据 docker/Dockerfile</summary>

  ```diff
  -FROM nvcr.io/nvidia/distroless/cc:v4.2.4@sha256:412e2eb227dc116fffd5a95c32422f88bb1b8d4c9cfaa2255d40205ba00ce29f
  +FROM nvcr.io/nvidia/distroless/cc:v4.2.5@sha256:ce73a4ae623893cfb952f52e2348041c6d788541aa9ae2d0de4bc6d81143aeed
  ```
  </details>

### 后续发展方向 [AI]
- 无。只是例行的依赖升级，看不出能力方向。

## 本期无实质改动(折叠)
- NVIDIA/nvidia-container-toolkit:00348b56 无新提交(Release v1.20.2)
- NVIDIA/gpu-driver-container:86e09d34 无新提交
- NVIDIA/k8s-device-plugin:df9a2c90 无新提交(Release v0.20.2)
- kubernetes-sigs/dra-driver-nvidia-gpu:12fc5077 无新提交(Release v0.5.1)
- NVIDIA/dcgm-exporter:517dd340 无新提交(Release 4.10.0)
- NVIDIA/DCGM:6ef20c75 无新提交
- NVIDIA/mig-parted:89e02642 无新提交(Release v0.15.2)

## 扫描锚点(机器可读，勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=128476631c76afdabe42c49664f8fc7aae158ab8 branch=main release=v26.7.3 scanned=2026-12-07 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=00348b56c9b18481a9225ad0ee2fd6303eac2b79 branch=main release=v1.20.2 scanned=2026-12-07 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=86e09d3497b78790c94799f3b78e74c93504557b branch=main release=— scanned=2026-12-07 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=df9a2c9002ab4342e0a192f01ba58843df973d90 branch=main release=v0.20.2 scanned=2026-12-07 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=12fc507721d399a1fbcc922cb05f7abc6afca32a branch=main release=v0.5.1 scanned=2026-12-07 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-07 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=89e02642f8c47c4c831bb764dafaa9b64b1f2307 branch=main release=v0.15.2 scanned=2026-12-07 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=f02caaa0633bc131e2fa603c17c6a028fc2b13cb branch=main release=v0.19.1 scanned=2026-12-07 -->
