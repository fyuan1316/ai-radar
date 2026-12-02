# 昇腾算力栈 diff 雷达 2026-12-03

## 摘要
- **mind-cluster 公开了"第三方调度器接昇腾"的完整注解契约**,新增文档 `05_third_party_scheduler_adaptation.md`(+132 行)。不用 Volcano 也能调度昇腾卡,做法是:读节点注解 `huawei.com/npu.base-device-infos` / `huawei.com/npu.topology`、CM `mindx-dl-deviceinfo-{node}` 的 `-Unhealthy` 列表、`topotree.superpodid/rackid` 标签;**随绑定请求**写 `huawei.com/<资源名>` 和单调递增的 `predicate-time` 两个 Pod 注解;业务 Pod 再用 Downward API 把注解注入 `ASCEND_VISIBLE_DEVICES`。前提是 device-plugin 以 `-volcanoType=true` 启动。**这是我们自研调度器纳管昇腾的最短路径**,详见下节。
- **ascend-operator 修复了 AscendJob 的 `State` 列长期卡在 `Created` 的问题**。根因在 kubeflow `setCondition`:condition 内容不变时直接返回,不会重排;而 `State` 列读的是 `conditions[-1:]`。新增的 `updateJobCondition()` 包装器会把重新断言的 condition 移到数组末尾,遇到已 Failed 的作业则不动。**taskd 修复了重复销毁 TFT controller 的问题**:`destroy_controller_once()` 用锁加状态位做幂等,只有上次销毁失败才重试,`init_controller` 成功后复位。
- **其余是故障链路的小修**:clusterops-agent 在节点摘要 CM 为空串时不再误报 `partial`;faultdiag 新增 `BMCRTOSDumpParser`,用来识别板号从 0 开始的机型(`NpuBoard0`),修正 sel.txt 和 FDM 的设备号换算;infer-operator 清理重调度故障记录时补上 namespace 维度。openFuyao 11 仓全部零提交,本期也没有新增盲区。

## 当日重要改变
- **mind-cluster / docs [对外集成契约,非清单信号]** 文档化了第三方调度器的接入协议,内容是注解名、取值格式,以及"随 bind 一起提交 / `predicate-time` 单调递增"两条时序约束。证据是 `docs/zh/scheduling/05_developer_guide/05_third_party_scheduler_adaptation.md` 新增全文,`12_k8s.md` 只为 `npu.topology` 一节补了锚点。提交:https://gitcode.com/Ascend/mind-cluster/commit/89debd4968af384f3316fb95d056ff1cfe975f97
- **mind-cluster / ascend-operator [行为变更,非清单信号]** AscendJob 的 `status.conditions` 顺序语义变了:重新断言的 `Created` / `Running` 会移到末尾,并刷新 `lastUpdateTime`。**依赖 conditions 数组顺序或 `lastUpdateTime` 的外部控制器、看板会看到不同的结果**。证据见下节 `condition.go`。提交:https://gitcode.com/Ascend/mind-cluster/commit/863018785f1afb01fcb792ce2a83a989d9d1151a
- 以下信号本期均未命中:`[弃用/移除]`、`[API/CRD变更]`(无 `*_types.go` / `config/crd` / `apis/` 改动)、`[架构方向]`、`[版本跨档]`(mind-cluster tag 仍是 `v26.3.0-beta.2`,openFuyao 各仓 tag 不变)。`[新能力]` 方面,faultdiag 新增了一个解析器类 `BMCRTOSDumpParser`,只属于机型适配,不算新 package,所以不计入。

## mind-cluster: 5dca6bac -> 084b8f70
- 比较:https://gitcode.com/Ascend/mind-cluster/compare/5dca6bac7af4d1bbc86d6c213c63e7cb1ff68866...084b8f705aa73bd659d3386a9d049d8285c7429d | tag: v26.3.0-beta.2 | commits=12 | truncated=false
- 12 条提交里 6 条是 merge,6 条是实质提交:clusterops-agent、ascend-operator、faultdiag、taskd、infer-operator 各 1 条,外加 1 条文档。helper 的 patch 节选被 faultdiag `kg-config.json`(1430 行)挤占,ascend-operator 的 `job.go` / `pod.go`、taskd 销毁逻辑的后半段,以及 faultdiag 的 `parser_saver.py` / `package_parser.py` 等,都已用 compare API 全量补拉后再读。

