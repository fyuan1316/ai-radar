# 昇腾算力栈 diff 雷达 2026-11-29

## 摘要

- **故障码分级表一次补 19 条**:device-plugin 的 `faultCode.json` 新增 19 个故障码策略,其中 **9 条直接落进 `NotHandleFaultCodes`(显式不处理/不上报)**,另有 RestartNPUCodes +5、FreeRestartNPUCodes +3、RestartRequestCodes +1、SubHealthFaultCodes +1 —— 昇腾在把"未分级故障码"逐个收口到确定动作,而不是全量上报。
- **BMC 预检能力从基类下沉到子类**:`BMCParser` 里的 SEL 掉卡 / 多bit ECC / FDM 不可纠正错误三条预检主线全部搬进子类 `BMCAppDumpParser`,基类退化为"暂不解析"的空壳 —— 检测范围从所有 `bmc_log_path` 日志源收窄为仅 `bmc_app_dump_log_path`。
- **device-plugin 补 Switch 故障态并发安全**:`common` 包新增 `UpdateSwitchFaultCode(updateFunc)` 原子更新入口、`GetSwitchFaultCode` 改为自带锁,`calculateMaxSwitchFaultLevel` 改吃调用方传入的不可变快照 —— 整份交换机故障上报在同一份配置版本上计算。另有 9 个组件统一升 `golang.org/x/net` v0.60.0→v0.62.0 修两个 CVE。

## 当日重要改变

- mind-cluster `[架构方向]` BMC 预检逻辑从父类 `BMCParser` 下沉到子类 `BMCAppDumpParser`,父类的 `_match_precheck_line` 入口被整体删除、`_filter_log_time` 注释改为"currently no log parsing",掉卡/ECC/FDM 检测生效范围随 `TARGET_FILE_PATTERNS = "bmc_app_dump_log_path"` 收窄。证据 `component/ascend-faultdiag/.../parser/bmc_parser.py`(该 commit 只动这一个文件,无对应新增文件) https://gitcode.com/Ascend/mind-cluster/commit/7d10e35e00135fa12b35714dd1015e4b1c456827
- mind-cluster `[新能力]` device-plugin `pkg/common` 新增导出函数 `UpdateSwitchFaultCode(updateFunc func([]SwitchFaultEvent) []SwitchFaultEvent)`,把"读当前故障列表→改→写回"合成一次持锁原子操作;原 `GetSwitchFaultCode`+`SetSwitchFaultCode` 两段式调用被 `ascend_switch.go` 的事件回调替换掉。证据 `component/ascend-device-plugin/pkg/common/device.go`、`pkg/device/deviceswitch/ascend_switch.go` https://gitcode.com/Ascend/mind-cluster/commit/7bf8f4dd539d3e59e7daf4afeda7d78b4d58fefa
- mind-cluster `[新能力]` `faultCode.json` 新增 19 个故障码分级(含 `4C2FA00D`/`80A58005`/`81C38004` 等 9 条进 NotHandle、`80A18004`/`80CD8002`/`80CD8406` 等 5 条进 RestartNPU),故障码→处置动作映射表扩面。证据 `component/ascend-device-plugin/build/faultCode.json` https://gitcode.com/Ascend/mind-cluster/commit/877fd3d3f950c0f28beedcb7471cde3f36b51135
- mind-cluster `[安全]`(信号表外,但跨 9 个组件故列)`golang.org/x/net` v0.60.0→v0.62.0 修 CVE-2026-78661 / CVE-2026-97045,同时带 sync/sys/term/text 小版本上移;覆盖 ascend-device-plugin、ascend-docker-runtime、ascend-dynamic-resource-allocation、ascend-operator、container-manager、infer-operator、k8s-rdma-shared-dev-plugin、noded、npu-exporter 九个 go module。证据各组件 `go.mod` https://gitcode.com/Ascend/mind-cluster/commit/49ba5c3f45228b430952522026f0555fdbd1935a

