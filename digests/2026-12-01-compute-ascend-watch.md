# 昇腾算力栈 diff 雷达 2026-12-01

## 摘要
- **npu-exporter 新增 UB 端口指标 `decoded_fail_block_num`**(UnifiedBus 链路解码失败块计数,按 `udie`/`port` 二维标签逐端口上报),并为此把 `UbCollector.IsParallel()` 从"探测 dcmi 延迟后自适应"**硬改成恒为 true**——新指标每个端口都要起一次 `hccn_tool`,串行会拖垮整个 UB 指标组。Prometheus 与 Telegraf 两条出口都**刻意绕开 `-1` 采集失败哨兵**,因为 `0x7fffffff` 是该指标的合法取值。
- **ascend-device-plugin 修掉满卡任务 `huawei.com/AscendReal` 卡数不符的 BUG**:开了 Volcano 但整节点独占(申请卡数 == 全节点卡数、PresetVDevice、非软切分)时,`Allocate` 原先直接跳过 `useVolcano()`,而那是唯一写 `klt2RealDevMap` 的路径,导致上一个 Pod 的**陈旧映射被复用**写进 AscendReal 注解;现在该分支把 klt/real 设备对攒起来,循环后补一次 `updatePresetAllocMap()` 刷成恒等映射。
- **盲区三核对全部跑过且本期无盲区**:`contents/component` 19 个目录与 PATHPREFIX 差集为空;不带 prefix 的全量 compare 183 个文件只落在 `docs/`(177)+ `component/`(6),顶层目录零改动;feature 分支逐个探测后确认只有 `poc_master_volcano-refactor` 复活,但它是纯 master→poc 同步(blob sha 逐文件核对一致),**无独立 POC 代码**。openFuyao 10 仓本期零新提交。

## 当日重要改变
- **mind-cluster / npu-exporter [新能力]** 新增对外指标 `decoded_fail_block_num`,并带 `udie`+`port` 两级标签(此前 UB 指标只到 chip 级 + legacy 标签)。注:这是**新增对外指标面**,不是新增独立 package,不严格等同信号清单里"新增独立 package/子目录"那一条,但对监控对接方是实打实的新 API 面。依据见下节 `collector_for_ub.go` hunk。提交:https://gitcode.com/Ascend/mind-cluster/commit/86549be740f30bc5a6001d3ee4367a25bc2d6e22
- **mind-cluster / npu-exporter [行为变更,非清单信号]** `UbCollector.IsParallel()` 返回值从条件判断变为无条件 `true`,UB 采集一律按芯片起 goroutine。对节点上 `hccn_tool` 进程并发数与采集周期开销是真实变化,部署侧(每节点卡数 × 2 UDie × 最多 9 port)需要留意。同一提交。
- 无 `[弃用/移除]`、`[API/CRD变更]`、`[架构方向]`、`[版本跨档]` 命中:本期 6 个代码文件无一落在 `apis/`、`config/crd`、`*_types.go`、`docs/proposals`;tag 仍 `v26.3.0-beta.2`,未跨档。

## mind-cluster: 04b63c71 -> 5ccc3a23
- 比较:https://gitcode.com/Ascend/mind-cluster/compare/04b63c71b163d86cc08817a3189dda6ba8d1dfa9...5ccc3a236b12688207a0b656ae9ec256b0692424 | tag: v26.3.0-beta.2 | commits=12 | truncated=false
- 12 条提交 = 6 条 merge + 6 条实质,实质里 **4 条是纯文档**(优雅容错资料删除、PyTorch 断点续训示例修正、AIDD 工具资料、Device Plugin 26.2.0 镜像 Tag),只有 2 条动代码。

### AI 总结重点(源码 diff 为据)

