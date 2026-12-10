# 昇腾算力栈 diff 雷达 2026-12-11

## 摘要
- **npu-exporter 的 NPU 唯一标识从 `vdie_id` 切到新标签 `uuid`,A5(950DT)上 `vdie_id` 直接留空**(!5514):所有带 `CardLabel` 的指标统一新增 `uuid` 标签;A2/A3 的 `uuid` 填 VDIE(与 `vdie_id` 同值),A5 填 DDIE 且 `vdie_id` 为空字符串,注释明确 `vdie_id` "deprecated / will be removed in a later version"。**按 `vdie_id` 关联卡的看板/告警在 A5 节点上会聚不到序列**。
- **`npu_chip_info_health_status` 新增 `status` 标签并细化为 Healthy/Warning/Alarm/Critical/Unknown,但"未定义健康码"的语义从不健康(0)变成未知(-1)**(!5561):原逻辑 `health != 0` 一律返回 UnHealthy,新逻辑只认 0/1/2/3,**其余码落 default 返回 Unknown**;Telegraf 侧该指标从主字段包里被摘出,改成一条独立带 `status` tag 的 measurement。同批新增 UB 端口指标 `npu_chip_info_decoded_fail_block_num`(udie/port 标签),并把 UB 采集改为**无条件并行**。
- **device-plugin 故障码表与频次故障清理做并发加固并修掉一处漏清理**(!5577):`faultTypeCode` 改 RWMutex + 先建副本后发布;`recoverFaultFrequencyMap` 从 `map[int32]string` 改 `map[int32]sets.String`(此前同一逻辑卡上多个频次故障会互相覆盖,只有最后一个的计数被清);`DelOnceFrequencyFault` 里 eventId 查不到时由 `return` 改 `continue`(此前一个脏 key 会让后面所有卡的频次缓存都不清)。另:`ascend-operator` 对 `huawei.com/npu`(A5 资源名)**不再注入 `HCCL_LOGIC_SUPERPOD_ID`**;taskd 消息改按来源分片保序。其余 10 个 openFuyao 仓本期无实质改动。

## 当日重要改变
- mind-cluster [API变更] npu-exporter 全量卡级指标新增 `uuid` 标签,`vdie_id` 标记弃用、A5 上为空。https://gitcode.com/Ascend/mind-cluster/commit/27a6d1e4ac568951a01f98dc894a2baaa0920000
- mind-cluster [API变更] `npu_chip_info_health_status` 新增 `status` 标签;未定义健康码从 0(不健康)改为 -1(未知);Telegraf 侧拆为独立 measurement,原主字段包里不再有该字段。https://gitcode.com/Ascend/mind-cluster/commit/33c2adecc3f953897ccc5dc9fa18dd0a1660f42b
- mind-cluster [新能力] 新增 UB 端口指标 `npu_chip_info_decoded_fail_block_num`(解码失败块数,hex 转十进制,带 udie/port 标签);UB 采集从"按 dcmi 探测时延决定是否并行"改为恒并行。https://gitcode.com/Ascend/mind-cluster/commit/33c2adecc3f953897ccc5dc9fa18dd0a1660f42b
- mind-cluster [行为变更] ascend-operator 对请求 `huawei.com/npu` 的 Pod 直接 `return`,不再注入 `HCCL_LOGIC_SUPERPOD_ID`(此前无论硬/软亲和都会注入算出的 logic superpod id)。https://gitcode.com/Ascend/mind-cluster/commit/7d21a790901172d7ce8efb878445c84e47df9268
- mind-cluster [行为变更] device-plugin 频次故障清理从"遇到脏 key 整体 return"改为跳过,并给 `faultFrequencyMap` 加锁;同一卡多个频次故障不再互相覆盖。https://gitcode.com/Ascend/mind-cluster/commit/eba79e52dcbc7596fd7f43e410461213d163835a
- mind-cluster [行为变更] 重复挂卡检测的 containerd/docker 事件订阅结束后会按 1s→30s 指数退避重订阅;此前流关闭后 `case err := <-errChan` 永远读到 nil,协程空转且不再处理任何容器事件(检测静默失效)。https://gitcode.com/Ascend/mind-cluster/commit/e18285046d441c1645019d2207c4464a09381401
- mind-cluster [架构方向] 顶层 `tests/` 被新的 `presmoke/` 取代,前冒烟用例按能力域重排,新增 a5 机型与 infer-operator 服务亲和传播等用例目录。https://gitcode.com/Ascend/mind-cluster/commit/1ee522f0be55218b31b8bbbbc3f11f985095dead
- mind-cluster [架构方向] `.gitcode/opensource-repo-layout.yaml` 从"排除 build/test"反转为**显式枚举 source 目录**,等于给出一份权威组件清单(含 `ascend-common/{api,cdi,common-utils,devmanager,enpumanager,faultdetection,rdma}`)。https://gitcode.com/Ascend/mind-cluster/commit/ac5172c41af21b12cf1d81a8695ea505bb5b7974

## mind-cluster: e57e2e6a -> 9390e066
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/e57e2e6a28aaf526f8be6f0cf5472f8804cd9195...9390e066bf16ddbb2d8148204eae68f52b842588 | tag: v26.3.0-beta.2(未变)| commits=40(19 实质 + 21 merge)| files=300(截断)| truncated=true
- 读取方式:helper 再次落 `__OVERVIEW__`,**原因仍是截断而非积压**。全量 compare 的 300 个文件里 264 个在 `component/clusterd`,全部来自版权头批量提交 `344daac8`(`chore: 源码文件头补充版权声明-part2`)与 `15888b74`,把文件位占满。因此对 19 个实质提交逐个做 `compare/{parent}...{sha}` 下钻(除 presmoke 重构外均未截断),逐文件读了 patch。两个版权提交用脚本筛非注释改动,只剩拼写修正(`whitin`→`within`、`faild`→`failed`、`swtiching`→`switching`)与形参改名 `datas`→`jobData`,无逻辑改动;part2 本身 300 文件截断,300 之后未看到(标题为 part2,推断同质)。

