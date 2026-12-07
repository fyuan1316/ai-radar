# 昇腾算力栈 diff 雷达 2026-12-08

## 摘要
- **DRA 驱动首次带上设备健康度**(common-fault 01→06 共 6 个 MR,同一天连续合入):
  - `ascend-common` 新增独立故障检测库 `faultdetection/`(51 个非测试文件)。流水线为 Collect→Flush→Correlate→Escalate→Snapshot→Report,覆盖 NPU 芯片故障订阅、掉卡探测、UB 超平面窗口关联、UBoE 端口关联;
  - DRA 驱动消费这个库的帧流，在 ResourceSlice 的每个设备上发布 `chipHealth` / `networkHealth` 两个属性，并新增 `npu-chip-healthy.huawei.com` / `npu-all-healthy.huawei.com` 两个 DeviceClass,用 CEL 按健康度筛设备;
  - 同时写两个节点注解:`huawei.com/npu.unhealthy`(不健康卡名列表)和 `huawei.com/npu.Fault`(故障明细 JSON)。
  - **只有 Ascend950(`Ascend910A5`)注册了检测 generation**,其他机型启动检测失败后退回一次性发布，两个属性恒为 `Healthy`。
- **Volcano 故障重调度的优雅删除超时可以按作业配置**(!5505):新注解 `huawei.com/recover.grace-over-time`(取值 [2, 3600] 秒，先读 PodGroup,再读 Pod),覆盖 configmap 里全局的 `grace-over-time`(默认 900)。强删判定和 FaultJob 缓存过期两处都改用这个按作业取的值。
- **rack 重调度修复**(!5501):910A5 单 Pod 重调度判断 rack/sp 注解时，原来只看 `PodGroup.Annotations`,现在改看合并后的 `fJob.Annotations`(含 Pod 注解);重建超节点缓存时补上节点的 `RackID`(之前是零值)。其余 11 个 openFuyao 仓全部 EMPTY。

## 当日重要改变
- mind-cluster [新能力] `component/ascend-common/faultdetection/` 新增顶层故障检测库(framework / access / npu 三层),带进程内帧服务，并给 gRPC 接入预留了空包。https://gitcode.com/Ascend/mind-cluster/commit/8b629c506e24102347c690ee3eb4fa96becde833
- mind-cluster [API变更] DRA 对外契约扩展：设备属性新增 `chipHealth` / `networkHealth`,新增 2 个健康 DeviceClass,新增节点注解 `huawei.com/npu.unhealthy` / `huawei.com/npu.Fault`。https://gitcode.com/Ascend/mind-cluster/commit/6ccb99800fad1312fd66a7153fa2e257c1e745f3 https://gitcode.com/Ascend/mind-cluster/commit/1fccea647b741a94f86e549b3fd360f56e292733
- mind-cluster [新能力] Volcano 新增作业级注解 `huawei.com/recover.grace-over-time`,可覆盖全局优雅删除超时。https://gitcode.com/Ascend/mind-cluster/commit/0f57391583dcc437966536585f54d3519b2a95b2
- mind-cluster [行为变更] 910A5 rack 重调度改读合并后的作业注解，重建缓存时带上 RackID。https://gitcode.com/Ascend/mind-cluster/commit/624b2344164bc3ee28c1f88c27958b5f51b7cdaa

## mind-cluster: b3852d19 -> df3b9a54
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/b3852d196020ec089993532790c869b2226c26bb...df3b9a5465fc1abc3d8df6d6f5af0a825fe35904 | tag: v26.3.0-beta.2(未变)| commits=24 | files=205 | truncated=false
- 共 12 个实质提交 + 12 个 merge。目录分布:`ascend-common` 84、`ascend-for-volcano` 22、`ascend-dynamic-resource-allocation` 19、`npu-exporter` 14、`ascend-clusterops-agent` 3(仅测试),另有 PATHPREFIX 之外的 `docker/` 60、`docs/zh` 2、`helm-deploy-tool/build` 1。
- 读取方式:helper 节选只覆盖了改动量最大的少数文件(都是测试和码表),所以另拉了 compare 全量 JSON,逐文件读非测试 patch。Volcano 的 3 个提交用 `compare/{parent}...{sha}` 逐个核对了归属。