### AI 总结重点(源码 diff 为据)

- **ascend-operator:新增 `updateJobCondition()`,替换 `isPodGroupSynced` / `newPodInfo` / `reconcilePods` / `updateSpecStatus` 中所有可能重复断言 `Created` 的 `util.UpdateJobConditions` 调用。**
  - **根因**(代码注释原文):kubeflow 的 `setCondition` 在 type/status/reason 都不变时直接返回,不重排也不刷新时间。AscendJob 的 `State` 打印列读的是 `.status.conditions[-1:].type`。于是会出现这样的序列:作业进入 Running → PodGroup 退回 Pending,再次断言 `Created`(内容与第一次相同,被忽略)→ 恢复 Running。这一来一回之后,数组末尾的 condition 与真实状态对不上。
  - **修复**:先调原函数,再用 `moveConditionToEnd()` 把该 type 移到末尾,只刷新 `LastUpdateTime`,保留 `LastTransitionTime`。`util.IsFailed(*status)` 时直接返回,避免把 Running/Created 挪到 Failed 后面。
  - 顺带删掉了 `updateSpecStatus` 里对 `UpdateJobConditions` 的 err 检查,注释说明该函数恒返回 nil。
  - 新用例 `TestConditionOrderRecovers` 按 "01-created → 02-running → 03-PG 退回 pending → 04-恢复 → 05/06 同 reason 再来一轮" 钉住了顺序。

  <details><summary>代码依据 component/ascend-operator/pkg/controllers/v1/condition.go + job.go</summary>

  ```diff
  +func updateJobCondition(status *commonv1.JobStatus, condType commonv1.JobConditionType, reason, message string) {
  +	// setCondition of kubeflow refuses to update the conditions of a failed job, the move below must
  +	// honor the same terminal guard, otherwise it could move Running/Created behind Failed.
  +	if util.IsFailed(*status) {
  +		return
  +	}
  +	util.UpdateJobConditions(status, condType, reason, message)
  +	moveConditionToEnd(status.Conditions, condType)
  +}
  +func moveConditionToEnd(conditions []commonv1.JobCondition, condType commonv1.JobConditionType) {
  +	index := indexOfCondition(conditions, condType)
  +	if index < 0 || index == len(conditions)-1 {
  +		return
  +	}
  +	condition := conditions[index]
  +	condition.LastUpdateTime = metav1.Now()
  +	copy(conditions[index:], conditions[index+1:])
  +	conditions[len(conditions)-1] = condition
  +}
  ```
  ```diff
   	if pg.Status.Phase == "" || pg.Status.Phase == v1beta1.PodGroupPending {
   		if pg.Status.Phase == "" {
  -			util.UpdateJobConditions(ji.status, commonv1.JobCreated, podGroupNotInitializedReason,
  +			updateJobCondition(ji.status, commonv1.JobCreated, podGroupNotInitializedReason,
   		} else {
  -			util.UpdateJobConditions(ji.status, commonv1.JobCreated, podGroupPendingReason,
  +			updateJobCondition(ji.status, commonv1.JobCreated, podGroupPendingReason,
  ```
  </details>