- **`decoded_fail_block_num`:UB 端口解码失败块数纳入 npu-exporter,走 `hccn.GetUBPortInfo()` 读十六进制字符串再转十进制上报。** 新增 `ubDecodedFailBlockNumInfo{Udie, Port, Value uint64}` 结构体与 `ubCache.decodedFailBlockNum` 缓存字段,采集入口 `collectDecodedFailBlockNum(logicID)` 遍历 `colcommon.NpuDevPortInfos.GetPortMap(logicID)` 的每个 (udie, port),按 `maxUbDieID=2 × maxUbPortID=9` 预分配;解析侧 `getDecodedFailBlockNum()` 把原始值 `TrimSpace` → 去 `0x`/`0X` 前缀 → `strconv.ParseUint(hexValue, hexBase, colcommon.BitSize)`。失败日志按 **每 (udie,port) 独立 domain** 限流(`decodedFailBlockNumDomain(udie,port)` = `decoded_fail_block_num-<udie>-<port>`),成功时 `hwlog.ResetErrCnt()` 复位,单个坏口不会刷爆日志。

  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_ub.go</summary>

  ```diff
  +	decodedFailBlockNum = "decoded_fail_block_num"
  +	// maxUbDieID and maxUbPortID are used to preallocate decoded fail block cache.
  +	maxUbDieID  = 2
  +	maxUbPortID = 9
  @@ type ubCache struct
  +	// decodedFailBlockNum caches the number of decoded fail blocks of each UB port.
  +	decodedFailBlockNum []ubDecodedFailBlockNumInfo
  +}
  +
  +// ubDecodedFailBlockNumInfo contains the UDie, port and decoded fail block number of one UB port.
  +type ubDecodedFailBlockNumInfo struct {
  +	Udie  int
  +	Port  int
  +	Value uint64
   }
  @@ func collectDecodedFailBlockNum
  +func collectDecodedFailBlockNum(logicID int32) []ubDecodedFailBlockNumInfo {
  +	portMap := colcommon.NpuDevPortInfos.GetPortMap(logicID)
  +	infos := make([]ubDecodedFailBlockNumInfo, 0, maxUbDieID*maxUbPortID)
  +	for udie, ports := range portMap {
  +		for _, port := range ports {
  +			if value, ok := getDecodedFailBlockNum(logicID, udie, port.PortID); ok {
  +				infos = append(infos, ubDecodedFailBlockNumInfo{Udie: udie, Port: port.PortID, Value: value})
  +			}
  +		}
  +	}
  +	return infos
  +}
  +
  +func getDecodedFailBlockNum(logicID int32, udie, port int) (uint64, bool) {
  +	rawValue, err := getDecodedFailBlockNumRaw(logicID, udie, port)
  +	if err != nil {
  +		logErrMetricsWithLimit(decodedFailBlockNumDomain(udie, port), logicID,
  +			fmt.Errorf("uDie(%d),port(%d),get %s failed: %w", udie, port, decodedFailBlockNum, err))
  +		return 0, false
  +	}
  +	hwlog.ResetErrCnt(decodedFailBlockNumDomain(udie, port), logicID)
  +
  +	hexValue := strings.TrimSpace(rawValue)
  +	hexValue = strings.TrimPrefix(hexValue, "0x")
  +	hexValue = strings.TrimPrefix(hexValue, "0X")
  +	value, err := strconv.ParseUint(hexValue, hexBase, colcommon.BitSize)
  ```
  </details>