## mind-cluster: d67f247c -> 04b63c71

- 比较: `d67f247cf3deab021abf581867c66ad666eca961..04b63c71` | tag: v26.3.0-beta.2 | commits=16 | truncated=false
- 比较链接 https://gitcode.com/Ascend/mind-cluster/compare/d67f247cf3deab021abf581867c66ad666eca961...04b63c71b163d86cc08817a3189dda6ba8d1dfa9
- 改动面:36 文件,全部在 `component/`(34)+ `docs/`(2);18 个是 9 个组件的 go.mod/go.sum CVE 同步。

### AI 总结重点(源码 diff 为据)

- **Switch 故障上报改为"快照 + 原子更新"双手段修并发读写竞争。** `GetSwitchFaultInfo` 原先在 `SwitchFaultLock` 下直接读全局 `SwitchFaultLevelMap`,而 `UpdateSwitchFaultLevel` 是**整体替换 map 引用**而非原地改,两者无共同锁 → data race。改法:进函数先在 `SwitchFaultLevelMapLock` 下把 map 引用抓成本地快照 `switchFaultLevelMap`,之后整段上报(含 `getSwitchFaultLevelAndNodeStatus`、`calculateMaxSwitchFaultLevel`)都吃这个不可变快照,两个下游函数签名都新增该参数,`calculateMaxSwitchFaultLevel` 内部的 `SwitchFaultLevelMapLock` 加锁被删除。效果是一次上报不会跨越两个配置版本。

  <details><summary>代码依据 component/ascend-device-plugin/pkg/common/device.go</summary>

  ```diff
  +	// UpdateSwitchFaultLevel replaces the map instead of modifying it in place,
  +	// so snapshot the reference under lock to avoid concurrent read and write of the map
  +	SwitchFaultLevelMapLock.Lock()
  +	switchFaultLevelMap := SwitchFaultLevelMap
  +	SwitchFaultLevelMapLock.Unlock()
  +
   	reportFaultCodes := make([]string, 0)
  -	for _, faultInfo := range GetSwitchFaultCode() {
  -		if _, ok := SwitchFaultLevelMap[faultInfo.AssembledFaultCode]; !ok {
  +	for _, faultInfo := range getSwitchFaultCode() {
  +		if _, ok := switchFaultLevelMap[faultInfo.AssembledFaultCode]; !ok {
  @@
  -	faultLevel, NodeStatus := getSwitchFaultLevelAndNodeStatus()
  +	faultLevel, NodeStatus := getSwitchFaultLevelAndNodeStatus(switchFaultLevelMap)
  @@
  -func calculateMaxSwitchFaultLevel() int {
  -	SwitchFaultLevelMapLock.Lock()
  -	defer SwitchFaultLevelMapLock.Unlock()
  -
  +// The caller must hold SwitchFaultLock: this function reads currentSwitchFault and
  +// switchFaultCodeLevelToCm without locking. switchFaultLevelMap is an immutable
  +// snapshot, so it can be read without SwitchFaultLevelMapLock.
  +func calculateMaxSwitchFaultLevel(switchFaultLevelMap map[string]int) int {
  ```
  </details>