- **taskd:`send_msg_to_controller()` 收到 `DESTRYCONTROLLER` 时,以及 `restart_controller()` 中,原来直接调 `tft_destroy_controller()`,现在都改走 `destroy_controller_once()`。**
  - 实现上是模块级的 `_controller_lock` 加 `_controller_destroyed`。已销毁就跳过;返回码非 0 或抛异常时**不置位**,下次重试。注释说明了动机:manager 插件(如重调度插件)对同一个 killMaster 信号可能多次下发 destroy,而每次 destroy 都会重建 controller 单例。
  - `init_controller()` 在 `tft_init_controller` 成功后调 `reset_controller_destroy_state()`,让下一次 destroy 能真正到达 native API。
  - 这和上期 mindio 把 `tft_destroy_controller()` 的返回值从 `None` 改为返回码是**同一条链**:有了返回码,这里的 `if ret:` 才有意义。
  - 去掉了 `tft_query_high_availability_switch` 的 import,其余是 f-string 日志改为 `%s` 惰性格式化。
  - 新增 4 个用例:`destroy_only_once` / `destroy_retry_on_failure` / `destroy_retry_on_exception` / `init_controller_resets_destroy_state`。

  <details><summary>代码依据 component/taskd/taskd/python/framework/manager/controller.py</summary>

  ```diff
  +_controller_lock = threading.Lock()
  +_controller_destroyed = False
  +def destroy_controller_once():
  +    global _controller_destroyed
  +    with _controller_lock:
  +        if _controller_destroyed:
  +            run_log.debug("mindio controller has been destroyed, skip destroy action")
  +            return
  +        try:
  +            ret = tft_destroy_controller()
  +        except Exception as e:
  +            run_log.error("destroy mindio controller failed, err: %s", e)
  +            return
  +        if ret:
  +            run_log.error("destroy mindio controller failed, ret: %s, will retry next time", ret)
  +            return
  +        _controller_destroyed = True
  @@
           tft_init_controller(...)
  +        reset_controller_destroy_state()
           tft_start_controller(server_addr, int(ttp_port), False, "")
  @@
       if action == constants.DESTRYCONTROLLER:
  -        run_log.info("destroy mindio controller")
  -        tft_destroy_controller()
  +        destroy_controller_once()
  @@
   def restart_controller():
  -    tft_destroy_controller()
  +    destroy_controller_once()
  ```
  </details>

- **clusterops-agent:`faulty_device` 的 `node_health_complete` 不再要求"每个目标节点都有 node_health"。**
  - 原逻辑是 `node_source_complete and all(node in supplement.node_health for node in targets)`。但 noded 会删除健康节点的 `mindx-dl-nodeinfo-<node>` CM,ClusterD 在没有节点级故障时把 `cluster-info-node-cm` 写成**空串**,所以健康集群总是被判为 `partial`。
  - 新的 `_node_health_complete()` 规则:
    - 来源读不到 → 缺口。
    - `node_summary_is_empty()`(所有 data 值都是空白字符串)→ 完整。
    - 摘要非空但解析出 0 个条目(`{}` / `null` / 非法 JSON)→ 仍是缺口。
    - 目标节点**不在**摘要里 → 视为健康,不算缺口。
    - 节点**在**摘要里但没有可用的 `NodeStatus` → 缺口。
  - `SKILL.md` 同步改了给 LLM 的解读规则:在 `ok` 下,`node_health` 缺键表示健康,不要写成"健康未知";`status=ok` 时"直接下确定结论,不加保留语"。

  <details><summary>代码依据 agent-core/tools/faulty_device.py + datasources/clusterd/node_summary.py</summary>

  ```diff
  +def _node_health_complete(supplement: _SupplementalFaults, targets: List[str]) -> bool:
  +    if not supplement.node_source_complete:
  +        return False
  +    if supplement.node_summary_empty:
  +        return True
  +    if not supplement.node_summary_entries:
  +        return False
  +    return not any(node in supplement.node_summary_entries and node not in supplement.node_health for node in targets)
  @@
  -    node_health_complete = supplement.node_source_complete and all(node in supplement.node_health for node in targets)
  +    node_health_complete = _node_health_complete(supplement, targets)
  ```
  ```diff
  +def node_summary_is_empty(items: List[Dict[str, Any]]) -> bool:
  +    for item in items:
  +        data = item.get("data") or {}
  +        for value in data.values():
  +            if not isinstance(value, str) or value.strip():
  +                return False
  +    return True
  ```
  </details>