- **该指标刻意不复用 `doUpdateMetric()`,因为那个 helper 会把 `math.MaxInt32` 当"采集失败"改写成 `-1`,而 `0x7fffffff` 是本指标的合法值。** Prometheus 出口 `promUpdateUbDecodedFailBlockNum()` 直接调 `prometheus.MustNewConstMetric` + `NewMetricWithTimestamp`;Telegraf 出口 `telegrafUbDecodedMetrics()` 则**每端口发一条独立 metric**(`ExtraLabels{udie, port}`),而不是压进芯片级 field map,并用不带哨兵改写的 `doUpdateTelegraf()`(已回 `common_utils.go` 核对:哨兵改写只在 `doUpdateTelegrafWithValidateNum()` 里,`doUpdateTelegraf()` 是裸写 map)——两条出口对 `0x7fffffff` 的处理是一致的,不是只改了一半。

  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_ub.go</summary>

  ```diff
  +func promUpdateUbDecodedFailBlockNum(ch chan<- prometheus.Metric, infos []ubDecodedFailBlockNumInfo,
  +	timestamp time.Time, cardLabel []string) {
  +	for _, info := range infos {
  +		extendedLabel := append(append([]string{}, cardLabel...), strconv.Itoa(info.Udie), strconv.Itoa(info.Port))
  +		// Do not use doUpdateMetric here: it treats math.MaxInt32 as a collection failure and
  +		// rewrites it to -1, while 0x7fffffff is a valid value of decoded_fail_block_num.
  +		ch <- prometheus.NewMetricWithTimestamp(timestamp,
  +			prometheus.MustNewConstMetric(decodedFailBlockNumDesc, prometheus.GaugeValue,
  +				float64(info.Value), extendedLabel...))
  +	}
  +}
  +
  +func telegrafUbDecodedMetrics(cache ubCache) []colcommon.TelegrafMetric {
  +	metrics := make([]colcommon.TelegrafMetric, 0, len(cache.decodedFailBlockNum))
  +	for _, info := range cache.decodedFailBlockNum {
  +		metric := colcommon.NewDeviceMetric(cache.chip.PhyId)
  +		metric.ExtraLabels = map[string]string{
  +			ubDieIDLabel:  strconv.Itoa(info.Udie),
  +			ubPortIDLabel: strconv.Itoa(info.Port),
  +		}
  +		doUpdateTelegraf(metric.Fields, decodedFailBlockNumDesc, info.Value, "")
  ```
  </details>

- **`UbCollector.IsParallel()` 从"dcmi 可用且单次延迟 ≤ `colcommon.DcmiProbeLatencyThreshold`(10ms)则串行"退化为无条件并行。** `probeUbDcmi()` 仍然调用,但返回值只用来缓存 `c.DcmiSupported` 供 `CollectToCache` 用,不再参与并行决策;注释给的理由就是新指标逐端口调 `hccn_tool`。即 UB 采集的并发模型从"自适应"变成"固定每芯片一 goroutine",`DcmiProbeLatencyThreshold` 在 UB 这条线上实际失效。单测同步改断言(`ShouldBeFalse` → `ShouldBeTrue`)。

  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_ub.go + collector_for_ub_test.go</summary>

  ```diff
  -// IsParallel probes dcmi and measures latency. Returns true (parallel) if:
  -// - dcmi is not supported (falls back to slow HCCN shell commands), or
  -// - dcmi is supported but single call latency > 10ms (too slow for single goroutine).
  +// IsParallel always runs UB collection in parallel, one goroutine per chip.
  +// The decoded_fail_block_num collection invokes hccn_tool for every port, so
  +// serial collection would slow down the whole UB metrics group.
  +// probeUbDcmi still runs to cache DcmiSupported for CollectToCache.
   func (c *UbCollector) IsParallel(n *colcommon.NpuCollector) bool {
   	supported, elapsed := probeUbDcmi(n)
   	c.DcmiSupported = supported
  -	parallel := !c.DcmiSupported || elapsed > colcommon.DcmiProbeLatencyThreshold
  -	logger.Infof("[UbCollector] isParallel: %v, dcmi supported: %v, probe latency: %v",
  -		parallel, c.DcmiSupported, elapsed)
  -	return parallel
  +	logger.Infof("[UbCollector] force parallel, dcmi supported: %v, probe latency: %v",
  +		c.DcmiSupported, elapsed)
  +	return true
   }
  ```
  ```diff
  -	convey.Convey("dcmi supported, probe latency <= 10ms => single goroutine", t, func() {
  +	convey.Convey("dcmi supported, probe latency <= 10ms => parallel", t, func() {
  -		convey.So(c.IsParallel(n), convey.ShouldBeFalse)
  +		convey.So(c.IsParallel(n), convey.ShouldBeTrue)
  ```
  </details>