- **故障列表读写被重构成"带锁 Get + 回调式原子 Update + 无锁内部 get"三件套。** 新增导出函数 `UpdateSwitchFaultCode(updateFunc)`:持 `SwitchFaultLock` 调用回调、用返回值整体替换 `currentSwitchFault`;原 `GetSwitchFaultCode` 从"裸读全局变量"变成"加锁后调无锁 `getSwitchFaultCode`"。这是 common 包对外 API 形状的变化,下游组件若自行 `GetSwitchFaultCode()`+`SetSwitchFaultCode()` 组合改写会被新接口取代。

  <details><summary>代码依据 component/ascend-device-plugin/pkg/common/device.go</summary>

  ```diff
   // GetSwitchFaultCode get switch fault code
   func GetSwitchFaultCode() []SwitchFaultEvent {
  +	SwitchFaultLock.Lock()
  +	defer SwitchFaultLock.Unlock()
  +	return getSwitchFaultCode()
  +}
  +
  +// getSwitchFaultCode get switch fault code without lock, the caller must hold SwitchFaultLock
  +func getSwitchFaultCode() []SwitchFaultEvent {
   	return currentSwitchFault
   }
  +
  +// UpdateSwitchFaultCode update switch fault code atomically, updateFunc takes the current faults
  +// as input and its return value will be set as the new faults
  +func UpdateSwitchFaultCode(updateFunc func(faults []SwitchFaultEvent) []SwitchFaultEvent) {
  +	if updateFunc == nil {
  +		return
  +	}
  +	SwitchFaultLock.Lock()
  +	defer SwitchFaultLock.Unlock()
  +	currentSwitchFault = updateFunc(currentSwitchFault)
  +}
  ```
  </details>

- **DCMI 事件回调 `goFaultEventHandler` 从"读-改-写"改成单次回调,恢复态与新增态走同一把锁。** 原实现在故障恢复分支里先 `GetSwitchFaultCode()` 过滤再 `SetSwitchFaultCode()`,新增分支再 `GetSwitchFaultCode()` + append + Set,两次读写之间可被另一个事件插入;改后整段过滤/追加逻辑作为闭包传进 `UpdateSwitchFaultCode`,恢复判定 `isFaultRecoveredEvent` 在锁内执行。

  <details><summary>代码依据 component/ascend-device-plugin/pkg/device/deviceswitch/ascend_switch.go</summary>

  ```diff
  -	if int8(faultEvent.Assertion) == devmanagercommon.FaultRecover {
  -		newFaultCodes := make([]common.SwitchFaultEvent, 0)
  -		for _, errInfo := range common.GetSwitchFaultCode() {
  -			if !isFaultRecoveredEvent(errInfo, faultEvent) {
  -				newFaultCodes = append(newFaultCodes, errInfo)
  +	common.UpdateSwitchFaultCode(func(faults []common.SwitchFaultEvent) []common.SwitchFaultEvent {
  +		if int8(faultEvent.Assertion) == devmanagercommon.FaultRecover {
  +			newFaultCodes := make([]common.SwitchFaultEvent, 0)
  +			for _, errInfo := range faults {
  +				if !isFaultRecoveredEvent(errInfo, faultEvent) {
  +					newFaultCodes = append(newFaultCodes, errInfo)
  +				}
   			}
  +			return newFaultCodes
   		}
  -		common.SetSwitchFaultCode(newFaultCodes)
  -		return
  -	}
  -	currentFault := common.GetSwitchFaultCode()
  -	common.SetSwitchFaultCode(append(currentFault, faultEvent))
  +		return append(faults, faultEvent)
  +	})
  ```
  </details>