### AI 总结重点(源码 diff 为据)

#### 1. NPU 唯一标识改用 `uuid`,A5 走 DDIE 并弃用 `vdie_id`(!5514)

- **新增共享映射函数 `devmanager.GetDieTypeByDevType`**:A5(`Ascend910A5`)与资源名 `npu` 走 `dcmi.DDIE`,其余走 `dcmi.VDIE`。device-plugin 的 `getDieIDAnnotations` / `getNPUInfoConfigDirFromPod` / `getDieIDFromPhysicID` 三处本地 if 判断被替换为调用它,口径从"各处自判"下沉为一处。
  <details><summary>代码依据 component/ascend-common/devmanager/dietype.go(新增)</summary>

  ```diff
  +// Ascend 950DT (A5) no longer supports the VDIE interface, so DDIE is used instead;
  +// other device types use VDIE. devType accepts both the hardware type
  +// (api.Ascend910A5) and the device-plugin resource name (api.NPULowerCase).
  +func GetDieTypeByDevType(devType string) dcmi.DieType {
  +	if devType == api.Ascend910A5 || devType == api.NPULowerCase {
  +		return dcmi.DDIE
  +	}
  +	return dcmi.VDIE
  +}
  ```
  </details>

- **`HuaWeiAIChip` 新增 `UUID` 字段,`setVdieID` 改名 `setDieID`**:A2/A3 取 VDIE 并同时回填 `VDieID`(兼容);A5 取 DDIE,**`VDieID` 保持空**。
  <details><summary>代码依据 component/npu-exporter/collector/common/npu_collector.go + types.go</summary>

  ```diff
  -func setVdieID(chip *HuaWeiAIChip, dmgr devmanager.DeviceInterface) {
  -	vdieID, err := dmgr.GetDieID(chip.LogicID, dcmi.VDIE)
  +// A2/A3 generations use VDIE and also keep the deprecated vdie_id label for compatibility;
  +// A5 generation (950DT) uses DDIE and leaves vdie_id empty (to be removed in a later version).
  +func setDieID(chip *HuaWeiAIChip, dmgr devmanager.DeviceInterface) {
  +	dieType := devmanager.GetDieTypeByDevType(dmgr.GetDevType())
  +	dieID, err := dmgr.GetDieID(chip.LogicID, dieType)
   	...
  -	chip.VDieID = vdieID
  +	chip.UUID = dieID
  +	if dieType == dcmi.VDIE {
  +		chip.VDieID = dieID
  +	}
   }
  ```
  ```diff
  -	// VDieID the vdie id
  +	// VDieID the vdie id, deprecated on A5 (left empty), will be removed in a later version
   	VDieID string `json:"vdie_id"`
  +	// UUID the unique identifier of the chip, can be used as the NPU UUID.
  +	// A2/A3 generations fill it with the VDie ID, A5 generation fills it with the DDie ID.
  +	UUID string `json:"uuid"`
  ```
  </details>

- **`uuid` 进入公共 `CardLabel`**,因此所有卡级指标(含 vNPU 的 `getPodDisplayInfo`)标签集都变了;文档样例同步把每条 `npu_chip_info_*` 都加上了 `uuid="..."`。标签集变化本身对 Prometheus 是新序列,旧序列会断。
  <details><summary>代码依据 component/npu-exporter/collector/common/metrics_collector.go + constants.go</summary>

  ```diff
  -	npuUUID     = "vdie_id"
  +	npuUUID     = "vdie_id"
  +	uuid        = "uuid"
  ```
  ```diff
  -	CardLabel = []string{npuID, modelName, npuUUID, npuPCIEInfo, namespace, podName, cntrName}
  +	CardLabel = []string{npuID, modelName, npuUUID, npuPCIEInfo, uuid, namespace, podName, cntrName}
  ```
  </details>

#### 2. 健康状态分级:新增 `status` 标签,未定义码语义翻转(!5561)

- **`getHealth` 返回值从一个字符串改成 `(healthClass, statusLabel)` 两段**:0→Healthy/Healthy,1/2/3→UnHealthy + Warning/Alarm/Critical,**其余一律 Unknown**。此前 `health != 0` 就是 UnHealthy(样本值 0),现在 DCMI 返回 4 以上的未定义码会上报 **-1(Unknown)**,`== 0` 的不健康告警规则会漏。
  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_npu.go</summary>

  ```diff
  -func getHealth(logicID int32, dmgr devmanager.DeviceInterface) string {
  +func getHealth(logicID int32, dmgr devmanager.DeviceInterface) (healthClass string, statusLabel string) {
   	health, err := dmgr.GetDeviceHealth(logicID)
  -	if health != 0 {
  -		return colcommon.UnHealthy
  -	}
  -	return colcommon.Healthy
  +	switch health {
  +	case healthCodeHealthy:
  +		return colcommon.Healthy, colcommon.Healthy
  +	case healthCodeWarning:
  +		return colcommon.UnHealthy, colcommon.Warning
  +	case healthCodeAlarm:
  +		return colcommon.UnHealthy, colcommon.Alarm
  +	case healthCodeCritical:
  +		return colcommon.UnHealthy, colcommon.Critical
  +	default:
  +		return colcommon.Unknown, colcommon.Unknown
  +	}
   }
  ```
  </details>

