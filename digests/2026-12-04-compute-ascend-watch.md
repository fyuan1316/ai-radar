# 昇腾算力栈 diff 雷达 2026-12-04

## 摘要
- **npu-exporter 一天内连撤三个改动,近一周新增的对外指标面已全部回滚**:
  - 撤回 UB 端口指标 `npu_chip_info_decoded_fail_block_num`(12-01 那期报过)。随之 `UbCollector.IsParallel()` 也从"恒为 true"恢复为按 dcmi 探测结果自适应。
  - 撤回 `npu_chip_info_health_status` 的 `status` label(11-27 那期报过)。`getHealth()` 回到"0 健康 / 非 0 不健康"二值判断。
  - 撤回 Grafana 最佳实践文档(12-02 那期报过)。MR 说明这份文档"迁到 samples 仓补充"。
  - 两个指标的撤回 MR 正文都是空模板,没写原因。**已经按 11-27/12-01 的形态写了告警规则或看板的,要改回去。**
- **ascend-for-volcano 回退了 11-04 引入的"单副本 ra/sp 任务去亲和"**。
  - 单任务现在**只有 `chip8-node16-sp`** 走 chip-affinity。`chip8-node8-sp`、`chip8-node8-ra64-sp` 等其余 ra/sp 策略的单任务,恢复走各自的超节点 handler。
  - `rejectSuperPodNodeWithBackoffCards` 不再豁免单 Pod 任务:sp 任务遇到静默故障、Pod 错误或亚健康芯片的退避窗口,一律在预选阶段**整节点拦截**。
  - 根因写在 MR 里:去亲和让带 `inferserviceid` 的单 Pod 推理任务丢了"同推理服务约束在同一超节点"的任务间亲和。
- **其余是小修**:
  - rdma-dp 的 DPU UB 端口故障脚本改为直接逐行解析 `host_topo | grep link`。降 lane 判据从 `0<cur<cap` 改成 `cap!=cur`,所以断链端口也会触发降 lane 告警。
  - clusterops-agent WebUI 修复裸 `/ui` 入口的样式 404。
  - 发布说明补充 MindCluster 26.3.0 × MindSpore 2.7.2–2.12.X 的配套关系。
  - vNPU 只改了文档。openFuyao 其余 10 仓零提交。

## 当日重要改变
- **mind-cluster / npu-exporter [弃用/移除]** 删除对外指标 `npu_chip_info_decoded_fail_block_num`,同时删掉 `ubCache.decodedFailBlockNum`、`collectDecodedFailBlockNum()` 以及 Telegraf 的逐端口 metric。`UbCollector.IsParallel()` 恢复为 `!DcmiSupported || elapsed > DcmiProbeLatencyThreshold`。
  - 提交:https://gitcode.com/Ascend/mind-cluster/commit/db5c79a84ad89ea4ea15aa61f3fc953fa7fb0ade
- **mind-cluster / npu-exporter [弃用/移除]** `npu_chip_info_health_status` 去掉 `status` label。`descHealthStatus` 从 `BuildDescWithLabel(...cardLabelForHealthStatus)` 改回 `BuildDesc`。Telegraf 侧不再单独发带 `status` tag 的 healthMetric,改回写入设备主 metric 的 Fields。`TelegrafMetric.ExtraLabels` 字段整体删除。
  - 提交:https://gitcode.com/Ascend/mind-cluster/commit/2d4c987dd8df29ee0212ac6e4a005d698a2254d0
- **mind-cluster / ascend-for-volcano [行为变更,非清单信号]** 改动有三处:单任务 sp 路由收窄到 `chip8-node16-sp`;单 Pod sp 任务恢复整节点退避;删除常量 `RaAffinityFlag`/`SpAffinityFlag` 以及 `stripAffinitySegments()`。文档 `08_fault_tolerance_backoff_scheduling.md` 同步写明:"sp 任务按节点粒度退避"。
  - 提交:https://gitcode.com/Ascend/mind-cluster/commit/c5a854d1442f20163bdfd3effcb361c6127881c0