- **faultdiag:适配板号从 0 起编的机型。**
  - 新增 `BMCRTOSDumpParser`:读 BMC `RTOSDump` 目录下的 `app_revision.txt`,看首个 `NpuBoard\s*(\d+)` 是否以 0 开头,结果写进共享 params 的 `NPU_BOARD_STARTS_ZERO`。
  - 该解析器排在 `PackageParser.DEFAULT_PRIMARY_PARSERS` 第二位;primary 列表新增按声明顺序的稳定排序,保证它在 `BMCAppDumpParser` 之前执行。
  - 三处"减一"换算都改成看这个 flag:sel.txt(`_sel_npu_to_device`)、FDM 的 `HAM×Socket−1`、`FileParser` 通用的 `npu_id − offset`。
  - SEL 匹配改为优先匹配 `NpuBoard11` / `NPU Board11`,兜底 `NPU11`。`kg-config.json` 里 `0x8F18020x` 系列的 `attr_regex` 从 ` NPU([0-9])`(**只能匹配 1 位数字**)改为 `(?:NpuBoard|NPU Board|NPU)([0-9]+)`。
  - 修复前,两位数板号和从 0 起编的机型都会把故障归到错误的 device id(或 -1)。

  <details><summary>代码依据 bmc_parser.py + file_parser.py + package_parser.py + kg-config.json(hunk 截断,只看到 0x8F180200~0x8F180206)</summary>

  ```diff
  -    SEL_NPU_PATTERN = re.compile(r"NPU(\d+)")
  +    SEL_NPU_PATTERN = re.compile(r"(?:NpuBoard|NPU Board)(\d+)")
  +    SEL_NPU_BARE_PATTERN = re.compile(r"NPU(\d+)")
  @@
  -        npu = str(int(npu_match.group(1)) - 1)  # sel.txt 中 NPU 编号 1-8，设备号 0-7 需减一
  +        npu = self._sel_npu_to_device(npu_match.group(1))
  @@
  +class BMCRTOSDumpParser(BMCParser):
  +    NPU_BOARD_PATTERN = re.compile(r"NpuBoard\s*(\d+)")
  +    def parse(self, parse_ctx: KGParseCtx, task_id: str):
  +        self.params[NPU_BOARD_STARTS_ZERO] = False
  +        if file_list:
  +            self.params[NPU_BOARD_STARTS_ZERO] = self._detect_board_starts_zero(file_list[0])
  ```
  ```diff
  -                    attr_result.update({"source_device": str(int(npu_id) - 1)})
  +                    offset = 0 if self.params.get(NPU_BOARD_STARTS_ZERO, False) else 1
  +                    attr_result.update({"source_device": str(int(npu_id) - offset)})
  ```
  ```diff
  +        # primary 串行执行且存在依赖（RTOSDump 先写 flag），按声明顺序稳定排序
  +        primary_parsers.sort(key=lambda parser: primary_parser_names.index(parser.__name__))
  ```
  ```diff
  -            "attr_regex": " NPU(?P<npu_id>[0-9])"
  +            "attr_regex": "(?:NpuBoard|NPU Board|NPU)(?P<npu_id>[0-9]+)"
  ```
  </details>

- **infer-operator:`CleanupWithInstanceSetDeletion` 的入参从 `instanceSetName string` 改为 `types.NamespacedName`,匹配条件从"同名 InstanceSet"改为"同 namespace 且同名"**(`isInstanceSetFaultRecord`)。修复前,删除 `ns-a/foo` 会连带清掉 `ns-b/foo` 的故障重试计数,导致另一个租户的同名推理实例的重调度重试次数被归零。多租户场景下这是跨租户状态串扰。调用点 `instanceSetPredicate.DeleteFunc` 同步改为 `client.ObjectKeyFromObject(instanceSet)`。

  <details><summary>代码依据 component/infer-operator/pkg/controller/rescheduling/rescheduling.go</summary>

  ```diff
  -func (r *Rescheduler) CleanupWithInstanceSetDeletion(instanceSetName string) {
  +func (r *Rescheduler) CleanupWithInstanceSetDeletion(instanceSet types.NamespacedName) {
  -		if currentFaultWorkLoad.instanceSetName == instanceSetName {
  +		if r.isInstanceSetFaultRecord(currentFaultWorkLoad, instanceSet) {
  +func (r *Rescheduler) isInstanceSetFaultRecord(record faultWorkLoad, instanceSet types.NamespacedName) bool {
  +	return record.Namespace == instanceSet.Namespace && record.instanceSetName == instanceSet.Name
  +}
  ```
  </details>