- **Prometheus 侧该指标单独用 `cardLabelForHealthStatus = CardLabel + "status"` 建 Desc**(只有它多这个标签,其他指标不变);Telegraf 侧更关键:原来 `npu_chip_info_health_status` 是主 metric 字段包里的一个字段,**现在从主包里删除**,改为单独 `NewDeviceMetric` + `ExtraLabels{status}` 再发一条。按原行信息取该字段的 Telegraf 消费方会读不到。
  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_npu.go</summary>

  ```diff
  -	descHealthStatus  = colcommon.BuildDesc("npu_chip_info_health_status", "the npu health status")
  +	descHealthStatus = colcommon.BuildDescWithLabel("npu_chip_info_health_status", "the npu health status",
  +		cardLabelForHealthStatus)
  ```
  ```diff
  -		doUpdateTelegrafWithValidateNum(metric.Fields, descHealthStatus, float64(getHealthCode(cache.HealthStatus)), "")
   		...
   		ch <- metric
  +
  +		healthMetric := colcommon.NewDeviceMetric(cache.chip.LogicID)
  +		healthMetric.ExtraLabels = map[string]string{
  +			"status": cache.HealthStatusLabel,
  +		}
  +		doUpdateTelegrafWithValidateNum(healthMetric.Fields, descHealthStatus,
  +			float64(getHealthCode(cache.HealthStatus)), "")
  +		ch <- healthMetric
  ```
  </details>

- **`TelegrafMetric` 新增 `ExtraLabels map[string]string`,在 `buildTags` 里合并进 tag**,这是 Telegraf 通道第一次支持按指标附加自定义 tag(此前只有 device/vdev 两个固定 tag)。
  <details><summary>代码依据 component/npu-exporter/platforms/inputs/npu/npu.go + collector/common/types.go</summary>

  ```diff
  +	// ExtraLabels are additional tags merged with the default device tags.
  +	ExtraLabels map[string]string
  ```
  ```diff
   	tags := map[string]string{deviceTagKey: devTagValue + "-" + strconv.Itoa(int(data.DeviceID))}
   	if data.VDevID >= 0 {
   		tags[vDevTagKey] = strconv.Itoa(int(data.VDevID))
   	}
  +	for key, value := range data.ExtraLabels {
  +		tags[key] = value
  +	}
  ```
  </details>

#### 3. UB 端口新增解码失败块数指标,UB 采集改恒并行(!5561 同批)

- **新增 `npu_chip_info_decoded_fail_block_num`**:逐 (udie, port) 调 `hccn.GetUBPortInfo` 取 `decoded_fail_block_num` 字段,**原始值是十六进制字符串,去 `0x` 前缀后按 16 进制解析成十进制上报**;刻意不走 `doUpdateMetric`,因为后者把 `math.MaxInt32` 当采集失败改写成 -1,而 `0x7fffffff` 是该指标的合法值。
  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_ub.go</summary>

  ```diff
  +func getDecodedFailBlockNum(logicID int32, udie, port int) (uint64, bool) {
  +	rawValue, err := getDecodedFailBlockNumRaw(logicID, udie, port)
  +	...
  +	hexValue := strings.TrimPrefix(strings.TrimSpace(rawValue), "0x")
  +	value, err := strconv.ParseUint(hexValue, hexBase, colcommon.BitSize)
  ```
  ```diff
  +		// Do not use doUpdateMetric here: it treats math.MaxInt32 as a collection failure and
  +		// rewrites it to -1, while 0x7fffffff is a valid value of decoded_fail_block_num.
  +		ch <- prometheus.NewMetricWithTimestamp(timestamp,
  +			prometheus.MustNewConstMetric(decodedFailBlockNumDesc, prometheus.GaugeValue,
  +				float64(info.Value), extendedLabel...))
  ```
  </details>

- **`UbCollector.IsParallel` 恒返回 true**:原逻辑按"dcmi 不支持 或 单次探测时延 > 阈值"才并行,现在因为新指标每个端口都要起一次 `hccn_tool`,串行会拖垮整组 UB 指标,所以无条件一卡一协程(探测仍跑,只为缓存 `DcmiSupported`)。
  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_ub.go</summary>

  ```diff
  -// IsParallel probes dcmi and measures latency. Returns true (parallel) if:
  -// - dcmi is not supported (falls back to slow HCCN shell commands), or
  -// - dcmi is supported but single call latency > 10ms (too slow for single goroutine).
  +// IsParallel always runs UB collection in parallel, one goroutine per chip.
  +// The decoded_fail_block_num collection invokes hccn_tool for every port, so
  +// serial collection would slow down the whole UB metrics group.
   func (c *UbCollector) IsParallel(n *colcommon.NpuCollector) bool {
   	supported, elapsed := probeUbDcmi(n)
   	c.DcmiSupported = supported
  -	parallel := !c.DcmiSupported || elapsed > colcommon.DcmiProbeLatencyThreshold
  -	return parallel
  +	return true
   }
  ```
  </details>

#### 4. device-plugin 故障码表并发加固 + 频次故障漏清理修复(!5577)

- **`faultTypeCode` 改为"先构造副本、再加锁整体替换"**,读侧 `GetFaultTypeByCode` / `GetNetworkFaultTypeByCode` 先 RLock 拷一份快照再 switch。顺带**删掉了读侧的懒加载**:原先 `GetNetworkFaultTypeByCode` 发现码表为空会就地 `LoadFaultCodeFromFile()`,失败则返回 PreSeparateNPU;现在不再在读路径上碰文件 IO。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/common/fault_code.go</summary>

  ```diff
  -	faultTypeCode = FaultTypeCode{}
  +	// faultTypeCode and its slices are immutable after publication.
  +	faultTypeCode     = FaultTypeCode{}
  +	faultTypeCodeLock sync.RWMutex
  ```
  ```diff
  -	faultTypeCode = FaultTypeCode{
  +	newFaultTypeCode := FaultTypeCode{
   	...
  -	mappingChipFaultToNetworkFaultCodesSupport()
  -	mappingChipFaultToNetworkFaultCodesNotSupport()
  +	mappingChipFaultToNetworkFaultCodesSupport(&newFaultTypeCode)
  +	mappingChipFaultToNetworkFaultCodesNotSupport(&newFaultTypeCode)
  +	faultTypeCodeLock.Lock()
  +	faultTypeCode = newFaultTypeCode
  +	faultTypeCodeLock.Unlock()
  ```
  ```diff
  -	if len(faultTypeCode.NotHandleFaultCodes) == 0 && len(faultTypeCode.PreSeparateNPUNetworkCodes) == 0 {
  -		if err := LoadFaultCodeFromFile(); err != nil {
  -			return PreSeparateNPU
  -		}
  -	}
  +	faultTypeCodeLock.RLock()
  +	currentFaultTypeCode := faultTypeCode
  +	faultTypeCodeLock.RUnlock()
  ```
  </details>