- **BMC 预检从父类整体搬到 `BMCAppDumpParser` 子类,父类变空壳。** 搬走的是一整套硬编码检测规则:SEL 侧 `SEL_CONNECTION_LOST_KEYWORD = "NPU connection has been lost"`(掉卡)、`CODE_56000003`/`MULTI_BIT_ECC_CODE = "0x80e01801"`/`SEL_AIC_MULTIBIT_ECC_KEYWORD = "0x80c98008"`(多bit ECC 与 AIC),FDM 侧 `FDM_MATA_ERROR_TYPE_PATTERN`(UER/UEO/UEU 不可纠正错误)、`FDM_IERR_DDRC_PATTERN`、`FDM_CPU_CORE_MODULE_PREFIX` + CE 三句关键字;父类 `parse_single_file` 里按 `sel.txt` / `fdm_log` 后缀分发的 `_match_precheck_line` 调用与文件尾 `_build_fdm_event` flush 全部删除,子类用自己的 `_parse_file` 重新实现(并改为 `parse_fdm_log_line` / `parse_sel_txt_line` 两个按行方法)。

  <details><summary>代码依据 component/ascend-faultdiag/src/ascend_fd/pkg/parse/knowledge_graph/parser/bmc_parser.py</summary>

  ```diff
   class BMCParser(FileParser):
       TARGET_FILE_PATTERNS = "bmc_log_path"
       SOURCE_FILE = "BMCLog"
  -    FDM_LOG_FILE = "fdm_log"
  -    SEL_TXT_FILE = "sel.txt"
  -    SEL_CONNECTION_LOST_KEYWORD = "NPU connection has been lost"
  -    MULTI_BIT_ECC_CODE = "0x80e01801"
  -    SEL_AIC_MULTIBIT_ECC_KEYWORD = "0x80c98008"
  -    FDM_MATA_ERROR_TYPE_PATTERN = re.compile(r"Error Type:Uncorrected Error.*\((UER|UEO|UEU)\)", re.IGNORECASE)
  @@
  -        sel_events = {self.SEL_CONNECTION_LOST_KEYWORD: {}}
           for log_line in self._yield_log(file_source):
  -            file_path = self._get_file_path(file_source)
  -            if file_path.endswith(self.SEL_TXT_FILE) or file_path.endswith(self.FDM_LOG_FILE):
  -                self._match_precheck_line(log_line, file_source, event_storage, sel_events)
  -                continue
  @@
  -    def _match_precheck_line(...) -> None:
  -        pass
  +
  +class BMCAppDumpParser(BMCParser):
  +    TARGET_FILE_PATTERNS = "bmc_app_dump_log_path"
  +    SOURCE_FILE = "BMCAppDumpLog"
  +    FDM_LOG_FILE = "fdm_log"
  +    SEL_TXT_FILE = "sel.txt"
  +    SEL_CONNECTION_LOST_KEYWORD = "NPU connection has been lost"
  ```
  </details>

- **ascend-faultdiag 的 PyMotor/vLLM 解析器从"整文件进内存 + 串行"改成"流式 readline + 多进程并行",并新增 memcache/memfabric 日志格式。** 三处可验证改动:① 非 SDK 输入走 `MultiProcessJob("KNOWLEDGE_GRAPH", pool_size=len(file_list))`,每个文件一个 `add_security_job`,由 `join_and_get_results()` 汇总并把失败信息回传成 `err_msg_dict`(原先返回固定 `{}`);② `_parse_file` 拆成 `_parse_sdk_input`(内存行列表)与 `_parse_filestream`(`safe_read_open` + `while readline`),跨行匹配器从缓存 `log_lines` 改成按需读流;③ 新增 `DATETIME_MICROSECOND_REGEX`(`2026-11-13 18:56:55.164739`,6 位微秒)作为**第一优先**时间格式,并加 `LOG_LEVEL_REGEX` + `LOG_LEVEL_SEARCH_LIMIT = 80` 只在日志头 80 字符内判级,以便在规则匹配前丢掉 memcache 的 DEBUG 行。同时**删除**了 `extract_host_pod_ip`(host_ip/pod_ip 提取)和"plog 时间窗 ∩ 日志时间窗"的事件二次过滤。(hunk 截断,未覆盖全部)

  <details><summary>代码依据 component/ascend-faultdiag/src/ascend_fd/pkg/parse/knowledge_graph/parser/pymotor_vllm_parser.py</summary>

  ```diff
  +    # Memcache logs are verbose, their DEBUG lines are skipped before the fault rule matching.
  +    LOG_LEVEL_REGEX = re.compile(r"\b(DEBUG|INFO|WARNING|WARN|ERROR|FATAL)\b", re.IGNORECASE)
  +    LOG_LEVEL_SEARCH_LIMIT = 80
  +    DATETIME_MICROSECOND_REGEX = re.compile(r"(\d{4}-\d{2}-\d{2}\s{1,}\d{2}:\d{2}:\d{2}\.\d{6})")
  @@
  -        results = dict()
  -        for idx, file_source in enumerate(sorted(file_list)):
  -            result = self._parse_file(file_source)
  -        intersect_start_time = (
  -            max(plog_start_time, pv_start_time) if plog_start_time and pv_start_time else pv_start_time
  -        )
  +            multiprocess_job = MultiProcessJob("KNOWLEDGE_GRAPH", pool_size=len(file_list), task_id=task_id)
  +            for idx, file_source in enumerate(file_list):
  +                multiprocess_job.add_security_job(
  +                    f"{self.SOURCE_FILE}_ID-{idx}_{self._get_filename(file_source)}", self._parse_file, file_source)
  +            results, err_msg = multiprocess_job.join_and_get_results()
  @@
  -    def extract_host_pod_ip(self, log_line):
  -        if not self.host_ip:
  -            host_match = re.search(HOST_IP_PATTERN, log_line)
  +    def _parse_filestream(self, event_storage, file_path: str, device_info_collector):
  +        self.pattern_matcher.log_lines = None
  +        with safe_read_open(file_path, "r", encoding="UTF-8") as file_stream:
  +            while True:
  +                raw_line = file_stream.readline()
  ```
  </details>