- **未命中的信号**:
  - `[API/CRD变更]`:无 `*_types.go` / `config/crd` / `apis/` 改动。
  - `[架构方向]`、`[新能力]`:无。
  - `[版本跨档]`:mind-cluster tag 仍是 `v26.3.0-beta.2`,openFuyao 各仓 tag 不变。

## mind-cluster: 084b8f70 -> 556967c2
- 比较:https://gitcode.com/Ascend/mind-cluster/compare/084b8f705aa73bd659d3386a9d049d8285c7429d...556967c24b075bab16f3e60e1bcc65c5411a1abe | tag: v26.3.0-beta.2 | commits=14 | truncated=false
- 提交构成:14 条中 7 条是 merge,7 条实质提交。
  - 3 条是 npu-exporter 的 Revert。
  - volcano、rdma-dp、clusterops WebUI、发布说明各 1 条。
- 补拉情况:helper 的 patch 节选被 `collector_for_ub_test.go`(-370)这类测试文件占满,`factory.go`、`job.go`、`collector_for_npu.go`、`fault_detection.sh` 都靠 compare API 全量补拉后才读到。撤回原因则另查了 MR(!5468 / !5472 / !5482 / !5478)的正文。

### AI 总结重点(源码 diff 为据)

- **npu-exporter:`decoded_fail_block_num` 整条链路回滚,UB 采集并发模型恢复自适应。**
  - 删除内容:
    - 常量 `decodedFailBlockNum`、`maxUbDieID=2`、`maxUbPortID=9`。
    - `decodedFailBlockNumDesc`。
    - 结构体 `ubDecodedFailBlockNumInfo{Udie,Port,Value}`。
    - 函数 `collectDecodedFailBlockNum()`、`promUpdateUbDecodedFailBlockNum()`、`telegrafUbDecodedMetrics()`。
  - `ubCache` 回到只有 `chip/timestamp/ubInfo` 三个字段。
  - **12-01 期报的副作用一并消失**:那次因为要逐端口调 `hccn_tool`,把 `IsParallel()` 硬改成恒 true。现在恢复成按 dcmi 可用性和单次延迟(10ms 阈值)决定是否并行。
  - 撤回 MR !5468 正文为空模板,原因未公开。原 MR !5447 的动机是"该字段只能用 `hccn_tool -g -port_info` 手工查"。

  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_ub.go</summary>

  ```diff
  -// IsParallel always runs UB collection in parallel, one goroutine per chip.
  -// The decoded_fail_block_num collection invokes hccn_tool for every port, so
  -// serial collection would slow down the whole UB metrics group.
  +// IsParallel probes dcmi and measures latency. Returns true (parallel) if:
  +// - dcmi is not supported (falls back to slow HCCN shell commands), or
  +// - dcmi is supported but single call latency > 10ms (too slow for single goroutine).
   func (c *UbCollector) IsParallel(n *colcommon.NpuCollector) bool {
   	supported, elapsed := probeUbDcmi(n)
   	c.DcmiSupported = supported
  -	return true
  +	parallel := !c.DcmiSupported || elapsed > colcommon.DcmiProbeLatencyThreshold
  +	return parallel
   }
  @@
   		c.LocalCache.Store(chip.PhyId, ubCache{
  -			chip:                chip,
  -			timestamp:           time.Now(),
  -			ubInfo:              ubInfo,
  -			decodedFailBlockNum: collectDecodedFailBlockNum(chip.LogicID),
  +			chip:      chip,
  +			timestamp: time.Now(),
  +			ubInfo:    ubInfo,
   		})
  ```
  </details>