- **`recoverFaultFrequencyMap` 从 `map[int32]string` 改 `map[int32]sets.String`**:一张卡上同时命中多个频次故障时,旧实现后写的 eventId 覆盖前一个,周期末只清理了最后那个故障的频次缓存,其余故障的计数残留 → 下一周期更容易被误判为"频次超限"而升级隔离。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/common/fault_code.go</summary>

  ```diff
  -	recoverFaultFrequencyMap = make(map[int32]string, GeneralMapSize)
  +	recoverFaultFrequencyMap = make(map[int32]sets.String, GeneralMapSize)
  ```
  ```diff
  -		recoverFaultFrequencyMap[logicId] = eventId
  +		if recoverFaultFrequencyMap[logicId] == nil {
  +			recoverFaultFrequencyMap[logicId] = sets.NewString()
  +		}
  +		recoverFaultFrequencyMap[logicId].Insert(eventId)
  ```
  </details>

- **`DelOnceFrequencyFault` 的错误处理从 `return` 改 `continue`,并整体放进 `faultFrequencyMapLock` 临界区**,日志挪到锁外发。旧实现里只要有一个 eventId 在 `faultFrequencyMap` 里找不到,整轮清理直接中止,后面所有逻辑卡的频次缓存都不清;且遍历 `faultFrequencyMap` 时根本没持锁。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/common/fault_code.go</summary>

  ```diff
  -	for logicId, eventId := range recoverFaultFrequencyMap {
  -		frequencyCache, ok := faultFrequencyMap[eventId]
  -		if !ok {
  -			hwlog.RunLog.Warnf("eventId %v is not exist in faultFrequencyMap %v", eventId, faultFrequencyMap)
  -			return
  -		}
  -		frequencyCache.Frequency[logicId] = make([]int64, 0, frequencyCache.Times)
  -	}
  -	recoverFaultFrequencyMap = make(map[int32]string, GeneralMapSize)
  +	func() {
  +		faultFrequencyMapLock.Lock()
  +		defer faultFrequencyMapLock.Unlock()
  +		for logicId, eventIds := range recoverFaultFrequencyMap {
  +			for eventId := range eventIds {
  +				frequencyCache, ok := faultFrequencyMap[eventId]
  +				if !ok {
  +					results = append(results, clearResult{eventId: eventId})
  +					continue
  +				}
  +				frequencyCache.Frequency[logicId] = make([]int64, 0, frequencyCache.Times)
  +				results = append(results, clearResult{logicId: logicId, cleared: true})
  +			}
  +		}
  +		recoverFaultFrequencyMap = make(map[int32]sets.String, GeneralMapSize)
  +	}()
  ```
  </details>

- `faultSeverityMap` 补 `faultSeverityMapLock`(写在 `DoSaveDevFaultInfo`、读在 `getFaultTypeBySeverity`),此前是裸 map 并发读写。

#### 5. 启动与清理时序加固:dlsym 空指针、informer 赋值顺序、reconcile 首轮延迟(!5577 同批)

- **`ascend_switch.go` 的 cgo 包装引入 `CALL_FUNC` 宏,先判函数指针是否为 NULL 再调**。此前 `dcmi_init_lq` 等直接 `return lq_dcmi_init_func()`,`.so` 里没有该符号(旧驱动/裁剪版本)时是空指针调用 → 进程段错误;现在返回 `FUNCTION_NOT_FOUND`。这条路径是 A5 的 deviceswitch(交换机侧故障订阅)。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/device/deviceswitch/ascend_switch.go</summary>

  ```diff
  +    #define CALL_FUNC(name, ...) if (name##_func == NULL) { return FUNCTION_NOT_FOUND; } return name##_func(__VA_ARGS__);
   	static int dcmi_init_lq(){
  -		return lq_dcmi_init_func();
  +		CALL_FUNC(lq_dcmi_init)
   	}
   	static int lq_dcmi_get_fault_info(unsigned int listLen, unsigned int *eventListLen, struct LqDcmiEvent *eventList){
  -		return lq_dcmi_get_fault_info_func(listLen,eventListLen,eventList);
  +		CALL_FUNC(lq_dcmi_get_fault_info, listLen, eventListLen, eventList)
   	}
  ```
  </details>

- **Pod informer:`ki.PodInformer = podInformer` 移到 `factory.Start()` 之前**。原顺序下 informer 已经开始跑、事件回调里会调 `ki.FlushPodCacheNextQuerying()`,而 `ki.PodInformer` 还没赋值 → 启动瞬间的事件可能撞上空指针/未初始化状态。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/kubeclient/cur_node_informer.go</summary>

  ```diff
  -	factory.Start(make(chan struct{}))
  -
   	ki.PodInformer = podInformer
  +	factory.Start(make(chan struct{}))
  ```
  </details>

- **带外复位循环里补 `ctx.Err()` 检查**:进程退出时不会继续对剩余设备逐个下发 out-band reset。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/plugin/builtin/outband_reset_plugin.go</summary>

  ```diff
   	for _, dev := range deviceList {
  +		if err := ctx.Err(); err != nil {
  +			return err
  +		}
   		if err := p.resetDeviceOutBand(dev.LogicID); err != nil {
  ```
  </details>