### AI 总结重点(源码 diff 为据)

#### 1. DRA × 故障检测:ResourceSlice 发布健康度(!5515–!5521)

- **`AscendDraDriver` 新增 `publisher` 和 `fault` 两个字段，构造函数多一个 `dmgr` 参数。**
  - `Start()` 发布完初始 ResourceSlice 之后，再调用 `d.fault.Start(ctx, d.allInfo.AllDevs)` 启动帧消费。
  - 初始发布(`buildDriverResources`)给所有设备一律写 `chipHealth=Healthy`、`networkHealth=Healthy`。也就是说，即使检测没起来，属性也存在，健康 DeviceClass 照样能匹配。
  <details><summary>代码依据 component/ascend-dynamic-resource-allocation/internal/driver/driver.go</summary>

  ```diff
  +	dmgr devmanager.DeviceInterface,
   ) *AscendDraDriver {
  -	return &AscendDraDriver{
  +	d := &AscendDraDriver{
  ...
  +		publisher:       newResourcePublisher(ascendDraPlugin.PublishResources, kubeClient),
   	}
  +	if dmgr != nil {
  +		d.fault = newFaultModule(dmgr, d.publisher, generation,
  +			draConfig.DraOption.NodeName,
  +			draConfig.DraOption.PresetVirtualDevice)
  +		d.fault.preparedDeviceNames = ascendDraPlugin.PreparedDeviceNames
  +	}
  @@ buildDriverResources
  +		published.Attributes[resourceapi.QualifiedName(consts.AttrChipHealth)] =
  +			resourceapi.DeviceAttribute{StringValue: ptr.To(common.HealthHealthy)}
  +		published.Attributes[resourceapi.QualifiedName(consts.AttrNetworkHealth)] =
  +			resourceapi.DeviceAttribute{StringValue: ptr.To(common.HealthHealthy)}
  @@ Start
  +	if d.fault != nil {
  +		d.fault.Start(ctx, d.allInfo.AllDevs)
  +	}
  ```
  </details>

- **两个新 DeviceClass:用 CEL 按健康属性选设备。** `npu-chip-healthy` 只要求芯片维度健康;`npu-all-healthy` 要求芯片和网络两个维度都健康。两者都限定 `deviceKind == 'physical-npu'`,所以**只对整卡生效，不覆盖 static/dynamic vNPU**。原有的 `npu.huawei.com` DeviceClass 没有改，**不按健康度过滤**:不健康的设备仍然留在 slice 里(注释写明 "Unhealthy devices remain in the slice"),是否避开坏卡由用户选哪个 DeviceClass 决定。helm 打包同步加了这两个 DeviceClass 的 meta(`helm-deploy-tool/build/helm_tool.sh`,在 PATHPREFIX 之外)。
  <details><summary>代码依据 build/ascend-dra-driver.yaml</summary>

  ```diff
  +  name: npu-all-healthy.huawei.com
  +spec:
  +  selectors:
  +  - cel:
  +      expression: >-
  +        device.driver == 'npu.huawei.com' &&
  +        device.attributes['npu.huawei.com'].deviceKind == 'physical-npu' &&
  +        'chipHealth' in device.attributes['npu.huawei.com'] &&
  +        device.attributes['npu.huawei.com'].chipHealth == 'Healthy' &&
  +        'networkHealth' in device.attributes['npu.huawei.com'] &&
  +        device.attributes['npu.huawei.com'].networkHealth == 'Healthy'
  ```
  </details>