- **第三方调度器适配文档(`docs/`,在 PATHPREFIX 之外,来自全量 compare)**:
  - 调度器侧的职责全部落在注解层:可用卡 = `base-device-infos` 减 `-Unhealthy` 列表,再减本节点已调度 Pod 的 `huawei.com/<资源名>` 注解。
  - 三条硬约束:
    - 注解**必须随 bind 请求一起提交**,否则可能晚于 kubelet 的 Allocate。
    - `predicate-time` 是纳秒时间戳,同节点必须**单调且不重复**,否则 device-plugin 会匹配错 Pod。
    - device-plugin 处理完后把 `predicate-time` 改写为 uint64 最大值。
  - 文档写明 kubelet 传给 Allocate 的 device ID 是随机的,可能与调度器的分配不一致,真正决定挂载哪张卡的是 Downward API 注入的 `ASCEND_VISIBLE_DEVICES`。
  - 边界:device-plugin **不负责**跨节点调度、资源核算、抢占和 Gang,这些都由第三方调度器自己实现。
  - 文档内有一处自相矛盾:验证一节的注解示例是 `Ascend910-0,Ascend910-1`(两卡),但随后 `echo $ASCEND_VISIBLE_DEVICES` 的回显是 `0`,`ls /dev/davinci*` 也只有一张卡。按 Downward API 的语义,环境变量应等于注解原值。

  <details><summary>代码依据 docs/zh/scheduling/05_developer_guide/05_third_party_scheduler_adaptation.md</summary>

  ```diff
  +| `huawei.com/<资源名>`（如`huawei.com/Ascend910`、`huawei.com/npu`） | 是 | 字符串。芯片ID列表，多个ID以英文逗号分隔 | 调度器为Pod分配的芯片|
  +| `predicate-time` | 是 | 字符串。十进制无符号整数形式的纳秒级Unix时间戳 | Ascend Device Plugin为Pod分配芯片的顺序依据 |
  +>- 注解必须随绑定请求一并提交，若在Pod绑定后再更新注解，可能晚于kubelet调用Allocate，导致异常。
  +>- `predicate-time`必须单调递增，同一节点上的并发Pod之间不能重复，否则Ascend Device Plugin可能匹配到错误的Pod。
  +- Ascend Device Plugin必须以`-volcanoType=true`启动
  +- Ascend Device Plugin负责上报节点芯片、故障和拓扑信息，不负责跨节点调度、资源核算和抢占。
  ```
  </details>

### 后续发展方向 [AI]
- **昇腾在放开调度器绑定**:Volcano 不再是唯一入口。证据是第三方调度器文档把 `volcanoType` 模式下的注解协议整体公开,包括注解名、格式和时序约束。**对我们产品的启示**:
  - 如果我们的调度层不是 Volcano(例如 Kueue + 默认调度器插件,或自研调度器),现在有了官方背书的接入协议,只需要实现一个"写注解 + 带注解 bind"的 Filter/Bind 插件。
  - 但这是**注解时代的协议**,不是 DRA:`predicate-time` 靠时间戳在 device-plugin 侧匹配 Pod,存在已知的并发竞态,这正是文档要求"单调、不重复"的原因。
  - 长期看,应把 `ascend-dynamic-resource-allocation` 作为正式路径,注解协议只作过渡。证据边界:本期 DRA 目录零改动,无法判断两条路线的取舍节奏。