- **enpu(软切分)manager 的孤儿分配回收从"启动立刻跑一轮"改为"先等 30s 再跑"**,注释同步改写。含义是启动瞬间的分配状态不可信(Pod 缓存/设备注册未就绪),立刻 reconcile 会把正常分配误判成孤儿。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/server/enpu_reconcile.go</summary>

  ```diff
  -// reconcilePeriodically runs immediately and then reconciles until the context is canceled.
  +// reconcilePeriodically waits for the first interval before reconciling until the context is canceled.
   	for {
  -		if err := m.reconcileAllocations(ctx, kubeClient); err != nil && ctx.Err() == nil {
  -			hwlog.RunLog.Warnf("reconcile enpu-manager allocations: %v", err)
  -		}
   		select {
   		case <-ctx.Done():
   			return
   		case <-ticker.C:
   		}
  +		if ctx.Err() != nil {
  +			return
  +		}
  +		if err := m.reconcileAllocations(ctx, kubeClient); err != nil && ctx.Err() == nil {
  +			hwlog.RunLog.Warnf("reconcile enpu-manager allocations: %v", err)
  +		}
   	}
  ```
  </details>

#### 6. 重复挂卡检测:容器事件流断开后指数退避重订阅(!5541)

- **`WatchContainerEvents` 外层加重订阅循环,内层拆出 `watchEvents` 并改用 `v, ok := <-ch` 读通道**。containerd/docker 结束订阅的方式是"发最后一个 error 然后关 channel",旧实现 `case err := <-errChan { if err != nil { log } }` 在 channel 关闭后会**无限读到 nil 并打空转**,同时再也收不到容器事件 —— 重复挂卡检测(duplicatedetector)从此静默失效。新实现 `ok==false` 即返回错误,外层按 `initialResubscribeDelay=1s` → `maxResubscribeDelay=30s` 翻倍退避重新 Subscribe。docker 侧顺带把事件分发抽成 `handleEvent`。
  <details><summary>代码依据 component/ascend-device-plugin/pkg/duplicatedetector/containerruntime/containerd_client.go + interface.go</summary>

  ```diff
  +	delay := initialResubscribeDelay
  +	for {
  +		eventChan, errChan := c.client.EventService().Subscribe(ctx, ...)
  +		err := c.watchEvents(ctx, eventChan, errChan, handler)
  +		if ctx.Err() != nil {
  +			return
  +		}
  +		hwlog.RunLog.Warnf("containerd event stream is terminated: %v, retry in %s", err, delay)
  +		select {
  +		case <-ctx.Done():
  +			return
  +		case <-time.After(delay):
  +		}
  +		delay = min(delay*2, maxResubscribeDelay)
  +	}
  ```
  ```diff
  -		case err := <-errChan:
  -			if err != nil {
  -				hwlog.RunLog.Warnf("error receiving event: %v", err)
  -			}
  +		case envelope, ok := <-eventChan:
  +			if !ok {
  +				return errors.New("containerd event channel is closed")
  +			}
  +			c.handleEvent(envelope, handler)
  +		case err, ok := <-errChan:
  +			if !ok || err == nil {
  +				return errors.New("containerd event subscription is terminated")
  +			}
  +			return fmt.Errorf("containerd event subscription is terminated: %w", err)
  ```
  ```diff
  +	initialResubscribeDelay = time.Second
  +	maxResubscribeDelay     = 30 * time.Second
  ```
  </details>

#### 7. ascend-operator:A5 资源名不再注入 HCCL_LOGIC_SUPERPOD_ID(!5563)

- **`addHcclSuperPodIdEnv` 对 `api.HuaweiNPU`(= `huawei.com/npu`,A5/950 系列的统一 NPU 资源名)提前 `return`**。改动前:非软亲和时所有 NPU 资源名都注入算出的 `superPodId`;软亲和时 `huawei.com/npu` 注入**具体数值**、其他资源名走 `addEnvValueForSoftStrategy`。改动后 `huawei.com/npu` 两种策略下都**完全不设该环境变量**,其余资源名在软亲和下仍走 soft 分支。说明 A5 上的 logic superpod id 不再由 operator 按 `rank/spBlock/chipsPerNode` 推算下发(推算值与 UB 超节点实际拓扑不一致时会让 HCCL 建环失败)。
  <details><summary>代码依据 component/ascend-operator/pkg/controllers/v1/env.go</summary>

  ```diff
   	for name, res := range pod.Spec.Containers[index].Resources.Requests {
   		if !commonutils.IsNPUResourceName(string(name)) {
   			continue
   		}
  +		if string(name) == api.HuaweiNPU {
  +			hwlog.RunLog.Debugf("pod<%s> request %v, skip set %s", pod.Name, name, hcclSuperPodLogicId)
  +			return
  +		}
   		...
  -		if string(name) == api.HuaweiNPU {
  -			addEnvValue(pod, hcclSuperPodLogicId, superPodId, index)
  -		} else {
  -			addEnvValueForSoftStrategy(pod, hcclSuperPodLogicId, index)
  -		}
  +		addEnvValueForSoftStrategy(pod, hcclSuperPodLogicId, index)
   		break
   	}
  ```
  </details>

#### 8. taskd:消息按来源分片保序,Agent 注册时机与超时计数修复(!5575 / !5601)