- **发布链路：帧流 → 有界队列 → 每秒最多重发一次。**
  - `FaultAccess.Consume` 订阅 `client.Watch`,断流后按 100ms–5s 指数退避重订阅;
  - 每个帧转成 `FaultView` 放进容量 16 的队列，队列满时丢弃最旧的一个版本并计入 `dropped`;
  - `FaultPublisher` 以 `FaultRepublishPeriod = time.Second` 为周期，每个周期取一个版本发布。注释说明这是为了把 ResourceSlice 写放大限制在每秒一次;
  - `publish()` **先写 ResourceSlice,成功后才写节点注解**。slice 写失败时跳过注解，保证两者来自同一个 view。
  <details><summary>代码依据 internal/driver/fault_access.go + fault_publisher.go + fault_module.go</summary>

  ```diff
  +const FaultQueueCapacity = 16
  +	if len(fa.queue) >= FaultQueueCapacity {
  +		fa.queue[0] = nil
  +		fa.queue = fa.queue[1:]
  +		fa.dropped.Add(1)
  +const FaultRepublishPeriod = time.Second
  +// publish updates the ResourceSlice before writing the node fault annotations.
  +// A failed ResourceSlice update skips the annotation writes.
  +func (m *faultModule) publish(ctx context.Context, view *FaultView) error {
  +	if err := m.publisherTransport.PublishSlice(ctx,
  +		m.buildAnnotatedResources(view)); err != nil {
  +		return err
  +	}
  ```
  </details>

- **`PreSeparateNPU` 的卡在被占用期间报 Healthy,空闲后才报 Unhealthy。**
  - `npuFaultPublishSource.evaluatePreparedHealth` 用 plugin checkpoint 里的 `PreparedClaims`(新增 `DeviceState.preparedDeviceNames(pool)`)判断卡是否被占用:芯片维度等级为 `PreSeparateNPU` 的卡，有已 prepare 的 claim 时 `chipHealth` 改为 Healthy,否则 Unhealthy;
  - `NextView()` 每次取新版本前，会先拿占用情况重新评估上一次返回的 view,claim 释放后即使没有新帧也会重新发布。
  - 这相当于把 device-plugin 里"预隔离：在跑的任务不动，不再接新任务"的语义搬到了 DRA。
  - 边界：动态 vNPU 设备(`AllowMultipleAllocations=true`)在被占用期间同样报 Healthy。但它的 `deviceKind` 是 `dynamic-vnpu`,不会命中这两个 physical-npu DeviceClass,所以实际影响有限(推断，未核对 dynamic-vnpu DeviceClass 的 CEL)。
  <details><summary>代码依据 internal/driver/fault_module.go + internal/plugin/state.go</summary>

  ```diff
  +// evaluatePreparedHealth reports a chip at PreSeparateNPU as healthy while it is
  +// occupied by a prepared claim, and unhealthy otherwise.
  +		_, occupied := prepared[name]
  +		chipHealth := common.HealthUnhealthy
  +		if occupied {
  +			chipHealth = common.HealthHealthy
  ```
  ```diff
  +func (s *DeviceState) preparedDeviceNames(pool string) map[string]struct{} {
  +	for _, devices := range s.checkpoint.V1.PreparedClaims {
  +		for _, prepared := range devices {
  +			if prepared != nil && prepared.PoolName == pool {
  +				names[prepared.DeviceName] = struct{}{}
  ```
  </details>

- **节点注解：一个是不健康卡名列表，一个是按卡和故障类型分组的明细。**
  - `huawei.com/npu.unhealthy` 只列芯片维度 Unhealthy 的卡(例如 `"npu-2,npu-4"`),值为空时用来覆盖掉旧列表;
  - `huawei.com/npu.Fault` 是 `[]DeviceFault` 的 JSON,按 `CardNetworkUnhealthy`(参数面)和 `CardUnhealthy`(芯片/UB 超平面)分组，每个故障码带首次发生时间和等级;
  - 明细超过 128 KiB 时不写，保留旧值;
  - `kubeclient.AddAnnotation` 重构为 `AddOrPatch`(JSON Patch `add` 语义，即有则覆盖、无则新增),版本上报也走这个方法。
  <details><summary>代码依据 internal/driver/publish.go + pkg/consts/consts.go</summary>

  ```diff
  +	AnnotationNpuUnhealthy = "huawei.com/npu.unhealthy"
  +	AnnotationNpuFault = "huawei.com/npu.Fault"
  +const maxFaultAnnotationBytes = 128 * 1024
  +type DeviceFault struct {
  +	FaultType            string                       `json:"fault_type"`
  +	DeviceName           string                       `json:"device_name"`
  +	FaultLevel           string                       `json:"fault_level"`
  +	FaultCode            string                       `json:"fault_code"`
  +	FaultTimeAndLevelMap map[string]FaultTimeAndLevel `json:"fault_time_and_level_map"`
  ```
  </details>

