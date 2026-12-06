# 昇腾算力栈 diff 雷达 2026-12-07

## 摘要
- 本期只有 mind-cluster 的 `ascend-clusterops-agent`(运维 Agent)有实质改动，共 2 个 MR;其余 11 个 openFuyao 仓全部 EMPTY。
- **同名任务跨 namespace 并发诊断不再互相串扰**(!5508):
  - agent-core `JobTracker` 原来只按任务名建键，现在改成按 `(namespace, name)` 元组建键;
  - node-collector 的 `TriggerCollect` 去重键原来是 `(node, job)`,现在是 `(node, ns, job)`。
  - 修复前，第二个 namespace 的同名任务会被当成 `"duplicate job"` 拒绝采集，两边的期望节点集合和采集结果也会互相覆盖。
- **`task_status` 补齐 Volcano Job 的 phase 映射**(!5510):
  - `Restarting / Aborting / Completing / Terminating / Terminated` 这 5 个相位原来返回 `unknown`(结果包 `partial`),现在分别归一为 running / running / completed / failed / failed;
  - 删除不存在的 `Enqueued`;
  - 遇到映射表以外的 phase 时打 `SOURCE_INVALID` 日志，用来发现上游新增的相位。

## 当日重要改变
- mind-cluster [行为变更] clusterops-agent 的诊断隔离粒度从"任务名"细化到"namespace + 任务名":`JobTracker.register/complete/get/wait` 新增 `namespace` 参数，node-collector 去重键改为三元组。https://gitcode.com/Ascend/mind-cluster/commit/fdceff64d0a70060ad339bc48af18630cac0ec88
- mind-cluster [行为变更] clusterops-agent 对外工具 `task_status` 的 VCJob 状态输出变了:`Terminated` 等 5 个相位从 `unknown`/`partial` 改为明确状态，`Enqueued` 从映射表删除。https://gitcode.com/Ascend/mind-cluster/commit/d1431cb8c5b02249f03cbb38456fb114579dcb4a

## mind-cluster: dc6a0083 -> b3852d19
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/dc6a008340468df90f434c8e07fc78f74b3c8ded...b3852d196020ec089993532790c869b2226c26bb | tag: v26.3.0-beta.2 | commits=4 | files=9 | truncated=false
- 4 个提交:2 个 merge(!5508 / !5510),2 个实质提交，都在 `component/ascend-clusterops-agent`。
- PATHPREFIX 内有 8 个文件。全量 compare 另有 1 个顶层 `tests/st` 下的新增预冒烟用例，已一并读完。
- 读取方式：拉了 compare 全量 JSON 逐文件读 patch;`upload.py` 中 `ns` 的来源回 HEAD 文件核对;动机部分取自两个 MR 的正文。

### AI 总结重点(源码 diff 为据)

- **JobTracker 改为按 `(namespace, name)` 元组建键，所有方法签名都加了 namespace。**
  - `_jobs` 的类型从 `dict[str, ...]` 改为 `dict[tuple[str, str], ...]`,新增 `_key(namespace, name)` 静态方法;
  - `register / complete / get / wait` 四个方法都改成 `(namespace, name, ...)`。
  - 旧行为下，两个 namespace 的同名任务并发诊断时，后一次 `register` 会覆盖前一次的 `expected` 节点集合，再由 `complete` 往同一个 `results` 字典里写结果，结果因此串扰。
  - 注意：MR !5508 正文写的是以 `"{namespace}-{name}"` 字符串建键，**实际代码用的是元组**。元组不会出现 `ns="a-b",name="c"` 与 `ns="a",name="b-c"` 撞键的问题，以代码为准。
  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/jobs.py</summary>

  ```diff
  -        self._jobs: dict[str, dict[str, Any]] = {}
  +        self._jobs: dict[tuple[str, str], dict[str, Any]] = {}
   
  -    def register(self, job: str, nodes: list[str]) -> None:
  +    @staticmethod
  +    def _key(namespace: str, name: str) -> tuple[str, str]:
  +        return namespace, name
  +
  +    def register(self, namespace: str, name: str, nodes: list[str]) -> None:
           with self._cv:
  -            self._jobs[job] = {"expected": {n for n in nodes if n}, "results": {}}
  +            self._jobs[self._key(namespace, name)] = {"expected": {n for n in nodes if n}, "results": {}}
  @@
  -    def wait(self, job: str, timeout: float) -> dict[str, dict]:
  +    def wait(self, namespace: str, name: str, timeout: float) -> dict[str, dict]:
  ```
  </details>