- **ascend-device-plugin:整节点独占(满卡)分配此前完全不写 `klt2RealDevMap`,导致 `huawei.com/AscendReal` 注解复用陈旧映射、卡数与实际分配不符。** 原条件 `(卡数不等 || !PresetVDevice || 软切分) && UseVolcanoType` 被拆成外层 `if UseVolcanoType` + 内层分支:满卡且 PresetVDevice 且非软切分时走新的 `else if !common.IsVirtualDev(ps.deviceType)`,把 `rqt.DevicesIDs`(kubelet 侧 ID)与 `allocateDevices`(真实 ID)成对攒进 `directKltDevices`/`directRealDevices`,循环结束后调一次 `ps.updatePresetAllocMap()`。回 HEAD 文件核对:`updatePresetAllocMap()` 会先 `delete` 旧键再按下标写入 `klt2RealDevMap[kltAlloc[i]] = realAlloc[i]`,这正是"清掉陈旧条目"的那一步;而消费侧 `GetRealAllocateDevices()` 先查 `GetRealAllocateDevicesFromMap()`,查到陈旧值就直接返回,查不到才回落 `pod.Annotations[api.PodAnnotationAscendReal]`(= `huawei.com/AscendReal`)——所以 map 陈旧时注解就会被写错。这里直接调 `updatePresetAllocMap` 而非 `updateAllocMap` 是成立的:进入该分支的前提已蕴含 `PresetVDevice == true`。

  <details><summary>代码依据 component/ascend-device-plugin/pkg/server/plugin.go</summary>

  ```diff
   	resps := new(v1beta1.AllocateResponse)
  +	var directKltDevices, directRealDevices []string
   	for _, rqt := range requests.ContainerRequests {
  @@
  -		if (len(allocateDevices) != len(allNPUInfo.AllDevs) || !common.ParamOption.PresetVDevice ||
  -			common.IsSupportSoftShareDevice()) && common.ParamOption.UseVolcanoType {
  -			usePodAnnotation = true
  -			allocateDevices, npuInfoConfigDir, err = ps.useVolcano(rqt.DevicesIDs)
  -			if err != nil {
  -				hwlog.RunLog.Error(err)
  -				return nil, err
  +		if common.ParamOption.UseVolcanoType {
  +			if len(allocateDevices) != len(allNPUInfo.AllDevs) || !common.ParamOption.PresetVDevice ||
  +				common.IsSupportSoftShareDevice() {
  +				usePodAnnotation = true
  +				allocateDevices, npuInfoConfigDir, err = ps.useVolcano(rqt.DevicesIDs)
  +				if err != nil {
  +					hwlog.RunLog.Error(err)
  +					return nil, err
  +				}
  +			} else if !common.IsVirtualDev(ps.deviceType) {
  +				directKltDevices = append(directKltDevices, rqt.DevicesIDs...)
  +				directRealDevices = append(directRealDevices, allocateDevices...)
   			}
   		}
  @@
  +	// Full-node allocations bypass Volcano, but Pod annotation reconciliation still uses the map.
  +	if len(directKltDevices) != 0 {
  +		ps.updatePresetAllocMap(directRealDevices, directKltDevices)
  +	}
   	return resps, nil
  ```
  </details>

- **新单测 `TestAllocateFullNodeDeviceMapping` 三个用例明确钉住了语义边界**:`Volcano replaces stale entries`(预先把所有 klt ID 都指向 `deviceIDs[0]` 制造陈旧映射,Allocate 后 `GetRealAllocateDevices` 必须返回恒等的 `deviceIDs`)、`Volcano creates missing entries`、`without Volcano the map stays empty`(`UseVolcanoType=false` 时 map 必须仍为空)。第一个用例的构造方式直接印证了 BUG 成因是**陈旧映射被复用**而非单纯缺失——陈旧时所有卡都映到同一张,卡数自然与实际不符。

  <details><summary>代码依据 component/ascend-device-plugin/pkg/server/plugin_test.go</summary>

  ```diff
  +		{name: "Volcano replaces stale entries", useVolcano: true, staleMap: true},
  +		{name: "Volcano creates missing entries", useVolcano: true},
  +		{name: "without Volcano the map stays empty"},
  +	} {
  +		t.Run(tc.name, func(t *testing.T) {
  +			common.ParamOption.UseVolcanoType = tc.useVolcano
  +			ps := NewPluginServer(api.Ascend910, devices, nil, device.NewHwAscend910Manager())
  +			if tc.staleMap {
  +				for _, id := range deviceIDs {
  +					ps.klt2RealDevMap[id] = deviceIDs[0]
  +				}
  +			}
  +			if _, err := ps.Allocate(context.Background(), requests); err != nil {
  +				t.Fatalf("full-node allocation failed: %v", err)
  +			}
  +			if !tc.useVolcano {
  +				if len(ps.klt2RealDevMap) != 0 {
  +					t.Fatalf("non-Volcano allocation wrote the map: %v", ps.klt2RealDevMap)
  +				}
  +				return
  +			}
  +			realDevices, err := ps.GetRealAllocateDevices(v1.Pod{}, deviceIDs)
  +			if err != nil || !reflect.DeepEqual(realDevices, deviceIDs) {
  ```
  </details>