- **故障码表随 DRA 镜像发布，唯一数据源在 faultdetection 库。** `build.sh` 从 `ascend-common/faultdetection/npu/config/data/faultCode.json` 拷进镜像的 `/usr/local/faultCode.json`(与 device-plugin 的路径相同)。`defaultFaultStart` 用 `faultaccess.NewRuntime(WithNpuDeviceManager, WithFaultCodePath)` 拉起检测，任何一步失败都返回 nil,驱动退回一次性发布，不会因此启动失败。
  <details><summary>代码依据 build/build.sh + internal/driver/fault_module.go</summary>

  ```diff
  +    # the single source of truth stays with the faultdetection library
  +    cp "${TOP_DIR}/../ascend-common/faultdetection/npu/config/data/faultCode.json"   "${TOP_DIR}"/output
  +const faultCodePath = "/usr/local/faultCode.json"
  +		runtime, err := faultaccess.NewRuntime(ctx,
  +			faultaccess.WithNpuDeviceManager(dmgr),
  +			faultaccess.WithFaultCodePath(faultaccess.DomainNpu, faultCodePath))
  ```
  </details>

#### 2. faultdetection 库本体(ascend-common,新增顶层包)

- **只有 950 注册了 generation。** `domain.GenerationFor` 只认 `api.Ascend910A5`,其他机型返回错误，宿主进程(DRA)因此不带故障功能运行。所以本期的"DRA 健康度"**实际只在 Atlas 950 类节点生效**,910B/310P 节点上两个属性恒为 Healthy,`npu-all-healthy` 对它们形同虚设。
  <details><summary>代码依据 faultdetection/npu/domain/generation.go</summary>

  ```diff
  +func GenerationFor(devType string) (Generation, error) {
  +	switch devType {
  +	case api.Ascend910A5:
  +		return NewAscend950Generation(), nil
  +	default:
  +		return nil, fmt.Errorf("fault detection: device type %q has no registered generation", devType)
  ```
  </details>

- **两个健康维度的判定规则不同。**
  - 芯片维度(`ChipRule`)取所有非参数面记录(芯片面 + UB 超平面)中最严重的等级，按等级表的 `Healthy` 标志判断。等级表里只有 `NotHandleFault` 和 `SubHealth` 是 `Healthy: true`,从 `RestartRequest` 起都算不健康;
  - 网络维度(`NetworkRule`)只看参数面记录，最严重等级**必须是 `NotHandleFault`** 才算健康，比芯片维度更严，`SubHealth` 在网络维度也算不健康;
  - 码表里没有的故障码:严重度为 Suggestion/Minor 时归 `NotHandleFault`,其余一律归 `SeparateNPU`(`UnknownCodeLevel`),默认从严。
  <details><summary>代码依据 npu/health/chip.go + network.go + npu/config/faultcode_config.go</summary>

  ```diff
  +		{Name: npu.LevelNotHandleFault, Severity: severityNotHandle, Healthy: true, ...},
  +		{Name: levelSubHealth, Severity: severitySubHealth, Healthy: true, ...},
  +		{Name: levelRestartRequest, Severity: severityRestartRequest, ...},
  ...
  +const networkHealthyLevel = npu.LevelNotHandleFault
  +	if result.RescheduleLevel != networkHealthyLevel {
  +		result.State = common.HealthUnhealthy
  ...
  +	if severity == npu.SeveritySuggestion || severity == npu.SeverityMinor {
  +		return npu.LevelNotHandleFault, false
  +	}
  +	return npu.UnknownCodeLevel, false
  ```
  </details>