- **namespace 沿调用链透传：从诊断入口一路传到上传回收。**
  - `diagnosis.dispatch_collect(job, pods, namespace="default")` 新增参数，`diagnose()` 调用时把自己的 `namespace` 传进去;超时补位(节点未上传时)的 `tracker.complete` 调用也带上 namespace。
  - `upload.UploaderServicer.UploadResult` 在失败和成功两条回收路径上都把 `ns` 作为第一个参数传给 `tracker.complete`。`ns` 不是本次新增的：它来自已有的 `ns = first.namespace or "default"`(HEAD 第 103 行),此前只用在 `is_diag_active(first.job, ns)` 的准入校验上，**准入已经按 namespace 校验，聚合却没有区分**,本次把两者对齐了。
  <details><summary>代码依据 agent-core/tools/diagnosis.py + agent-core/upload.py</summary>

  ```diff
  -def dispatch_collect(job: str, pods: list[dict]) -> list[dict]:
  +def dispatch_collect(job: str, pods: list[dict], namespace: str = "default") -> list[dict]:
  @@
  -    tracker.register(job, nodes)
  +    tracker.register(namespace, job, nodes)
  @@
  -    results = tracker.wait(job, timeout=max(0.0, deadline - time.monotonic()))
  +    results = tracker.wait(namespace, job, timeout=max(0.0, deadline - time.monotonic()))
  @@ def diagnose(job: str, namespace: str = "default") -> dict:
  -    collected = dispatch_collect(job, pods)
  +    collected = dispatch_collect(job, pods, namespace)
  ```
  ```diff
  # upload.py(HEAD 第 103 行已有: ns = first.namespace or "default")
               tracker.complete(
  -                first.job, first.node, _result(first.node, False, first.host_ip, error=first.error or "collect failed")
  +                ns,
  +                first.job,
  +                first.node,
  +                _result(first.node, False, first.host_ip, error=first.error or "collect failed"),
  ```
  </details>

- **node-collector 的去重键从 `(node, job)` 改为 `(node, ns, job)`。**
  - `ns` 取自 `request.pods[0].ns`,`pods` 为空时回落为 `"default"`。也就是说,`CollectRequest` 的 proto 没有改，namespace 是从第一个 pod 的引用里推出来的。
  - 旧行为:A namespace 的 `job-x` 正在采集时，同一节点收到 B namespace 的 `job-x`,会直接返回 `CollectAck(accepted=False, message="duplicate job")`,导致 B 那次诊断缺少该节点的数据。
  - 同 namespace 同名任务的重复触发仍会被拒绝，新增 UT `test_trigger_collect_same_job_name_in_different_namespace` 覆盖了这三种情况。
  <details><summary>代码依据 component/ascend-clusterops-agent/node-collector/collector.py</summary>

  ```diff
  -_active_collects: set[tuple[str, str]] = set()
  +_active_collects: set[tuple[str, str, str]] = set()
  @@ def TriggerCollect(self, request: diag_pb2.CollectRequest, context):
  -        key = (request.node, request.job)
  +        ns = request.pods[0].ns if request.pods else "default"
  +        key = (request.node, ns, request.job)
           with _COLLECT_LOCK:
               if key in _active_collects:
                   return diag_pb2.CollectAck(accepted=False, message="duplicate job")
  ```
  </details>

  - 顶层 `tests/st/testcases/ascend_clusterops_agent/clusterops_namespace_isolation_test.py`(新增 273 行，在 PATHPREFIX 之外)是预冒烟用例。它在 `clusterops-diag-a` 和 `clusterops-diag-b` 两个 namespace 各建一个同名 `batch/v1 Job`,在 agent-core Pod 内用 `ThreadPoolExecutor` 并发 POST `http://127.0.0.1:9700/tools/diagnose`,断言每个结果里的 pod 只属于本 namespace,且节点采集 `ok`。用例只在 `clusterops_changed()` 且设置了 presmoke runner 环境变量时运行。
  <details><summary>代码依据 tests/st/testcases/ascend_clusterops_agent/clusterops_namespace_isolation_test.py</summary>

  ```diff
  +@unittest.skipUnless(clusterops_changed(), "component/ascend-clusterops-agent not changed in this PR")
  +@unittest.skipUnless(os.getenv("ipv4_address"), "not a presmoke runner")
  +class ClusterOpsNamespaceIsolationPresmokeTest(unittest.TestCase):
  @@
  +            self.assertEqual(
  +                {namespace},
  +                {pod["namespace"] for pod in item["pods"]},
  +                "diagnosis mixed pods across namespaces: %s" % item["pods"],
  +            )
  ```
  </details>