- **训练作业的状态与恢复链路在做幂等化**:taskd 的 destroy 做了幂等,上期 mindio 补了返回码,本期 ascend-operator 修正了 condition 的重排。三处都是"重复信号/重复断言下状态不收敛"这一类问题,说明断点续训链路正在经受高频故障注入或实测。证据只覆盖这三处 diff,没有逐个展开对应 MR 的讨论。**对我们产品的启示**:我们基于 kubeflow common 的 Job 控制器同样会遇到 `setCondition` 不重排的坑,用 `conditions[-1]` 做 State 打印列的都应自查。
- **clusterops-agent 持续收紧给 LLM 的结果语义**,而且这次是**双向**修正:上期把"判定不了"从"不存在"里分出来,本期把"缺键"从"缺口"里分出来,避免健康集群被误报为 `partial`,LLM 因此不停追加保留语。`SKILL.md` 新增"`status=ok` 时直接下确定结论"。可以看出 prompt(SKILL.md)与工具返回语义是**同一个提交里一起演进的**,这一点值得我们做运维 Agent 时照搬,即工具契约和提示词同仓同改。
- **faultdiag 在跟进新硬件形态**:板号从 0 起编、两位数板号,对应单机 NPU 数超过 9 或 BMC 固件编号规则变化的新机型。证据只到解析器层,没看到具体是哪个机型。

## 盲区核对(本期全跑)
1. **`component/` 目录差集**:`contents/component?ref=master` 返回 19 个目录,与 PATHPREFIX 中 19 个 component 项双向差集为空。
2. **不带 PATHPREFIX 的全量 compare**:共 31 个文件,其中 `component/` 25 个(faultdiag 11、clusterops-agent 4、ascend-operator 4、infer-operator 4、taskd 2),`docs/zh` 6 个。PATHPREFIX 过滤出的 25 个信号文件正好等于 `component/` 的全部文件。被挡掉的 6 个都是 `docs/zh/scheduling/` 下的文档,包括第三方调度器指南和 clusterops API 文档,已在上文补读。`helm-deploy-tool / build / docker / pre-commit / tests` 零改动。顶层目录清单与上期一致。
3. **feature 分支**:总数仍为 24。`poc_master_volcano-refactor` 仍在 `8c044036`(11-30),`poc_master_superpod-defrag` 仍在 `f393144d`(11-11)。`resource_migration_poc` / `a5_slownode_netfault` / `slownode` / `fault-diag-online` / `dp-manV2.1` / `branch_pre` 的 HEAD 与上期一致,分支侧无动静。
4. **openFuyao 各仓**:用 `commits?per_page=3` 逐仓实查,确认 11 仓的 HEAD 都等于锚点,排除了假 EMPTY。空壳仓 `compute-fusion` 实查仍只有 2026-10-23 的 `f436b509` Initial commit。

## 本期无实质改动(折叠)
<details><summary>展开(openFuyao 11 仓零新提交)</summary>

- npu-operator:无新提交(tag v26.9.0)
- npu-container-toolkit:无新提交(tag v26.9.0)
- npu-driver-installer:无新提交(tag v26.9.0)
- vNPU:无新提交(tag v26.9.0)
- npu-node-provision:无新提交(tag v26.6.0)
- npu-dra-plugin:无新提交(tag v26.9.0)
- npu-feature-discovery:无新提交(tag v26.9.0)
- volcano-ext:无新提交(tag v1.9.0)
- ub-network-device-plugin:无新提交(tag v26.9.0)
- ub-network-bandwidth-operator:无新提交(无 tag)
- equivalent-compute-unit:无新提交(基线后首期增量为空)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=mind-cluster sha=084b8f705aa73bd659d3386a9d049d8285c7429d tag=v26.3.0-beta.2 scanned=2026-12-03 -->
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=vNPU sha=21a52631996530ae84da9ca97eb469d9cab436f3 tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-03 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-03 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-03 -->