- **UB 超平面用"观察窗口"区分整机交换侧故障和单卡故障。**
  - UB 端口 down(合成码 `0x81B18603`)出现后开 1 分钟的发生窗口：窗口内所有卡都报这个码时，判为交换级亚健康，每张卡派生 `UBSubHealFaultCode 0x020000002`;窗口到期仍只有部分卡报时，判为单卡隔离，派生 `UBSeparateFaultCode 0x020001002`(码表中位于 SeparateNPUCodes);
  - 恢复时开 10 分钟的恢复窗口，期间对外结论冻结，所有卡都恢复后才撤销派生码。
  - 注释多处写明 "Mirrors the device-plugin ...",说明这是**把 device-plugin 里的同一套判定搬进可复用的库**,不是新算法。
  <details><summary>代码依据 npu/flusher/ub_window.go + npu/correlate/ub.go + npu/consts.go</summary>

  ```diff
  +	ubOccurWindow = time.Minute
  ...
  +// Correlate checks the node-wide outcome before the timeout. When all devices
  +// carry the raw fault, it derives sub-health for the node. When none carry it,
  +// it revokes the derived codes. Timeout classifies the active UB faults.
  +	UBSeparateFaultCode int64 = 0x020001002
  +	UBSubHealFaultCode int64 = 0x020000002
  ```
  </details>

- **掉卡和 UBoE 由主动探测补位。**
  - 掉卡后 DCMI 订阅不会再报事件，所以 `DropCardSource` 每个周期探测一次每张卡是否就绪，只在状态翻转时合成一个 `0x40F84E00`(RestartNPUCodes 组)的发生或恢复事件;
  - `UboeCorrelator` 对原始的 `0x81078607` bonding 端口 down 记录查询端口 down 计数，按 `UBoEPreciseCode(BondingDownCnt)` 派生精确码。查询失败时保留已有派生码，原始记录消失时清除派生码。
  <details><summary>代码依据 npu/collect/dropcard.go + npu/correlate/uboe.go</summary>

  ```diff
  +const CardDropFaultCode int64 = 0x40F84E00
  +// ... synthesizes a CardDropFaultCode event on every answer edge — not-ready after ready
  +// yields one occur, ready after not-ready yields one recover
  +	ports, err := adapter.QueryPortDownCounts(ctx, cycle, c.ports, dev.ID)
  +	preciseCode := c.cfg.UBoEPreciseCode(ports.BondingDownCnt)
  ```
  </details>

- **接入层可插拔。** `access.Runtime` 按 domain 懒启动检测器(`Client(ctx, domain)`),`domainConstructors` 目前只有 `DomainNpu`。`access/inprocess` 提供进程内帧服务;`access/grpc` **只有一个空的 `doc.go`(`package grpc`)**,留出了跨进程订阅的位置。
  <details><summary>代码依据 faultdetection/access/registry.go + access/grpc/doc.go</summary>

  ```diff
  +var domainConstructors = map[string]domainConstructor{
  +	DomainNpu: npu.NewDeviceDomain,
  +}
  ...
  +package grpc
  ```
  </details>

#### 3. ascend-for-volcano

- **作业级优雅删除超时(!5505)。**
  - 新增 `getGraceOverTime(fJob)`:先取 `fJob.Annotations["huawei.com/recover.grace-over-time"]`,值在 [2, 3600] 范围内才采用，否则回退到 `ReScheduler.GraceDeleteTime`(configmap 全局值，默认 900)。
  - `isDelayingJobTimeout` 和新拆出的 `isFaultJobCacheExpired`(`maxIntervalTime + grace`)都改用这个值。
  - 新 key 被加进 `plugin/type.go` 的作业注解合并白名单，所以 PodGroup 和 Pod 上配置都能生效(PodGroup 优先)。
  - 同时删掉了 `rescheduling/type.go` 里的常量 `GraceOverTimeKey = "grace-over-time"`(只删常量，configmap 全局值仍由 `getGraceDeleteTime` 读取，不属于用户可见的移除)。
  - 文档 `01_volcano.md` / `12_k8s.md` 同步补了这个注解的说明。
  <details><summary>代码依据 internal/rescheduling/grace.go + reschedule.go + plugin/type.go</summary>

  ```diff
  +	RescheduleGraceOverTimeAnnoKey = "huawei.com/recover.grace-over-time"
  +func (reScheduler *ReScheduler) getGraceOverTime(fJob *FaultJob) int64 {
  +	if fJob != nil {
  +		if value, ok := parseGraceOverTime(fJob.Annotations[util.RescheduleGraceOverTimeAnnoKey]); ok {
  +			return value
  +		}
  +	}
  ...
  +	return reScheduler.GraceDeleteTime
  @@ isDelayingJobTimeout
  -	if nowTime-createTime > reScheduler.GraceDeleteTime {
  +	graceOverTime := reScheduler.getGraceOverTime(fJob)
  +	if nowTime-createTime > graceOverTime {
  @@ plugin/type.go
  +		util.RescheduleGraceOverTimeAnnoKey,
  ```
  </details>