- **`task_status` 的 VCJob 相位映射补全到 Volcano `JobPhase` 的全部 10 个枚举值。**
  - `_VCJOB_PHASES` 按状态机的去向归一:
    - `Restarting / Aborting → running`;
    - `Completing → completed`;
    - `Terminating / Terminated → failed`;
    - 删除 `Enqueued`。注释说明 Volcano v1.9/v1.12/v1.15 的 `batch/v1alpha1/job.go` 里都没有这个值。
  - `_vcjob_status` 遇到不在表里的 phase 时，会调用 `log_source_issue(TOOL, "vcjob", "invalid", ...)` 记一条 `unmapped Volcano Job phase ...`,然后照旧回落为 `unknown`。
  - 两处取舍:
    - `Aborted` 是"稳定但可 resume"的状态，映射为 `failed`,resume 之后下一次查询会显示 `Restarting → running`;
    - `Aborting` 归 running,而不是 failed,因为它可能 resume 回 Restarting。
  - 测试侧新增本地快照 `OFFICIAL_VCJOB_PHASES` 做同步守卫，原来期望为 `unknown` 的用例 `InPlaceRestarting` 被移除，改为 `NotAJobPhase` 断言 `partial` 并检查 `SOURCE_INVALID` 日志。
  - 对调用方的可见变化:VCJob 处于 Restarting、Terminated 等状态时，结果包从 `partial` 变为 `ok`。消费 `status == "unknown"` 做告警的下游会少触发告警。
  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/tools/task_status.py</summary>

  ```diff
   _VCJOB_PHASES = {
  +    "Pending": "pending",
  +    "Running": "running",
  +    "Restarting": "running",
  +    "Aborting": "running",
  +    "Completing": "completed",
       "Completed": "completed",
       "Failed": "failed",
       "Aborted": "failed",
  -    "Running": "running",
  -    "Pending": "pending",
  -    "Enqueued": "pending",
  +    "Terminating": "failed",
  +    "Terminated": "failed",
   }
  @@ def _vcjob_status(obj: Dict[str, Any]) -> str:
       phase = ((obj.get("status") or {}).get("state") or {}).get("phase")
  +    if phase and phase not in _VCJOB_PHASES:
  +        metadata = obj.get("metadata") or {}
  +        message = f"unmapped Volcano Job phase {phase!r} for {metadata.get('namespace', '')}/{metadata.get('name', '')}"
  +        log_source_issue(TOOL, "vcjob", "invalid", None, message)
       return _VCJOB_PHASES.get(phase, "unknown")
  ```
  </details>

### 后续发展方向 [AI]
- **clusterops-agent 正从"单租户运维脚本"补成多租户可用的诊断服务。**
  - 准入(`is_diag_active(job, ns)`)本来就按 namespace 校验，但聚合(JobTracker)和节点侧去重之前都只看任务名。这次把三处对齐，说明该 Agent 开始面对**多个 namespace 跑同名训练作业的共享集群**场景。
  - 还没覆盖的部分:`CollectRequest` 的 proto 本身仍没有独立的 namespace 字段，node-collector 靠 `pods[0].ns` 推断;如果一个请求里混入多个 namespace 的 pod,仍会按第一个 pod 的 namespace 去重。证据只覆盖本次 diff,proto 定义本期没有改动，也没有逐文件核对。