- **消息处理从"100 个无差别消费协程抢同一队列"改为"100 个分片,按 `fnv32(Src.Role + Src.ServerRank) % 100` 路由"**,每片一个 worker + 1024 缓冲;同时 **receiver 从 100 个协程收缩为 1 个**,注释点明单协程入队是分片保序的前提。此前同一个 agent 先后发的两条消息会被不同协程并发处理,顺序不保证(例如"重启次数上报"与"状态变更"倒序)。
  <details><summary>代码依据 component/taskd/taskd/go/framework_backend/manager/application/msghandler.go + const.go</summary>

  ```diff
  +// ProcessShardNum message processing shard number, messages from the same source
  +// are routed to one shard and processed in order
  +const ProcessShardNum = 100
  +const ProcessShardBuffer = 1024
  ```
  ```diff
   func (mhd *MsgHandler) process(ctx context.Context) {
  -	for i := 0; i < constant.RequestChanNum; i++ {
  -		go mhd.processOne(ctx)
  -	}
  +	shards := make([]chan storage.BaseMessage, constant.ProcessShardNum)
  +	for i := range shards {
  +		shards[i] = make(chan storage.BaseMessage, constant.ProcessShardBuffer)
  +		go mhd.processShard(ctx, shards[i])
  +	}
   	...
  +			shardIdx := shardIndexOf(msg.Header.Src.Role+msg.Header.Src.ServerRank, len(shards))
  ```
  ```diff
   func (mhd *MsgHandler) receiver(tool *net.NetInstance, ctx context.Context) {
  -	for i := 0; i < constant.RequestChanNum; i++ {
  -		go mhd.receiveGoroutine(tool, ctx)
  -	}
  +	// single receive goroutine keeps the enqueue order of messages from the
  +	// same source, which is the precondition of the shard-based ordering
  +	go mhd.receiveGoroutine(tool, ctx)
   }
  ```
  </details>

- **Python 侧把 `msg_manager.register()` 从 `init_message_manager`(网络初始化时)挪到 `BaseAgent.register_to_manager()`,由 ms/pt agent 在 `start_worker` 首次上报业务消息之前显式调用** —— 注册与首条业务消息的先后被固定下来。**同一提交里还补了 `time_use += 1`**:原 `start_worker` 的等待循环计数器从不自增,`INIT_TIMEOUT` 永远触发不了,worker 起不来时会无限挂着而不是抛 `RuntimeError`。
  <details><summary>代码依据 component/taskd/taskd/python/framework/agent/{base_agent/agent_network.py,base_agent/base_agent.py,pt_agent/pt_agent.py}</summary>

  ```diff
  -    msg_manager.register(network_config.pos.server_rank)
       msg_manager.receive_message()
  ```
  ```diff
  +    def register_to_manager(self):
  +        """Register agent to taskd manager, must be called before reporting any business message."""
  +        msg_manager = get_message_manager()
  +        msg_manager.register(self.network_config.pos.server_rank)
  ```
  ```diff
       def start_worker(self):
           time_use = 0
  +        self.register_to_manager()
           self.send_message_to_manager('STATUS', constants.RESTARTTIMESCODE, ...)
           ...
           time.sleep(1)
  +            time_use += 1
               if time_use > constants.INIT_TIMEOUT:
                   raise RuntimeError("start_worker timeout")
  ```
  </details>

- **节点地址允许域名/主机名**:`pre_handle_ip` 对非字面量 IP 不再返回 `ValueError`,而是原样透传,交给 Go 侧 `utils.IsHostValid -> CheckDomain` 校验;测试用例从"非法格式应报错"改成"透传"。副作用是 `192.168.1` 这类**残缺 IP 也不再在 Python 层被拦下**,全部依赖 Go 侧域名校验兜底。
  <details><summary>代码依据 component/taskd/taskd/python/utils/ip/ip.py</summary>

  ```diff
       except ValueError:
  -        return "", ValueError(f"invalid IP address: {address}")
  +        # Not a literal IP. Pass it through as a hostname/domain; the Go
  +        # side (utils.IsHostValid -> CheckDomain) validates domains.
  +        return ip_str, None
  ```
  </details>

#### 9. Helm 纳管 16 个 NAD 实例(!5539)

- `helm_tool.sh` 的 `component_k8s-rdma-shared-dev-plugin` 里按 `ens{0..3}f{0..3}` 双层循环注册 16 个 `network-attachment-definition`(命名空间 `default`)为 helm 元数据。与 11-28 那期发现的 "chart 里新增 `nad.yaml`" 是同一条主线:RDMA/UB 网络的 NAD 由 Helm 统一纳管、卸载时可一并回收,而不是手工 apply 裸 YAML。
  <details><summary>代码依据 helm-deploy-tool/build/helm_tool.sh</summary>

  ```diff
   component_k8s-rdma-shared-dev-plugin() {
       ...
  +    for port in 0 1 2 3; do
  +        for func in 0 1 2 3; do
  +            add_helm_meta network-attachment-definition ens${port}f${func} default
  +        done
  +    done
   }
  ```
  </details>

#### 10. clusterops-agent:对话式运维的 HTTP API 契约首次成表(!5558)

- 文档补齐了 Agent Core 的 **HTTP API 总表与双监听面划分**:`POST /diag`、`GET /tools`、`POST /tools/{name}` 主入口是 **9700(集群内 CLI,`kubectl ascend_diag` 封装的就是 `/diag`)**;`POST /chat/stream`、`POST /api/v1/auth/check`、`GET /ui` 只在**业务面 30443(NodePort,容器侧 9743,HTTPS)**提供,9700 上返回 404。对话接口是 SSE 流,`Authorization: Bearer <共享 WebUI token>`,事件序列 `start → (token* | tool_call→tool_result)* → done`,失败轮次在 `done` 前多一个 `error`;`session_id` 相同复用同一份会话记忆;单轮超时 1800s,单条工具结果超 9000 字符截断,超速率返 429、链路未初始化返 503。注意这是**文档提交,不是代码提交**,契约细节以文档为据。
  <details><summary>代码依据 docs/zh/scheduling/06_api/20_clusterops_agent.md</summary>

  ```diff
  +**表4**  HTTP API总表
  +| 方法 | 路径 | 监听面 | 接口 |
  +| POST | `/diag` | 9700（CLI，集群内） | 诊断接口 |
  +| GET | `/tools` | 9700（CLI，集群内） | 工具能力发现 |
  +| POST | `/tools/{name}` | 9700（CLI，集群内） | 工具统一执行 |
  +| POST | `/chat/stream` | 30443（对外，容器侧9743） | 对话接口 |
  +| POST | `/api/v1/auth/check` | 30443（对外，容器侧9743） | token校验 |
  +| GET | `/ui` | 30443（对外，容器侧9743） | WebUI界面入口 |
  ```
  </details>