- **rack 重调度的两处修复(!5501)。**
  - `singlePodReschedulingUpgradeFor910A5` / `processPendingRules` 判断 `RackAnnoKey` / `SuperPodAnnoKey` 时，原来读 `jobInfo.PodGroup.Annotations`,现在读合并后的 `fJob.Annotations`。只在 Pod 上配置 rack/sp 注解的作业，之前在 pending 达到 `tpPendingTimes` / `SpPendingTimes` 次时不会重置 `DeleteExecutedFlag`,也就不会进入按 ra-block 重调度的升级流程;
  - `reNormalJobSchedulingCache` 新增 `env` 参数，给重建出来的 `SuperNode` 填上 `getNodeRackID()`(找不到节点时为 -1)。之前 `RackID` 是零值，所有节点都像在 rack 0 里。新增 UT `TestReNormalJobSchedulingCacheRackID`。
  - 证据只覆盖本次 diff,没有逐一追踪 RackID 在 ra-block 选点里的消费点。
  <details><summary>代码依据 internal/rescheduling/reschedule_v2.go + job.go</summary>

  ```diff
  -	_, ok := jobInfo.PodGroup.Annotations[util.RackAnnoKey]
  +	_, ok := fJob.Annotations[util.RackAnnoKey]
   	if fJob.PendingSessionNum == tpPendingTimes && ok {
   		fJob.DeleteExecutedFlag = false
  @@
  +		rackID := getNodeRackID(task.NodeName, env)
  -			superPods[logicSpId] = []plugin.SuperNode{{SuperPodID: int32(superPodID), Name: task.NodeName}}
  +			superPods[logicSpId] = []plugin.SuperNode{{SuperPodID: int32(superPodID), Name: task.NodeName, RackID: rackID}}
  ```
  </details>

- **质量加固(!5481),属于防御性改动。**
  - 多处 `task.Pod == nil` 判空(`InitJobNPUTasks`、`resolveRankIndex`、`markDistributionMode` 等);
  - `heap.Pop` 和 `chipnode.buildNode` 的类型断言改为 comma-ok,失败时跳过而不是 panic;
  - `UpdateJobPendingMessage` / `recordJobPendingMessage` 加锁，后者参数从值传递改为指针(之前按值拷贝 `SchedulerJob`,锁无效);
  - `initDynamicParameters` 只在动态参数变化时打日志。
  <details><summary>代码依据 plugin/job.go</summary>

  ```diff
   func (sJob *SchedulerJob) UpdateJobPendingMessage(message, nodeName string) {
  +	sJob.Lock()
  +	defer sJob.Unlock()
  @@
  -func (sHandle *ScheduleHandler) recordJobPendingMessage(vcJob SchedulerJob) {
  +func (sHandle *ScheduleHandler) recordJobPendingMessage(vcJob *SchedulerJob) {
  +	vcJob.Lock()
  +	defer vcJob.Unlock()
  ```
  </details>

#### 4. 其他(不影响行为或仅测试)
- npu-exporter(!5526,14 个文件):错误日志补上下文(cacheKey、containerID、logicID 等);`runtime_ops.go` 对 OCI / isula 的响应判空，空 spec 时返回错误，不再空指针。
  <details><summary>代码依据 component/npu-exporter/collector/container/runtime_ops.go</summary>

  ```diff
  +		if resp == nil || resp.Container == nil || resp.Container.Spec == nil ||
  +			resp.Container.Spec.Value == nil {
  +			hwlog.RunLog.Errorf("container spec is nil in OCI response, containerID: %s", id)
  +			return v1.Spec{}, errors.New("container spec is empty in OCI response")
  ```
  </details>