- **npu-exporter:`npu_chip_info_health_status` 回到不带 `status` label、二值判断的形态。**
  - `getHealth()` 签名从 `(healthClass, statusLabel string)` 改回单返回值。原先 0/1/2/3 四档映射到 Healthy/Warning/Alarm/Critical 的 switch 被删,改回 `health != 0 → UnHealthy`。
  - 常量 `healthCodeHealthy..Critical` 删除;`colcommon.Warning/Alarm/Critical` 删除;`chipCache.HealthStatusLabel` 删除。
  - **Telegraf 侧输出结构也变了**:健康值改回作为设备主 metric 的一个 Field 上报。不再单独 `ch <- healthMetric` 发带 `status` tag 的独立点,`buildTags()` 里合并 `ExtraLabels` 的循环也删了。
  - 文档 `01_prometheus_metrics_api.md` 删除了"标签12"和 status 对照表,该指标的标签引用改回"标签1"。

  <details><summary>代码依据 component/npu-exporter/collector/metrics/collector_for_npu.go + platforms/inputs/npu/npu.go</summary>

  ```diff
  -	descHealthStatus = colcommon.BuildDescWithLabel("npu_chip_info_health_status", "the npu health status",
  -		cardLabelForHealthStatus)
  +	descHealthStatus  = colcommon.BuildDesc("npu_chip_info_health_status", "the npu health status")
  @@
  -func getHealth(logicID int32, dmgr devmanager.DeviceInterface) (healthClass string, statusLabel string) {
  +func getHealth(logicID int32, dmgr devmanager.DeviceInterface) string {
  -	switch health {
  -	case healthCodeHealthy:
  -		return colcommon.Healthy, colcommon.Healthy
  -	case healthCodeWarning:
  -		return colcommon.UnHealthy, colcommon.Warning
  -	...
  +	if health != 0 {
  +		return colcommon.UnHealthy
   	}
  +	return colcommon.Healthy
  @@ UpdateTelegraf
  +		doUpdateTelegrafWithValidateNum(metric.Fields, descHealthStatus, float64(getHealthCode(cache.HealthStatus)), "")
  -		healthMetric := colcommon.NewDeviceMetric(cache.chip.LogicID)
  -		healthMetric.ExtraLabels = map[string]string{"status": cache.HealthStatusLabel}
  -		ch <- healthMetric
  ```
  ```diff
  # platforms/inputs/npu/npu.go buildTags()
  -	for key, value := range data.ExtraLabels {
  -		tags[key] = value
  -	}
  ```
  </details>

- **npu-exporter 文档:Grafana 最佳实践回滚。** 删除了 `04_working_with_grafana.md`(-180)、两张示例图,以及 README 和菜单里的入口。MR !5482 的说明是"在 samples 仓中补充最佳实践,在 doc 仓回退",也就是说这份内容是**换了位置**,并非被否定。证据:同一 MR 正文。samples 仓本 task 不跟踪。

- **ascend-for-volcano:单副本 sp 任务回到超节点 handler,sp 任务退避统一按节点粒度。**
  - `get910CardHandlerName()`:旧逻辑是 `NPUTaskNum==1 && 策略含 -ra/-sp` 时剥掉亲和段,路由到基础策略(如 `chip8-node8-ra64-sp → chip8-node8`)。新逻辑是 `NPUTaskNum==1 && policy == util.Chip8Node16Sp` 时直接返回 `chip.PolicyName`。这其实恢复了 09-14 `12da414d`(PC16 单机场景)的原始行为。`chip8-node8-sp` 单任务的期望 handler 在测试里改为 `chip8node8sp.SchedulePolicy8Px8Sp`。
  - `rejectSuperPodNodeWithBackoffCards()`:提前返回的条件里删掉了 `sJob.NPUTaskNum == 1`。单 Pod 的 sp 任务也会因为节点上有退避窗口内的芯片而整节点被拒。
  - 根因(MR !5478 原文):11-04 那次改动"导致单 Pod 且带 `inferserviceid` 的推理任务任务间亲和失效……无法与同一推理服务的其他 Pod 约束在同一超节点/逻辑框内;ra/sp 任务本身以整节点为调度单位,故障退避按节点隔离才符合语义"。
  - 文档把这一点写成了规则:退避**默认按芯片粒度**;`schedule_policy` 含 `-sp` 时按**节点粒度**,只要有一颗芯片在退避窗口内,就在预选阶段拦截整个节点。

  <details><summary>代码依据 component/ascend-for-volcano/internal/npu/factory.go + plugin/job.go</summary>

  ```diff
  -			if attr.NPUTaskNum == 1 && judgeSchedulePolicyIsNodeAffinityRequired(policy) {
  -				basePolicy := stripAffinitySegments(policy)
  -				if baseHandler, ok := policy910HandlerMap[basePolicy]; ok {
  -					return baseHandler
  -				}
  +			// single-node (one NPU task) jobs under the 8p-16-sp policy
  +			// have no cross-node super-pod block, so reuse chip-affinity directly.
  +			if attr.NPUTaskNum == 1 && policy == util.Chip8Node16Sp {
   				return chip.PolicyName
   			}
  ```
  ```diff
   func (sJob SchedulerJob) rejectSuperPodNodeWithBackoffCards(node NPUNode) error {
  -	if !sJob.IsSuperPodJob() || sJob.NPUJob == nil || sJob.NPUTaskNum == 1 {
  +	if !sJob.IsSuperPodJob() || sJob.NPUJob == nil {
   		return nil
   	}
  ```
  </details>