#### 11. 文档订正两处实操口径(!5506)

- **Helm 卸载顺序颠倒过来**:先 `helm uninstall mindcluster`(应用组件)再 `helm uninstall mindcluster-crds`(CRD)。按旧文档先删 CRD,会在控制器仍在运行时移除 CRD,残留 CR/finalizer 卡住卸载。
- **调度流程 1 的步骤 6/7/8 重排**:device-plugin 从 Pod Annotations 读挂载信息并回写修正,发生在 **kubelet 调 Allocate 之后**(原文档排在之前);同时第 4 步明确 Volcano 计算可用芯片的输入里**包含 Pod 信息**(不只是节点信息 + ConfigMap)。
  <details><summary>代码依据 docs/zh/scheduling/03_installation_guide/02_installation/00_helm_installation.md + 04_usage/03_basic_scheduling/02_*.md</summary>

  ```diff
  -    helm uninstall mindcluster-crds # 卸载CRD
       helm uninstall mindcluster      # 卸载应用组件
  +    helm uninstall mindcluster-crds # 卸载CRD
  ```
  ```diff
  -    4. Volcano组件通过节点信息和ConfigMap信息计算当前可用的昇腾AI处理器。
  +    4. Volcano组件通过节点信息、Pod信息和ConfigMap信息计算当前可用的昇腾AI处理器。
  -    6. 在每个信息上报周期，Ascend Device Plugin从Pod的Annotations中读取芯片的挂载信息……
  -    7. kubelet监测到有Pod调度到自己所在节点，调用Ascend Device Plugin的Allocate函数挂载NPU设备。
  +    6. kubelet监测到有Pod调度到自己所在节点，调用Ascend Device Plugin的Allocate函数挂载NPU设备。
  +    8. 在每个信息上报周期，Ascend Device Plugin从Pod的Annotations中读取芯片的挂载信息……
  ```
  </details>

#### 12. 工程面:前冒烟重构为 `presmoke/`、扫描范围改白名单、docker CVE

- **顶层 `tests/` 被 `presmoke/` 取代**(`1ee522f0`,前 300 文件里 275 个是 added)。`presmoke/cases` 下的能力域目录等于一份官方能力矩阵:`affinity_scheduling`、`hierarchical_scheduling`、`tidal_scheduling`(潮汐)、`compute_partitioning`(算力切分)、`elastic_training` / `elastic_scaling`、`checkpoint_acceleration`、`fault_detection` / `fault_recovery`、`inference_fault_rescheduling`、`container_snapshot`、`device_discovery`、`resource_monitoring`、`component_startup` / `component_apply` / `component_performance`、`ascend_operator_collective_communication`、`basic_training` / `basic_inference` / `basic_scheduling`。新增的用例目录里出现 `affinity_scheduling/a5/{chip1,chip4,chip8}_node8_affinity`、`a5/chip8_node8_ra64_sp_affinity`、`a5/infer_operator_custom_service_affinity`、`a3/infer_operator_service_affinity_propagation` —— A5 亲和与 infer-operator 服务亲和传播进入冒烟基线。
- **`.gitcode/opensource-repo-layout.yaml` 从黑名单反转为白名单**(`ac5172c4`,224 行):不再是"排除 build/test",而是逐条声明 `type: source` 的目录。顺带暴露了 `ascend-common` 的内部结构:`api / cdi / common-utils / devmanager / enpumanager / faultdetection / rdma`(`enpumanager` = 软切分 eNPU 管理,`cdi` = CDI 设备注入,`rdma`)。注意该白名单里**没有** `ascend-clusterops-agent`、`ascend-faultdiag`、`ascend-faultdiag-online` 的 source 目录,与旧黑名单里曾出现过这几个组件不一致,原因未在 diff 中说明。
- **CVE 修复**:`ascend-device-plugin` 与 `container-manager` 的 `go.mod` 把 `github.com/docker/docker` 升到 `v25.0.19`(CVE-2026-92542),`bd66e450`。
- 其余为版权头/LICENSE 占位符替换(`316b3604`、`15888b74`、`344daac8`)、CI 版本号映射与流水线并发度(`68084914`、`af8feaa2`)、faultdiag 解析器依赖顺序测试用例(`31ad1ce9`)、docs 行内注释清理(`487c288f`),无逻辑改动。