- `docker/` 下 60 个 Dockerfile(在 PATHPREFIX 之外)是同一种机械改动：把 `ARCH=$(case "${TARGETPLATFORM}"...)` 和 `/build` 准备步骤从上一条 `RUN` 里拆成独立的 `RUN`,用来适配 buildkit。逐行去重后只有 2 种变更形态，没有改版本号或基础镜像。
- clusterops-agent:只恢复了 `tests/test_graph.py`、`test_skill.py`、`test_stream_api.py` 共 39 条用例，没有改产品代码。

### 后续发展方向 [AI]
- **昇腾在把 device-plugin 的故障体系"库化",由 DRA 先接入。**
  - faultdetection 的注释反复写 "Mirrors the device-plugin ..."(UB 窗口、UBoE 码、掉卡码、`/usr/local/faultCode.json` 路径),码表也以这个库为唯一数据源。可以推断下一步是让 device-plugin、noded 等组件改为消费同一个库(`access/grpc` 空包就是为跨进程订阅留的位置)。
  - 证据只覆盖本期新增代码，没有看到 device-plugin 侧的任何替换。
- **DRA 的健康度表达选了"属性 + DeviceClass",没有选"从 slice 里摘掉设备"。** 坏卡仍然发布，由 DeviceClass 的 CEL 过滤，这与上游 DRA 设备健康状态的讨论方向一致。代价是：默认的 `npu.huawei.com` DeviceClass 不避坏卡，用户要主动改用 `npu-*-healthy`。
  - 已运行 Pod 的处置(驱逐、重调度)本期**没有**任何代码，只做到"不分配新的"。
- **覆盖面目前只有 950 一代。** 910B/310P 要在 DRA 下获得健康度，得再注册 generation。下一期起跟踪 `GenerationFor` 的 case 分支数，以及 `access/grpc` 是否出现实现。
- **对我们产品的启示**:
  - 多厂商 DRA 驱动可以统一用"`chipHealth` / `networkHealth` 这类维度化属性 + 健康 DeviceClass"表达故障。把芯片和网络分成两个维度，训练作业(需要网络)和推理作业(只需要芯片)就能选不同的 class;
  - 昇腾"被占用的预隔离卡报 Healthy"这个做法值得借鉴：它避免了健康属性翻转影响正在运行的 claim,又保证释放后不再分配;
  - 作业级可覆盖的优雅删除超时(PodGroup → Pod → 全局三级回退)适合直接放进我们的故障重调度 API。

## 盲区核对(每期必做)
- **mind-cluster PATHPREFIX 与 `contents/component` 的差集**:19 个目录与清单完全一致，差集为空。
- **不带 PATHPREFIX 的全量 compare**:205 个文件中，在前缀之外的有 `docker/` 60 个(buildkit 机械改动)、`docs/zh` 2 个(grace-over-time 注解文档)、`helm-deploy-tool/build/helm_tool.sh` 1 个(两个新 DeviceClass 的 helm meta),都已在上文读过。顶层目录清单(`.devcontainer .gitcode .gitee build component docker docs helm-deploy-tool pre-commit tests`)与上期一致。
- **POC / feature 分支 HEAD**:`poc_master_superpod-defrag` 仍是 `f393144d`,`poc_master_volcano-refactor` 仍是 `8c044036`;a5_slownode_netfault `2ae7a72a`、slownode `440f7cdc`、fault-diag-online `21ba97d2`、dp-manV2.1 `3dc57d23`、branch_pre `0ad2c6ce`、resource_migration_poc `aa5fa69c` 都没有移动。
- **空壳仓实查**:`openFuyao/compute-fusion` 的 `commits?per_page=3` 仍然只有 `f436b509 Initial commit`(2026-10-23),继续不纳入扫描。
- **openFuyao 组织全量仓名核对**:12-05 刚做过，本期跳过。
- **EMPTY 真伪**:11 个 openFuyao 仓的 HEAD 都与上期锚点一致(base == head),不是假 EMPTY。锚点 12 行，等于仓数 12。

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
<!-- ANCHOR repo=npu-operator sha=c1713a9d7bd3554519384af7b982cd3cdf920e86 tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-08 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-08 -->
<!-- ANCHOR repo=mind-cluster sha=df3b9a5465fc1abc3d8df6d6f5af0a825fe35904 tag=v26.3.0-beta.2 scanned=2026-12-08 -->