- **文档侧一处接口名勘误**:自定义指标插件文档把要实现的接口名从 `MetricCollector` 改成 `MetricsCollector`。影响面小但对"客户自己写 NPU 指标插件"这条扩展路径是实际的绊脚石(照旧文档写会编译不过)。

  <details><summary>代码依据 component/npu-exporter/plugins/README.md</summary>

  ```diff
  -- `custom_metrics.go` 实现`MetricCollector`的接口,用于指标采集与上报
  +- `custom_metrics.go` 实现`MetricsCollector`的接口,用于指标采集与上报
  ```
  </details>

### 后续发展方向 [AI]
- **UB/UnifiedBus 链路健康正在从"丢包/坏包计数"向"物理层解码质量"下探。** 证据:同一文件里既有的 UB 指标是 `coreMibRxbadpkts`/`coreMibTxbadoctets` 这类 MIB 级收发统计,本期新增的 `decoded_fail_block_num` 是**链路编解码层**的失败块计数,且粒度细到 (udie, port)。对超节点(Atlas 950/SuperPod)这类靠 UB fabric 做跨机互联的形态,这类指标是慢节点/坏链路定位的原材料。证据只覆盖 npu-exporter 的采集与出口两段,**未见**上游消费方(`ascend-faultdiag` / `ascend-faultdiag-online` / `noded` 本期零改动)如何把它接进故障判定阈值,所以"是否已进入自动隔离决策链"无法从本期 diff 判断。
- **npu-exporter 的采集并发模型正在被"shell 类取数"反向约束。** 证据:`IsParallel` 退化为恒 true,理由写明是 `hccn_tool` 逐端口调用。这说明昇腾侧仍有相当比例指标走命令行工具而非 dcmi 库,`DcmiProbeLatencyThreshold` 这种"快就串行"的优化在新指标不断加入时会被逐个废掉。对我们产品的启示:若要把 npu-exporter 纳管进统一监控底座,**每节点的采集进程并发数需要显式设上限**,否则随指标增加,exporter 对宿主的 fork/exec 压力会单调上升;这点在 chart 层没看到对应可调参数(本期 `helm-deploy-tool/app/charts` 零改动)。
- **满卡独占这条路径在昇腾栈里是"长期弱测试区"。** 证据:这次 BUG 的成因是 `Allocate` 里一个布尔条件的短路顺序,满卡 + PresetVDevice + 非软切分这个组合整节点独占时**从未**写过 `klt2RealDevMap`,而修复方式是补一次 map 刷新而不是改走 `useVolcano`——说明设计上"满卡绕过 Volcano"是刻意的,但绕过后遗留的状态一致性没人管。对我们产品的启示:自家调度器若也有"整节点独占走快路径"的优化,**要单独验证注解/状态回写路径**,因为快路径天然跳过了慢路径里的副作用。证据边界:只看了 diff 与 HEAD 的 `updatePresetAllocMap`/`GetRealAllocateDevices`,没有展开 PR 讨论,也没看 `useVolcano()` 内部实现。
- **分支盲区本期首次量化,结论是"没有隐藏的 feature 分支开发"。** 证据:mind-cluster 24 个分支逐个用 `branches/{name}` + `compare/master...{branch}` 探测,除两个 POC 分支外的 feature 分支(`a5_slownode_netfault`、`slownode`、`fault-diag-online`、`dp-manV2.1`、`branch_pre`)独有提交的最新日期分别是 2025-12-01 / 2025-05-06 / 2025-03-25 / 2026-02-03 / 2026-01-04,全部停滞;`resource_migration_poc` 与 `poc_master_superpod-defrag` 相对 master 独有提交数为 0。唯一有动静的是 `poc_master_volcano-refactor`,见下节。