- **ascend-for-volcano:`chip8node8ra64sp` soft 策略此前把过滤结果整体丢弃,导致仍选中 networkUnhealthy 节点。** 根因是两次构图:`IterateEverySuperPodWithoutFilter` 先 `transferSuperPodToRackIdMap` 得到 `rackGroup`、过滤掉网络不健康卡的节点,但排序 `sortRackIdByLengthInOneSuperPod(rackGroup)` 发生在过滤**之前**,且 `doNoFilterSelect` 内部又用未过滤的 `superPod` 重新 `transferSuperPodToRackIdMap` 建 `superPodWithRackId` 来遍历 —— 过滤后的 `rackGroup` 从未被消费。修法:`doNoFilterSelect` 签名由 `rackIdGroup []int32` 改为 `rackGroup map[int32][]nodeBaseInfo`,排序移到函数内、基于已过滤的 map,遍历也直接走 `rackGroup[rackId]`。

  <details><summary>代码依据 component/ascend-for-volcano/internal/npu/policy/chip8node8ra64sp/schedule.go</summary>

  ```diff
   		rackGroup := transferSuperPodToRackIdMap(superPods[i])
  -		rackIdGroup := sortRackIdByLengthInOneSuperPod(rackGroup)
   		// Filter nodes with network unhealthy cards for soft strategy as well
  @@
  -		superPods[i], selectedOneSp = tp.doNoFilterSelect(superPods[i], rackIdGroup, remainingNodesSelecting, recorder)
  +		superPods[i], selectedOneSp = tp.doNoFilterSelect(superPods[i], rackGroup, remainingNodesSelecting, recorder)
  @@
   func (tp *mulSuperPodsStrategy) doNoFilterSelect(superPod map[string]nodeBaseInfo,
  -	rackIdGroup []int32, nodeNeed int, recorder *vPodIdRecorder) (map[string]nodeBaseInfo, int) {
  +	rackGroup map[int32][]nodeBaseInfo, nodeNeed int, recorder *vPodIdRecorder) (map[string]nodeBaseInfo, int) {
  -	superPodWithRackId := transferSuperPodToRackIdMap(superPod)
  +	rackIdGroup := sortRackIdByLengthInOneSuperPod(rackGroup)
   	for _, rackId := range rackIdGroup {
  -		if len(superPodWithRackId[rackId]) == 0 {
  +		if len(rackGroup[rackId]) == 0 {
  ```
  </details>