- **task_status 开始把上游 CRD 的状态枚举当成需要跟踪的契约。** 本地快照守卫加上运行时 `SOURCE_INVALID` 日志，形成了"上游 Volcano 新增 phase 时可被发现"的机制。这和 11 月以来 clusterops-agent 持续把 AscendJob/VCJob/Pod 状态归一成统一公共状态的方向一致。证据只覆盖 VCJob 映射，AscendJob 的映射本期没有改动。
- **对我们产品的启示**:
  - 如果我们的运维/诊断面要对多个 namespace 的训练作业做聚合诊断，跟踪键至少要用 `(namespace, name)`,最好用 UID。昇腾这次就是因为准入和聚合两处的键粒度不一致才出了串扰。
  - 对接 Volcano 时，作业状态映射要覆盖 `Restarting / Aborting / Completing / Terminating / Terminated` 这些过渡相位，并决定 `Aborted` 是否算终态;映射表之外的值必须记日志，不能静默落到 unknown。

## 盲区核对(每期必做)
- **mind-cluster PATHPREFIX 与 `contents/component` 的差集**:19 个目录与清单完全一致，差集为空。
- **不带 PATHPREFIX 的全量 compare**:共 9 个文件,`component/ascend-clusterops-agent` 8 个，顶层 `tests/st` 1 个(新增的预冒烟用例，已在上文补读)。`docs / build / docker / helm-deploy-tool / pre-commit / .devcontainer / .gitcode / .gitee` 都没有改动。顶层目录清单与上期一致。
- **POC 分支 HEAD**:
  - `poc_master_superpod-defrag` 仍是 `f393144d`,`poc_master_volcano-refactor` 仍是 `8c044036`,都没有移动。
  - 其余 feature 分支的 HEAD 日期与 12-01 基线一致，均停滞:a5_slownode_netfault `2ae7a72a`(2025-12-01)、slownode `440f7cdc`(2025-05-06)、fault-diag-online `21ba97d2`(2025-03-25)、dp-manV2.1 `3dc57d23`(2026-02-03)、branch_pre `0ad2c6ce`(2026-01-04)、resource_migration_poc `aa5fa69c`(2026-06-05)。
- **空壳仓实查**:`openFuyao/compute-fusion` 的 `commits?per_page=3` 仍然只有 `f436b509 Initial commit`(2026-10-23),继续不纳入扫描。
- **openFuyao 组织全量仓名核对**:12-05 刚做过，本期跳过。
- **EMPTY 真伪**:11 个 openFuyao 仓的 HEAD 都与上期锚点 sha 一致(base == head),不是"base≠head 但 ahead 为空"的假 EMPTY。

## 本期无实质改动(折叠)
<details><summary>11 个 repo EMPTY(无新提交)</summary>

- npu-operator(c1713a9d,tag v26.9.0)
- npu-container-toolkit(c720a3b8,tag v26.9.0)
- npu-driver-installer(bd1b2a9e,tag v26.9.0)
- vNPU(4bfe84fd,tag v26.9.0)
- npu-node-provision(717ef777,tag v26.6.0)
- npu-dra-plugin(4f20ad9b,tag v26.9.0)
- npu-feature-discovery(4ba6e58e,tag v26.9.0)
- volcano-ext(0f265f98,tag v1.9.0)
- ub-network-device-plugin(9cc5dbdd,tag v26.9.0)
- ub-network-bandwidth-operator(d4ee1a47)
- equivalent-compute-unit(25666bcf)
</details>

## 扫描锚点(机器可读，勿手改——下次跑据此定 base)
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-07 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-07 -->
<!-- ANCHOR repo=mind-cluster sha=b3852d196020ec089993532790c869b2226c26bb tag=v26.3.0-beta.2 scanned=2026-12-07 -->