## 盲区核对(本期三项全跑)
1. **`component/` 目录差集**:`contents/component?ref=master` 返回 19 个目录,与 task 里 PATHPREFIX 的 19 项差集双向为空。
2. **不带 PATHPREFIX 的全量 compare**(差集看不到的顶层目录):183 个改动文件,`docs/` 177 个(`docs/zh` 173 + `docs/en` 4)、`component/` 6 个,**顶层 `build / docker / helm-deploy-tool / pre-commit / tests / .devcontainer / .gitcode / .gitee` 全部零改动**。PATHPREFIX 过滤出的 6 个信号文件 == 全量 compare 里全部非 docs 文件,本期无前缀遮挡。顶层目录清单相比 task 里记的多出 `.devcontainer / .gitcode / .gitee` 三个(均为配置目录,本期无改动),已据 `contents/?ref=master` 核实。
3. **feature 分支**:`poc_master_volcano-refactor` 的 HEAD 从上期记录的 `f393144d` 移到 **`8c044036`**(2026-11-30 20:34 +08:00),两条提交是 `sync[volcano]: master -> poc 同步master分支volcano组件最新代码至poc分支` + 其 merge(`!5382`)。**是纯 catch-up,不是新 POC 代码**:逐文件比对 `multilevelscheduling/downgrade.go`、`chip8node8ra64sp/downgrade.go`、`chip8node8sp/downgrade.go` 在 `master` 与 `8c044036` 上的 blob sha,三个全部一致(`f096f7c1…` / `0efea454…` / `f5a7f050…`)。`poc_master_superpod-defrag` 仍停在 `f393144d`,相对 master 独有提交 0 条。
   - **方法论坑(下期沿用)**:`compare/master...{branch}` 是**三点/merge-base 语义**,merge-base 还是 11-11 的 `f393144d`,所以这个纯同步分支看起来有 51 个 "added/modified" 文件,极易误读成"POC 分支有 51 个文件的独立开发"。判定独有内容必须回到**逐文件 blob sha 对比**,不能只看 compare 的 files 列表。
   - 分支探测 API 坑:`branches/{name}` 的 HEAD 字段是 **`commit.id`**,不是 compare 端点那样的 `commit.sha`;用 `.commit.sha` 取会全部拿到 `null` 并被误读成 404/分支已删。另外该端点的 commit message 里带**未转义控制字符**,`jq` 会直接 `parse error`,需改用 `grep -oE '"id":"[0-9a-f]{40}"'` 或 `python3 json.load(strict=False)`。

## 本期无实质改动(折叠)
<details><summary>展开(openFuyao 10 仓全部零新提交)</summary>

- npu-operator:无新提交(tag v26.9.0,HEAD ddcf0eb7 未动)
- npu-container-toolkit:无新提交(tag v26.9.0)
- npu-driver-installer:无新提交(tag v26.9.0)
- vNPU:无新提交(tag v26.9.0)
- npu-node-provision:无新提交(tag v26.6.0)
- npu-dra-plugin:无新提交(tag v26.9.0)
- npu-feature-discovery:无新提交(tag v26.9.0)
- volcano-ext:无新提交(tag v1.9.0)
- ub-network-device-plugin:无新提交(tag v26.9.0)
- ub-network-bandwidth-operator:无新提交(无 tag)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=mind-cluster sha=5ccc3a236b12688207a0b656ae9ec256b0692424 tag=v26.3.0-beta.2 scanned=2026-12-01 -->
<!-- ANCHOR repo=npu-operator sha=ddcf0eb7819df1c7c5dfe49270b1bb43754d87d0 tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=vNPU sha=21a52631996530ae84da9ca97eb469d9cab436f3 tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-01 -->