- **同一个 volcano 提交顺手删掉了 `internal/rescheduling/pod_failed_time_test.go`(96 行全删)**,`GetPodFailedTime` 的 nil-task / 时间先后用例随之消失;核对 master 上 `internal/rescheduling/` 现有文件清单,该目录已无 `pod_failed_time*.go`(实现仍在 `task.go` 一侧,被测函数没删)。这是一次测试覆盖的净减少,且与提交标题描述的 soft 策略修复无关。

  <details><summary>代码依据 component/ascend-for-volcano/internal/rescheduling/pod_failed_time_test.go(status=removed)</summary>

  ```diff
  -@@ -1,96 +0,0 @@
  -package rescheduling
  -func TestGetPodFailedTime(t *testing.T) {
  -	earlier := time.Unix(1700000000, 0)
  -	later := time.Unix(1700000100, 0)
  -	tests := []struct {
  -		name    string
  -		task    *api.TaskInfo
  -		want    int64
  -		wantErr bool
  -	}{
  -		{
  -			name:    "nil task",
  ```
  </details>

- **故障码表扩面 19 条,过半是"不处理"。** 按 `faultCode.json` 分段核对(该 commit 只动这一个文件):`NotHandleFaultCodes` +9(`4C2FA00D`、`80A58005`、`80B18005`、`81618005`、`81718005`、`81C38004`、`81C38009`、`81CD8005`、`81B78005`)、`RestartNPUCodes` +5(`80A18004`、`80CD8002`、`80CD8005`、`80CD8406`、`80F78000`)、`FreeRestartNPUCodes` +3(`4C49A008`、`81CA4E00`、`81CB8005`)、`RestartRequestCodes` +1(`80BB880D`)、`SubHealthFaultCodes` +1(`80E18406`)。注意 `80B18005`/`81618005`/`81718005`/`81B78005` 与已在表内的 `80B18009`/`81618009`/`81718009`/`81B78009` 是同族不同后缀,后缀 `...05` 一律归"不处理"。

  <details><summary>代码依据 component/ascend-device-plugin/build/faultCode.json</summary>

  ```diff
   "NotHandleFaultCodes":[
  -    "81B38010","81078607"
  +    "81B38010","81078607","4C2FA00D","80A58005","80B18005","81618005","81718005","81C38004","81C38009","81CD8005",
  +    "81B78005"
     ],
     "RestartRequestCodes":[
  -    "8131800A","80CB8000","8107800D"
  +    "8131800A","80CB8000","8107800D","80BB880D"
     ],
     "FreeRestartNPUCodes":[
  -    "80AD8009","81CB8003","81CB8009","80E21008"
  +    "80AD8009","81CB8003","81CB8009","80E21008","4C49A008","81CA4E00","81CB8005"
     ],
   "RestartNPUCodes":[
  -    "81B38009","81B78004"
  +    "81B38009","81B78004","80A18004","80CD8002","80CD8005","80CD8406","80F78000"
  ```
  </details>

- **ascend-clusterops-agent 的工具调用事件引入 `call_id`,修并行同名工具调用结果错位。** 后端 `RegistryTool._arun` / `LoadSkillTool._arun` 在发 `EVENT_TOOL_CALL` 前生成 `call_id = uuid4().hex`,`EVENT_TOOL_RESULT` 带同一个 id 回传;前端 `createAssistantTurn.addToolCall` 把 `callId` 存进 pending 队列,`setToolResult` 的匹配条件从 `item.name === name` 改为 `item.callId === callId && item.name === name`。此前同名工具并行调用时按名字取第一个 pending,结果会写到另一张工具卡上。

  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/chat/tool_control.py、agent-core/webui/views/chat.js</summary>

  ```diff
  -        await self._announce(EVENT_TOOL_CALL, {"name": self.name, "args": args})
  +        call_id = uuid4().hex
  +        await self._announce(EVENT_TOOL_CALL, {"call_id": call_id, "name": self.name, "args": args})
  @@
  -        await self._announce(EVENT_TOOL_RESULT, {"name": self.name, "output": output})
  +        await self._announce(EVENT_TOOL_RESULT, {"call_id": call_id, "name": self.name, "output": output})
  ```
  ```diff
  -      pending.push({ name: String((payload && payload.name) || ""), card: card });
  +      pending.push({ callId: payload && payload.call_id, name: String((payload && payload.name) || ""), card: card });
     setToolResult(payload) {
  -      const index = pending.findIndex((item) => item.name === name);
  +      const callId = payload && payload.call_id;
  +      const index = pending.findIndex((item) => item.callId === callId && item.name === name);
  ```
  </details>