- **k8s-rdma-shared-dev-plugin:DPU UB 端口故障脚本 `fault_detection.sh` 重写了解析方式,判据也跟着变了。**
  - `get_hic_name()`:`grep -B4` 改成 `grep -B8 | tail -n 1`。MR !5467 说明原实现"无法支持 eth 数量大于 4",单 DPU 在 OS 中最多 8 个 eth。
  - 删除 `get_host_topo_output()` 和 `get_port_width_info()`,不再按 `core.*port 0xNN` 行提取端口号。改为对 `hinicadm5 host_topo -i <hic> -a | grep link` 的每一行用正则取 `cap`/`cur`,端口号用**行序 index**。所以告警文本里的端口标识从 `port0xNN` 变成了 `port N`。
  - `check_ub_port`(全部端口断开才算故障):`cur -eq 0` 改成字符串比较 `"$cur" == "0x0"`,判据不变。
  - **`check_ub_lane`(降 lane)判据变宽**:旧条件是 `cur>0 && cur<cap`,断链端口不算降 lane;新条件是 `cap != cur`,**单个端口断链(cur=0x0)也会报降 lane**。
  - 正则是 `0x[0-9]+`,不匹配 a–f。lane 宽度一般是 0x1/0x2/0x4/0x8/0x10,问题不大,但遇到 `0xc` 这类值会取不到数(依据仅脚本本身,未验证真机输出)。

  <details><summary>代码依据 component/k8s-rdma-shared-dev-plugin/pkg/fault/scripts/fault_detection.sh</summary>

  ```diff
  -	hinicadm5 info 2>/dev/null | grep -B4 $eth_name | grep "|----.*CAL_" | grep -oP "(?<=\-\-\-\-)(.*)(?=\()" || echo ""
  +	hinicadm5 info 2>/dev/null | grep -B8 $eth_name | grep "|----.*CAL_" | tail -n 1 |grep -oP "(?<=\-\-\-\-)(.*)(?=\()" || echo ""
  @@ check_ub_lane
  -	ports=$(echo "$output" | grep -E "core.*port" | awk '{print $4}')
  -	for port in $ports; do
  -		read cap cur <<< $(get_port_width_info "$output" "$port_num")
  -		if [[ $cur -gt 0 && $cur -lt $cap ]]; then
  +	while read -r line; do
  +		link_status=$(echo "$line" | grep -oP 'width:\(cap \K0x[0-9]+(?=,cur)|cur \K0x[0-9]+')
  +		arr=($link_status)
  +		cap=${arr[0]}
  +		cur=${arr[1]}
  +		if [[ "$cap" != "$cur" ]]; then
  +			down_count=$((down_count + 1))
  +			port_list="$port_list port $index"
  ```
  </details>