### 后续发展方向 [AI]
- **A5(950 系列)正在把"超节点身份"的解释权从控制面收回到硬件/HCCL 侧**。证据链有两条:`huawei.com/npu` 不再被注入 `HCCL_LOGIC_SUPERPOD_ID`(env.go 提前 return),以及唯一标识从 VDIE 换成 DDIE(`GetDieTypeByDevType`)。方向是 operator 少算、少下发,改由芯片/驱动自报。证据只覆盖 operator 注入路径与 die 类型映射,**没看到 HCCL 侧或 noded/clusterd 怎么拿到替代值**,这条链的下游未验证。
- **监控面在为 A5 + UB 重做"卡身份 + 健康分级 + 链路质量"三件套,且正在发生破坏性标签变更**。`uuid` 替代 `vdie_id`、`status` 标签入 `health_status`、`decoded_fail_block_num` 新增,都在同两天内落地。对接方(我们产品若直采 npu-exporter)需要同时适配:按 `uuid` 关联卡、按 `status` 而不是只按样本值判级别、Telegraf 通道里 `health_status` 变成独立 measurement。证据覆盖 exporter 的 collector/types/platforms 三层与两份 API 文档,**未覆盖 WebUI/clusterd 侧消费这些标签的代码**,改名的下游影响范围未核。
- **device-plugin 这一期是清一色"把 2025 年遗留的并发与生命周期缺陷补齐"**,不是新功能:码表双缓冲发布、频次故障清理修复、dlsym 空指针保护、informer 赋值顺序、reset 响应 ctx、enpu reconcile 延迟首轮。集中度(一个提交 10 个文件覆盖 5 个子系统)和 `codex/device-plugin-quality` 的分支名都指向一次有组织的质量整治。对我们的启示:同类"长期在线 + cgo 调驱动"的 agent,这六类缺陷值得照单自查 —— 尤其"订阅流关闭后读 nil 空转"(duplicatedetector)和"读路径懒加载配置文件"(fault_code)这两种形态。证据只覆盖本期 diff,**不知道整治计划还剩哪些项**。
- **UB fabric 的交付正在从"裸 YAML + 手工 apply"收进 Helm**(16 个 NAD 纳管,接 11-28 的 `nad.yaml`)。ens{0..3}f{0..3} 的硬编码说明当前仍假定固定网卡命名,**没看到按节点实际网卡发现动态生成 NAD 的代码**。
- **`presmoke/` 的能力矩阵是本期信息密度最高的"路线图替代品"**:`tidal_scheduling`、`container_snapshot`、`compute_partitioning`、`inference_fault_rescheduling` 这些目录名对应的能力,在 `component/` 的代码 diff 里本期都没有动静。它们是冒烟基线里已存在的能力域,**只说明"有用例在跑",不等于本期有代码变更** —— 作为后续几期的观察清单。

## 盲区核对(本期必做项)
- **PATHPREFIX × `component/` 差集:空**。`contents/component?ref=master` 返回 19 个目录,与命令里的 19 个前缀完全对齐。
- **不带 PATHPREFIX 的全量 compare:本期触及的顶层目录为 `component/`(295)、`.gitcode/`(4)、`LICENSE`(1)**,但该列表被 300 文件截断;按单提交下钻另见 `docs/`、`helm-deploy-tool/`、**`presmoke/`**。
- **顶层目录清单已变化**(git trees/master):现为 `.devcontainer / .gitcode / .gitee / build / component / docker / docs / helm-deploy-tool / pre-commit / presmoke`。相比上期记录的 `build / component / docker / docs / helm-deploy-tool / pre-commit / tests`,**`tests` 已被 `presmoke` 取代**,另新增 `.devcontainer`、`.gitee`。`presmoke` 是第六次 PATHPREFIX 盲区,但它单次重构就 300 文件,纳入前缀会挤掉代码 hunk 的 patch 槽位,**结论:不纳入 PATHPREFIX,改为每期用 `contents/presmoke/cases` 目录清单看能力域增减**(已记入 task 文档)。
- **空壳仓实查(不沿用上期结论)**:`openFuyao/compute-fusion` 的 `commits?per_page=5` 今天仍只返回 1 条 `f436b50974 Initial commit (2026-10-23)`,**仍为空壳,不纳管**。
- **openFuyao 组织清单复核**(上次 2026-11-23,本期重跑 `orgs/openFuyao/repos` 三页,共 130 个仓)。表内 11 仓均在。新发现的相邻候选与判定:
  - `kae-device-plugin` / `kae-driver-installer` / `kae-operator`:鲲鹏 KAE 加速器的"驱动容器化 + device plugin + operator"三件套,与昇腾栈**同构**,对我们做多厂商底座有参考价值;但最新提交分别是 2026-09-16 / 2026-05-27 / 2026-09-20,**半年无实质推进,且非昇腾 NPU,不纳入周期扫描**(值得单次通读一遍架构)。
  - `many-core-orchestrator`(活跃,12-10):README 自述是"众核混部抗干扰隔离与调度优化",采 LLC/Bio 延迟/PSI 微架构指标驱动 Volcano 干扰感知调度 + Kata 虚机隔离。属 **CPU 混部**,不是昇腾算力栈,按 task 边界**不纳入**。
  - `ubs-k8s-enable`(活跃,12-10)、`ub-ssu-csi`(11-26):UB 使能与 UB 存储 CSI,偏存储/共享内存面,**不纳入**本 task(本 task 的 UB 只管 fabric 侧 device-plugin / 带宽 operator)。
  - `vllm-ascend`:昇腾上的推理引擎,按边界归 `ai-infra-ecosystem` / `openfuyao-weekly`,**不纳入**。
- **已知盲区(未变)**:GitCode compare 只跟默认分支,各仓 feature 分支上的开发整体漏掉;`344daac8` 版权提交自身 300 文件截断,其 300 之后的文件未核(标题为 part2,按同质推断)。

## 本期无实质改动(折叠)
<details><summary>11 个仓(含 1 个仅 README 改名)</summary>

- `ub-network-device-plugin`:2 个提交(`!68`),**仅把 `README-zh.md` 重命名为 `README.md`**,0 行内容变更,无代码改动。
- `npu-operator`:无新提交(HEAD 仍 `67d74beb`)
- `npu-container-toolkit`:无新提交(`c720a3b8`)
- `npu-driver-installer`:无新提交(`bd1b2a9e`)
- `vNPU`:无新提交(`4bfe84fd`)
- `npu-node-provision`:无新提交(`717ef777`)
- `npu-dra-plugin`:无新提交(`4f20ad9b`)
- `npu-feature-discovery`:无新提交(`4ba6e58e`)
- `volcano-ext`:无新提交(`0f265f98`)
- `ub-network-bandwidth-operator`:无新提交(`d4ee1a47`)
- `equivalent-compute-unit`:无新提交(`25666bcf`)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-11 -->
<!-- ANCHOR repo=mind-cluster sha=9390e066bf16ddbb2d8148204eae68f52b842588 tag=v26.3.0-beta.2 scanned=2026-12-11 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=npu-operator sha=67d74bebc19accfa7891f3882491011bab249a1e tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-11 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=b7139a93f914c5474d50cc99c21f8766cc0e71e3 tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-11 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-11 -->