- **9 个 go module 统一升 `golang.org/x/net` 到 v0.62.0 修 CVE-2026-78661 / CVE-2026-97045**,同批上移 `x/sync` v0.23.0→v0.24.0、`x/sys` v0.48.0→v0.49.0、`x/term` v0.46.0→v0.47.0、`x/text` v0.42.0→v0.43.0。注意 `ascend-for-volcano`、`ascend-faultdiag`、`ascend-clusterops-agent` 本期**未**在这批里(前者本期 go.mod 未动)。

  <details><summary>代码依据 component/ascend-device-plugin/go.mod(其余 8 个组件同形)</summary>

  ```diff
  -	golang.org/x/net v0.60.0 // indirect
  +	golang.org/x/net v0.62.0 // indirect
   	golang.org/x/oauth2 v0.36.0 // indirect
  -	golang.org/x/sync v0.23.0 // indirect
  -	golang.org/x/sys v0.48.0 // indirect
  -	golang.org/x/term v0.46.0 // indirect
  -	golang.org/x/text v0.42.0 // indirect
  +	golang.org/x/sync v0.24.0 // indirect
  +	golang.org/x/sys v0.49.0 // indirect
  +	golang.org/x/term v0.47.0 // indirect
  +	golang.org/x/text v0.43.0 // indirect
  ```
  </details>

### 后续发展方向 [AI]

- **故障处置表正在从"宽上报"收敛到"按码定动作",且"不处理"桶增长最快。** 依据:本期 19 条新码里 9 条进 `NotHandleFaultCodes`,而且是 `...8005` 后缀整族进"不处理"(同族 `...8009` 早已在表内走其他动作)。对我们产品的启示:若自家平台直接消费 device-plugin 上报的故障码做节点隔离,**这张表的分桶就是隔离策略的真实边界**,不能只按"有故障码即隔离";建议把 `faultCode.json` 的八个桶(NotHandle / RestartRequest / RestartBusiness / FreeRestartNPU / RestartNPU / SeparateNPU / PreSeparateNPU / SubHealthFault)作为版本化输入纳管,而不是硬编码。证据只覆盖 JSON 分桶本身,**未见**消费端(noded / 调度器)对新码的处理代码改动。
- **故障诊断侧在做"按日志源分层 + 并行化"的工程化改造,而非新增诊断能力。** 依据:BMC 预检规则整体下沉到 `BMCAppDumpParser`(基类退化空壳),PyMotor/vLLM 解析器改多进程 + 流式读 + 错误信息回传 `err_msg_dict`,新增的是 memcache/memfabric 日志格式而不是新故障算法。这意味着昇腾的 faultdiag 正在把"一个 parser 吃所有 BMC 日志"拆成"每种日志源一个 parser",大集群下的日志吞吐是明确瓶颈(`pool_size=len(file_list)`、流式 readline 都是为此)。对我们的启示:对标自研故障诊断时,**日志源注册表 + 每源独立 parser + 并行池**是可直接借用的结构;但注意它把"plog 时间窗 ∩ 日志时间窗"的事件二次过滤删掉了,事件时间范围约束变松,下游若依赖时间窗需自己兜。证据只覆盖 faultdiag 的 parser 层 diff,**未见** `MultiProcessJob` 自身实现与资源上限。
- **device-plugin 的交换机(Switch/UB fabric)故障态管理仍在补并发正确性,说明这条链路是近期新加且尚未稳定。** 依据:本期同时出现"快照化读 fault level map"与"新增回调式原子 `UpdateSwitchFaultCode`"两类修复,且注释明确写出"UpdateSwitchFaultLevel replaces the map instead of modifying it in place";`ascend_switch.go` 走 CGO `C.struct_LqDcmiEvent` 回调,事件是异步进来的。对我们的启示:多机 fabric 故障(超节点场景)上报路径是昇腾当前的工程风险区,做兼容性测试时应优先覆盖"故障与恢复事件并发到达"的时序。证据只覆盖 common + deviceswitch 两个文件,**未见** noded/调度器侧如何消费 `SwitchFaultInfo`。
- **测试覆盖出现与提交意图无关的净减少,建议把它当作质量信号跟踪。** 依据:`pod_failed_time_test.go` 整文件删除夹在 soft 策略修复提交里,被测函数未删。单次不足以成趋势,但它和 11 月以来频繁的"修复并发/策略选错节点"类提交叠在一起,提示 rescheduling 这块的回归防护在变薄。证据只覆盖本期一个文件的删除,**未见**是否有等价用例迁到 `task_test.go`。