- **clusterops-agent WebUI:裸 `/ui` 入口登录后样式 404 的修复。**
  - `auth.js`:新增 `BARE_ENTRY="/ui"`,`canonicalizeEntryPath()` 把它也 `replaceState` 成 `/ui/`。
  - `login.js`:新增 `resolveShellAsset()`,用 `new URL(href, location.origin + APP_PAGE)` 解析 index.html 中的样式表地址。只改前端,服务端契约不变(MR !5476,关联 Issue #1538)。

  <details><summary>代码依据 component/ascend-clusterops-agent/agent-core/webui/login.js</summary>

  ```diff
  +function resolveShellAsset(href) {
  +  return new URL(href, location.origin + APP_PAGE).href;
  +}
   	for (const link of shell.querySelectorAll('link[rel="stylesheet"]')) {
  -    document.head.append(link.cloneNode());
  +    const clone = link.cloneNode();
  +    clone.href = resolveShellAsset(link.getAttribute("href"));
  +    document.head.append(clone);
  ```
  </details>

- **docs/release_notes(PATHPREFIX 外,全量 compare 看到):MindCluster 26.3.0 的 MindSpore 配套矩阵。**
  - 26.3.0 行在 2.7.2、2.9.X、2.10.X、2.11.X、2.12.X 下全部为 Y。
  - 静态图支持 2.7.2–2.11.X,动态图(PyNative)只支持 2.12.X。
  - **MindSpore 2.11.0 及以上不再支持进程级重调度、进程级在线恢复、在线压测、借轨通信**,只保留 Job 级和 Pod 级重调度。
  - 提交:https://gitcode.com/Ascend/mind-cluster/commit/74c532e8fcc426223e8ec57a9f5ec6a714e1db86

  <details><summary>代码依据 docs/zh/release_notes.md</summary>

  ```diff
  -- MindSpore在2.11.0版本不再支持配套MindCluster使能进程级重调度、进程级在线恢复、在线压测、借轨通信等高阶断点续训能力，仅保留基础Job级和Pod级重调度能力。
  +- MindCluster 26.3.0版本可与MindSpore 2.7.2～2.12.X版本配套使用……其中，静态图场景支持MindSpore 2.7.2～2.11.X版本，动态图（PyNative）场景支持MindSpore 2.12.X版本。
  +- ……即：MindSpore 2.7.2～2.10.X版本支持上述高阶能力，MindSpore 2.11.X～2.12.X版本仅支持Job级重调度和Pod级重调度。
  ```
  </details>

### 后续发展方向 [AI]
- **npu-exporter 的对外指标面在 26.3.0 发版前收口。**
  - 证据:5 天内合入的两处指标面扩展(`status` label、`decoded_fail_block_num`)在同一天上午 25 分钟内先后被撤回,tag 仍是 `v26.3.0-beta.2`。
  - 推断:这更像发版前对"新增对外接口需同步资料/评审"的门禁收紧(MR 模板里就有这一项),不像功能被否定。后续可能以别的形式重新合入。
  - 证据边界:两个撤回 MR 的正文都是空模板,没写原因,上述只是推断。
  - **对我们的启示**:昇腾监控适配层不要追 beta 期的新 label 或新指标,以 GA tag 的指标清单为准。
- **超节点(sp/ra)调度把"节点"当最小故障隔离单元,并把这条语义写进了对外文档。**
  - 证据:`job.go` 去掉了单 Pod 豁免,`08_fault_tolerance_backoff_scheduling.md` 新增"-sp 任务按节点粒度"的规则。
  - 唯一例外是 `chip8-node16-sp`(950-SuperPod-Flex 单机):它是按卡亲和路由的,但 `IsSuperPodJob()` 依然为真,所以也受整节点退避约束。这一点由 `rejectSuperPodNodeWithBackoffCards` 的条件推出,未见专门测试。
  - **对我们的启示**:自研调度器接昇腾超节点时,如果按卡做故障规避,与 Volcano 插件的语义不一致;推理服务按 `inferserviceid` 聚合同一超节点,也是必须对齐的约束。
- **DPU/UB fabric 的健康检测仍是"shell 解析厂商 CLI 输出"。**
  - 证据:`fault_detection.sh` 这次的修复对象就是 `hinicadm5` 文本格式的解析(端口数 >4、行格式),而且判据随之变化。
  - 结论:这层对 CLI 输出格式高度敏感,升级 DPU 固件或工具版本时要回归。证据只覆盖这一个脚本,没看到调用方如何消费 `true:`/`false:` 前缀。

## 盲区核对(本期全跑)
1. **`component/` 目录差集**:`contents/component?ref=master` 返回 19 个目录,与 PATHPREFIX 中的 19 个 component 项双向差集为空。
2. **不带 PATHPREFIX 的全量 compare**:共 35 个文件。
   - `component/` 22 个:npu-exporter 11、ascend-for-volcano 6、clusterops-agent 4、k8s-rdma-shared-dev-plugin 1,与 helper 信号文件一一对应。
   - `docs/zh` 13 个:npu-exporter 指标文档、Grafana 文档删除、退避调度文档、release_notes,已在上文覆盖。
   - `helm-deploy-tool`、`build`、`tests` 等其他顶层目录零改动。
3. **feature 分支**:总数仍为 24。
   - `poc_master_volcano-refactor` 仍在 `8c044036`(11-30),`poc_master_superpod-defrag` 仍在 `f393144d`(11-11)。
   - `resource_migration_poc`、`a5_slownode_netfault`、`slownode`、`fault-diag-online`、`dp-manV2.1`、`branch_pre` 的 HEAD 都与上期一致。
4. **openFuyao 各仓**:helper 逐仓取到了 HEAD。10 仓 HEAD 等于锚点(真 EMPTY,形态是"无新提交");vNPU 有 2 条提交,都是文档。空壳仓 `compute-fusion` 实查仍只有 2026-10-23 的 `f436b509` Initial commit。

## vNPU: 21a52631 -> f0067280(仅文档,不展开)
- 比较:https://gitcode.com/openFuyao/vNPU/compare/21a52631996530ae84da9ca97eb469d9cab436f3...f0067280a9d5cc5ac5a99ae1b2b68e86ae9df82a | tag: v26.9.0 | commits=2
- `docs/user-guide.md` 改了两处:
  - "版本一致性"一节新增要求:**执行节点的 HDK/CANN 必须与构建环境一致**;流水线镜像版本对不上时,需要在本地同版本环境里构建,再走离线部署。
  - 配置样例前补充了业务镜像的选用说明(从 MindIE 镜像仓库选用)。
- 结论:vCANN 产物与节点驱动版本强绑定,这对我们做 vNPU 纳管时的"驱动/CANN 版本矩阵"是一条约束。证据仅文档。

## 本期无实质改动(折叠)
<details><summary>展开(openFuyao 10 仓零新提交)</summary>

- npu-operator:无新提交(tag v26.9.0)
- npu-container-toolkit:无新提交(tag v26.9.0)
- npu-driver-installer:无新提交(tag v26.9.0)
- npu-node-provision:无新提交(tag v26.6.0)
- npu-dra-plugin:无新提交(tag v26.9.0)
- npu-feature-discovery:无新提交(tag v26.9.0)
- volcano-ext:无新提交(tag v1.9.0)
- ub-network-device-plugin:无新提交(tag v26.9.0)
- ub-network-bandwidth-operator:无新提交(无 tag)
- equivalent-compute-unit:无新提交(无 tag)
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=mind-cluster sha=556967c24b075bab16f3e60e1bcc65c5411a1abe tag=v26.3.0-beta.2 scanned=2026-12-04 -->
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=vNPU sha=f0067280a9d5cc5ac5a99ae1b2b68e86ae9df82a tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-04 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-04 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-04 -->