## 本期无实质改动(折叠)

<details><summary>10 个 openFuyao 仓本期零新提交(HEAD 与 11-28 锚点相同)</summary>

- npu-operator(HEAD `ddcf0eb7`,tag v26.9.0)
- npu-container-toolkit(HEAD `c720a3b8`,tag v26.9.0)
- npu-driver-installer(HEAD `bd1b2a9e`,tag v26.9.0)
- vNPU(HEAD `21a52631`,tag v26.9.0)
- npu-node-provision(HEAD `717ef777`,tag v26.6.0)
- npu-dra-plugin(HEAD `4f20ad9b`,tag v26.9.0)
- npu-feature-discovery(HEAD `4ba6e58e`,tag v26.9.0)
- volcano-ext(HEAD `0f265f98`,tag v1.9.0)
- ub-network-device-plugin(HEAD `9cc5dbdd`,tag v26.9.0)
- ub-network-bandwidth-operator(HEAD `d4ee1a47`,无 tag)

openFuyao 侧已连续两期零提交(11-28、11-29),v26.9.0 发版后处于静默期。空壳仓待观察(仍只有 Initial commit,未纳入扫描):`equivalent-compute-unit`、`compute-fusion`。
</details>

## 盲区核对(每期必做)

- **不带 PATHPREFIX 的全量 compare**:36 文件,顶层目录分布 `component/` 34 + `docs/` 2,无前缀之外的代码目录被漏。
- **`contents/component?ref=master` 目录差集**:仓内 19 个 component 子目录与 PATHPREFIX 清单**完全一致,差集为空**(ascend-clusterops-agent / ascend-common / ascend-device-plugin / ascend-docker-runtime / ascend-dynamic-resource-allocation / ascend-faultdiag / ascend-faultdiag-online / ascend-for-volcano / ascend-operator / clusterd / container-manager / dpu-exporter / infer-operator / k8s-rdma-shared-dev-plugin / mindio / noded / npu-exporter / taskd / ub-host-device-cni)。
- **顶层目录清单**(差集视野之外,故单独核):`build / component / docker / docs / helm-deploy-tool / pre-commit / tests`,与 task 记录一致,无新增顶层目录。本期 `helm-deploy-tool/app/charts` 无改动。
- **feature 分支盲区**:此前跟踪的 `superpod-defrag`、`volcano-refactor` 两个分支经 `branches/{name}` 探测均已不存在(404),应已合入或删除。本期从 merge 提交标题可见的来源分支:`refactor/p1-call-id`、`opt_bmc_parser`、`lwb-master-dp`、`feat/add-18-fault-codes`、`fix/cve-1370-1371`、`feat/fd_benchmark`、`docs/issue-1350-rdma-list-guidance`。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=mind-cluster sha=04b63c71b163d86cc08817a3189dda6ba8d1dfa9 tag=v26.3.0-beta.2 scanned=2026-11-29 -->
<!-- ANCHOR repo=npu-operator sha=ddcf0eb7819df1c7c5dfe49270b1bb43754d87d0 tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=vNPU sha=21a52631996530ae84da9ca97eb469d9cab436f3 tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-11-29 -->
