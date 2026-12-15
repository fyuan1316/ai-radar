# 昇腾算力栈 diff 雷达 2026-12-16

## 摘要

- **新代际 `Ascend960` 首次进入代码,但目前只接到了容器化和调度两层**:`ascend-common` 新增常量 `Ascend960` 与判定函数 `IsNPUResourceDeviceType()`(950/960 共用"对外资源名为 `npu`"的容器化策略:只挂 `hisi_hdc`、不挂 `dvpp_cmdlist`/`devmm_svm`、不支持虚拟设备),CDI 设备节点、mount profile、docker-runtime 都从"`== Ascend910A5`"改成调这个函数;volcano 插件新增 `Ascend960Prefix`,对 960 节点也建 PhyID→DeviceID 映射。**HEAD 里 device-plugin / DRA / npu-exporter 都还没有 `Ascend960` 字样**,设备发现、健康上报、监控这几层尚未适配。
- **volcano 新增 `chip8-node8-ra72-sp` 调度策略(每机框 9 节点 × 8 卡 = 72 NPU)**,复用 `chip8node8ra64sp` 实现、把"每机框节点数"从常量改为实例字段;超节点 NPU 上限 `maxSuperPodNPUNum` 1024→8192,**全局 `super-pod-size` 默认值 128→1024**(插件常量 + 3 份 volcano 部署 YAML + 文档同改),对所有超节点策略生效,不止 RA72。
- **A5 ranktable 的 level3 只发给申请了 DPU 的 Pod**:volcano 在 bind 时写 Pod 注解 `huawei.com/dpu.allocated.resource.name`,ascend-operator 生成 ranktable v2.0 时据此给 `Rank.DpuAllocated` 赋值,未申请 DPU 的 rank 不再补 level3。这条依赖要求**operator 与 volcano 插件一起升级**。另有两项:mind-cluster 为 9 个组件补齐 v26.3.0 的 Dockerfile 交付件(最新 tag 仍为 `v26.3.0-beta.2`);npu-container-toolkit 支持 containerd config `version = 4`。

## 当日重要改变

- mind-cluster [新能力] 新代际芯片 `Ascend960` 接入容器化链路:`ascend-common/api/default_name_v2.go` 新增 `Ascend960` + `IsNPUResourceDeviceType()`,`cdi/devnode.go`、`cdi/mount/profile.go`、`ascend-docker-runtime/runtime/process/process.go` 全部改走该判定。https://gitcode.com/Ascend/mind-cluster/commit/0e43453e044f452c213f7a5f7c84527fe623bbf5
- mind-cluster [新能力] ascend-for-volcano 新增调度策略 `chip8-node8-ra72-sp`(`SchedulePolicy8Px8Ra72Sp = "8p-8-ra72-sp"`),72 卡机框亲和调度,ra-block 允许取整机框 72。https://gitcode.com/Ascend/mind-cluster/commit/48e055a426240bf05ef513271c05457d95b5c86c
- mind-cluster [默认值变更] volcano `defaultSuperPodSize` 128→1024、`maxSuperPodNPUNum` 1024→8192,部署 YAML 的 `init-params.super-pod-size` 同改 1024。https://gitcode.com/Ascend/mind-cluster/commit/48e055a426240bf05ef513271c05457d95b5c86c
- mind-cluster [API/CRD变更] 新增跨组件 Pod 注解契约 `huawei.com/dpu.allocated.resource.name`(volcano 写、ascend-operator 读),ranktable v2.0 的 level3 按此过滤。https://gitcode.com/Ascend/mind-cluster/commit/69bb2e3c34f7e4203a27c343081982da0ba3f777

## mind-cluster: ae80d213 -> c5376784

- 比较:`ae80d2137ae777947a6a25fed5f938937e2a6366..c5376784` | tag: `v26.3.0-beta.2` | commits=32(16 个实质提交 + 16 个 merge) | truncated=false
- 读取方式:深度模式。用 python 解析整区间 compare 的 JSON(不带 PATHPREFIX 共 127 文件、未截断),读完 `component/` 下全部非测试文件的 patch;对 `0e43453e`、`48e055a4`、`69bb2e3c` 三个代码提交逐个做 `parent...sha` 下钻,确认文件归属;另对 HEAD 做 sparse checkout,核对 `Ascend960` 的引用面、`super-pod-size` 的全部消费方以及 DPU 注解的读写两端。

### AI 总结重点(源码 diff 为据)

#### 1. [新能力] `Ascend960`:与 950 共用一套"npu 资源设备类型"容器化策略

`ascend-common` 新增 `IsNPUResourceDeviceType(devType)`,950(DevType 上报为 `Ascend910A5`)与 960 都返回 true。原先 CDI 和 docker-runtime 里散落的 `devType == Ascend910A5` / `!= Ascend910A5` 都改调这个函数,因此 960 自动继承 950 的设备节点集合:只挂 `hisi_hdc`,不挂 `dvpp_cmdlist` 和 `devmm_svm`。

<details><summary>代码依据 component/ascend-common/api/default_name_v2.go、cdi/devnode.go</summary>

```diff
+	// Ascend960 is the normalized name of the Ascend 960 device type
+	Ascend960 = "Ascend960"
 ...
+// IsNPUResourceDeviceType reports whether the DevType uses "npu" as its external
+// resource device type, which is the case for the Ascend950/960 generations
+// ... containerization policy: hisi_hdc only, no dvpp_cmdlist / devmm_svm, no virtual device.
+func IsNPUResourceDeviceType(devType string) bool {
+	return devType == Ascend910A5 || devType == Ascend960
+}
@@ cdi/devnode.go GenerateSharedNodes
-	if devType != api.Ascend910A5 {
+	if !api.IsNPUResourceDeviceType(devType) {
 		appendDeviceNode(&devices, dvppCmdList, hostFsPrefix)
 ...
-		if devType == api.Ascend910A5 {
+		if api.IsNPUResourceDeviceType(devType) {
 			appendDeviceNode(&devices, hisiHdc, hostFsPrefix)
```
</details>

- mount profile:新增 `api.Ascend960` 作为独立的 generation key,挂载项与 950 一样(UB 路径 + `npuResourceDevicePaths`,不含 `/var/queue_schedule`,包含 HCCL topology 路径)。`generationKey()` 对 960 映射到它自己,不像 950 那样从 `Ascend910A5` 改名为 `Ascend950`。所以**用户自定义的 `mounts.json` 要为 960 单独写 `Ascend960` 键**。

  <details><summary>代码依据 component/ascend-common/cdi/mount/profile.go</summary>

  ```diff
  -	a950Paths := []string{
  +	npuResourceDevicePaths := []string{
  ...
   		ascend950Gen: []MountEntry{
   			{Paths: ubPaths, Type: ubType},
  -			{Paths: a950Paths},
  +			{Paths: npuResourceDevicePaths},
  +		},
  +		api.Ascend960: []MountEntry{
  +			{Paths: ubPaths, Type: ubType},
  +			{Paths: npuResourceDevicePaths},
   		},
  -// in the config; every other DevType maps to itself.
  +// in the config; every other DevType (including Ascend960) maps to itself.
  ```
  </details>

- docker-runtime:`GetDeviceTypeByChipName()` 对 `Ascend960*` 前缀返回 `Ascend960`,`managerDevicesMap` 给 960 复用 `ascend910A5ManagerDevices`。`DcV2Manager.DcCreateVDevice/DcDestroyVDevice` 的报错文案从 "ascend 950 not support virtual device" 改成 "npu resource device type not support virtual device",即 **960 同样不支持 vNPU 虚拟设备**。

  <details><summary>代码依据 component/ascend-docker-runtime/runtime/process/process.go、dcmi/dcManager.go</summary>

  ```diff
   	managerDevicesMap = map[string][]string{
   		Ascend910A5: ascend910A5ManagerDevices,
  +		Ascend960:   ascend910A5ManagerDevices,
   	}
  +	// This uses HasPrefix because 960 chips have specific prefix pattern: Ascend960XX
  +	if strings.HasPrefix(chipName, api.Ascend960) {
  +		return Ascend960
  +	}
  -	if devType != "" && devType != Ascend910A5 {
  +	if devType != "" && !api.IsNPUResourceDeviceType(devType) {
   		dPath := devicePath + dvppCmdList
  @@ dcManager.go
  -	return -1, fmt.Errorf("create error, ascend 950 not support virtual device")
  +	return -1, fmt.Errorf("create error, npu resource device type not support virtual device")
  ```
  </details>

- 调度侧(随 RA72 提交一起进来):`plugin/const.go` 新增 `Ascend960Prefix = "Ascend960"`。`NPUNode.initNPUNodeByNodeInf` 和 `SetNPUTopologyToPodFn` 原来只对 950 做"机框级 PhyID→DeviceID 转换",现在 960 也做,即 960 同样使用机框范围内的物理 ID。

  <details><summary>代码依据 component/ascend-for-volcano/plugin/node.go、internal/npu/base/task.go</summary>

  ```diff
  -	// build PhyIdToDeviceIdMap in Ascend 950
  -	if ok && strings.HasPrefix(chipName, Ascend950Prefix) {
  +	// Build the physical ID to device ID map for chips using rack-wide physical IDs.
  +	if ok && (strings.HasPrefix(chipName, Ascend950Prefix) || strings.HasPrefix(chipName, Ascend960Prefix)) {
  ```
  </details>

- **覆盖边界(HEAD 实查)**:`grep -rl Ascend960` 在 HEAD 的 Go 代码里只命中 `ascend-common`(api + mount)、`ascend-for-volcano`(const/node/task)和 docker-runtime(本次 sparse checkout 未包含该目录,依据是 patch);`ascend-device-plugin`、`ascend-dynamic-resource-allocation`、`npu-exporter` 都是 **0 处**(这三个组件引用 `Ascend910A5` 的非测试文件共 36 个)。960 节点目前能被调度、容器能挂上设备,但**谁来发现 960 设备并打 `npu` 资源/标签、健康和指标怎么上报,代码里还没有**。

#### 2. [新能力] volcano `chip8-node8-ra72-sp`:每机框 9 节点,复用 ra64 实现

- 新增 `Chip8Node8Ra72Sp = "chip8-node8-ra72-sp"`,在 `policy910HandlerMap` / `card910Factory` 里映射到 `chip8node8ra64sp.New(SchedulePolicy8Px8Ra72Sp)`。`IsSuperPodJob()` 和重调度的 `is910A5SuperPodJob()` 都把它算作超节点任务(后者意味着 RA72 走 910A5 的优雅删除/重调度流程)。
- 结构体新增字段 `rackNodeNum`,由 `getRackNodeNum(name)` 在 `New()` 里赋值(RA72 取 9,其余取 8)。原来所有使用包级常量 `rackNodeNum` 的地方都改成 `tp.rackNodeNum`,包括选策略、空闲机框统计、拓扑数组、重调度和 `selectOneSpBlock`。`rackNpuTopType` 的数组维度从 `[8][8]` 扩成 `[9][8]`,RA64 也用这个尺寸,只是多出的一行留空。
- ra-block 校验:上限从常量 `rackNPUNumber=64` 改为 `rackNodeNum*8`;"必须是 2 的幂"之外**单独放行 RA72 下的整机框 72**,不是 2 的幂的值里只有这一个能通过。

  <details><summary>代码依据 component/ascend-for-volcano/internal/npu/policy/chip8node8ra64sp/{const,base,frame,job,type}.go</summary>

  ```diff
  -	rackNodeNum = 8
  +	rackNodeNum  = 8
  +	rackNodeNum9 = 9
  -	rackNPUNumber     = 64
  -	maxSuperPodNPUNum = 1024
  +	maxSuperPodNPUNum = 8192
  @@ base.go
  +func getRackNodeNum(name string) int {
  +	if name == SchedulePolicy8Px8Ra72Sp {
  +		return rackNodeNum9
  +	}
  +	return rackNodeNum
  +}
  @@ frame.go
  -	m := &chip8node8ra64sp{}
  +	m := &chip8node8ra64sp{rackNodeNum: getRackNodeNum(name)}
  -	if tp.NPUTaskNum <= npuTaskNum8 {
  +	if tp.NPUTaskNum <= tp.rackNodeNum {
   		return RackSchedule
  @@ job.go checkTpBlockNum
  -	if tp.TpBlockNPUNum > rackNPUNumber || tp.TpBlockNPUNum < miniTpBlockNum {
  +	if tp.TpBlockNPUNum > tp.rackNodeNum*nodeNPUNum || tp.TpBlockNPUNum < miniTpBlockNum {
  -	if (tp.TpBlockNPUNum & (tp.TpBlockNPUNum - 1)) != 0 {
  +	if (tp.TpBlockNPUNum&(tp.TpBlockNPUNum-1)) != 0 &&
  +		!(tp.rackNodeNum == rackNodeNum9 && tp.TpBlockNPUNum == rackNodeNum9*nodeNPUNum) {
  @@ type.go
  -type rackNpuTopType [rackNodeNum][nodeNPUNum]bool
  +type rackNpuTopType [rackNodeNum9][nodeNPUNum]bool
  +	SchedulePolicy8Px8Ra72Sp = "8p-8-ra72-sp"
  ```
  </details>

- 选策略阈值有一处行为变化:RA64 下原来是 `NPUTaskNum <= npuTaskNum8(8)` 时走 `RackSchedule`,现在是 `<= tp.rackNodeNum`(RA64 仍是 8,RA72 是 9),所以 RA64 不受影响。`getUsableNPUIndex` 新增 `num >= 0` 防护,负数索引不再被 `%` 映射到某张卡上。

#### 3. [默认值变更] `super-pod-size` 默认 128→1024:作用于全部超节点策略

`defaultSuperPodSize` 定义在 `plugin/const.go`,是全局常量。HEAD 实查它的消费方:`plugin/factory.go` 把它写入 `FrameAttr.SuperPodSize`,A3 `ascend910a3/superpod`、`chip8node8sp`、`chip8node8ra64sp` 三套策略都读这个值,用于 `spBlock > SuperPodSize` 校验、`maxMultiple` 循环上界和超节点实际规模超限检查。同时 `getSizeOfSuperPod()` 在配置里**没有这个键**时直接返回默认值,不再走"读取失败"的告警日志。

<details><summary>代码依据 component/ascend-for-volcano/plugin/{const,factory}.go、build/volcano-v1.{9,12,15}.0.yaml</summary>

```diff
-	defaultSuperPodSize = 128
+	defaultSuperPodSize = 1024
@@ factory.go getSizeOfSuperPod
+	if _, configured := configurations[sizeOfSuperPodKey]; !configured {
+		return defaultSuperPodSize
+	}
@@ volcano-v1.15.0.yaml (v1.9/v1.12 同)
-    "useClusterInfoManager":"true","self-maintain-available-card":"true","super-pod-size": "128", "reserve-nodes": "2",
+    "useClusterInfoManager":"true","self-maintain-available-card":"true","super-pod-size": "1024", "reserve-nodes": "2",
```
</details>

- 影响(HEAD 读码):没有显式写 `super-pod-size` 的集群,当某个超节点的实际节点数超过 128 时,原来两套策略都会出问题:`chip8node8sp` 的分类函数直接返回错误 `super-pod-size is smaller than superPod's node size`,A3 `superpod` 则把这个超节点整个 `continue` 跳过、不参与调度。现在上限放到 1024 节点,这类大超节点可以直接被调度。反过来,这些上限检查本来能帮忙发现"`super-pod-size` 配小了",默认值放大后,**省略该参数时这个检查基本不再触发**。文档 `05_volcano.md` 参数表同步改为 1024,并写明"省略该参数时也用 1024"。

#### 4. [API/CRD变更] DPU 注解契约:ranktable level3 只发给申请了 DPU 的 rank

- volcano 侧:新增 `util.GetTaskAllocatedDpuResNames()`。它读取节点注解 `huawei.com/dpu.resource.name`(由 dpu-dp 写入的逗号分隔资源名),取出其中被 task `Resreq.ScalarResources` 申请了的名字。与 `IsRdmaTask` 不同,**只申请了部分 DPU 资源也算**。`SetNPUTopologyToPodFn` 新增调用 `setDpuResNameToPod`,在 bind 时把结果写入 Pod 注解 `huawei.com/dpu.allocated.resource.name`;为空时删除该注解,这样重调度到没有 DPU 的节点后不会留下旧值。
- ascend-operator 侧:`Rank` 新增不参与序列化的字段 `DpuAllocated`。`addPodInSuperPodScene` 用 `podHasDpuRequest(pod)` 判断注解是否非空,`GatherServerList` 在补 level 元素时对 `level == level3 && !rank.DpuAllocated` 直接 `continue`,level2 照旧补全。

<details><summary>代码依据 component/ascend-for-volcano/internal/npu/base/task.go、component/ascend-operator/pkg/ranktable/v2dot0/ranktable.go</summary>

```diff
 	tp.setRealUsedNpuToPod(task, top, topologyRealStr, node)
+	tp.setDpuResNameToPod(task, node)
 ...
+func (tp *NPUHandler) setDpuResNameToPod(task *api.TaskInfo, node plugin.NPUNode) {
+	names := util.GetTaskAllocatedDpuResNames(task, node.Annotation)
+	if len(names) == 0 {
+		// the pod may be rescheduled to a node without dpu, clear the stale annotation
+		delete(task.Pod.Annotations, util.PodAllocatedDpuResNameKey)
+		return
+	}
+	task.Pod.Annotations[util.PodAllocatedDpuResNameKey] = strings.Join(names, ",")
+}
@@ ranktable.go
+	dpuAllocated := podHasDpuRequest(pod)
 ...
+		rank.DpuAllocated = dpuAllocated
 ...
+			// only the ranks whose pod requested the dpu resource can own level3 entries,
+			// level2 is supplemented regardless of the dpu allocation
+			if level == level3 && !rank.DpuAllocated {
+				continue
+			}
```
</details>

- **升级顺序约束(推断)**:HEAD 实查,写这个注解的只有 `ascend-for-volcano/internal/npu/base/task.go`,读它的只有 `ascend-operator/pkg/ranktable/v2dot0/ranktable.go`。如果只升级 operator、volcano 插件还是旧版,所有 Pod 都不会有这个注解,**A5 超节点任务的 ranktable 会把 level3 全部丢掉**。用非 Ascend volcano 插件的调度器时也一样。operator 读注解而不 watch 节点,是有意不增加对 apiserver 的访问(注释原文 "without watching nodes"),代价是两个组件的版本必须配对。

#### 5. 其余(交付件 / 重命名 / 文档)

- `docker/` 顶层(不在 PATHPREFIX 内,靠全量 compare 发现):device-plugin、DRA、operator、clusterd、dpu-exporter、infer-operator、k8s-rdma-shared-dev-plugin、npu-exporter 各新增 `v26.3.0/Dockerfile.{openeuler,ubuntu}`,clusterops-agent 新增 `v26.3.0/Dockerfile`,共 9 个组件。DRA 的 `OVERVIEW.zh.md` 在 v26.3.0 段新增"NPU 硬件故障检测(POC)",列出 `npu-chip-healthy` / `npu-all-healthy` 两个按健康状态筛选的 DeviceClass,适用 950PR/950DT,并给出 6 个 DeviceClass 的部署回显;删掉了"暂不支持动态虚拟化"的说法。HEAD 的 `build/ascend-dra-driver.yaml` 里 `static-vnpu` / `dynamic-vnpu` / `npu.ext` 早已存在,10-17、10-30 期已报,本期只是文档跟上。该文档指向的 `releases/v26.3.0` 目前在 tags 里还查不到(最大 semver 是 `v26.3.0-beta.2`)。https://gitcode.com/Ascend/mind-cluster/commit/1c067a5942bacb4b469b4cc0f07404e99667358b
- device-plugin / DRA / noded / npu-exporter 的 `build/Dockerfile.openeuler` 在 yum 安装列表里加了 `man-db`(随 umdk 文档提交,无逻辑改动)。
- clusterops-agent 两处纯重命名:`query_api._run`→`_execute_tool`,`build_result(core_ok=)`→`executed=`,语义不变(`executed=False` 时 status 为 `error`,data 为 None)。
- `.gitcode/workflows/.build_job.yml` 把 job 名 `JOB_compile`/步骤名 `compile` 改为 `build`(CI 度量命名),不影响产物。
- `docs/zh` 共 26 个文件:`06_dpu_scheduling.md` 新增一节,列出容器内使用 UB 网卡所需的 RDMA 字符设备和 `hrn5` 驱动库,说明 docker-runtime 通过 `ASCEND_RDMA_DEVICES` 自动挂载,以及 `NODRV` 下跳过驱动挂载;`06_api/11_k8s_rdma_shared_dev_plugin.md` 删掉 93 行;Gloo 建链主机优化说明;故障诊断类型表 xlsx。均为文档,未逐行展开。

### 后续发展方向 [AI]

- **960 正在按 950 的路径逐层接入**:本期 960 已接到"容器化 + 调度",依据是第 1 条的 `IsNPUResourceDeviceType` 和 `Ascend960Prefix`。按 950 的节奏,下一步应是 device-plugin/DRA 的设备枚举和 npu-exporter 的指标适配。DRA 的 `DraGenerationInterface` 是按代际实现的,看到新增 960 那一代的实现,才算 DRA 侧落地。证据只覆盖 HEAD 的 grep,未见任何 960 设备发现代码。
- **超节点规模往上抬了一个数量级**:单超节点上限从 1024 NPU 提到 8192 NPU,默认值从 128 提到 1024 节点,加上 72 卡机框(第 2、3 条)。调度器正在为更大的超节点和非 2 的幂机框做准备,RA72 允许 ra-block=72 就是第一个特例。证据只覆盖 volcano 插件,未见对应的 ranktable/clusterd 规模调整。
- **调度器→operator 之间改用 Pod 注解传递分配结果**:`dpu.allocated.resource.name` 是继 `huawei.com/AscendReal` 等 bind 期注解之后又一个跨组件契约(第 4 条)。对我们的启示:如果要替换昇腾自带的 volcano 插件、改用我们自己的调度器,这些注解都得照写,否则 ascend-operator 生成的 ranktable 会静默降级。

## npu-container-toolkit: c720a3b8 -> de8da78c

- 比较:`c720a3b8d142b188cc3baca1ae08ffce98a7f27e..de8da78c` | tag: `v26.12.0-rc.1` | commits=2(`!19 fix: support containerd config version 4` 及其 merge) | truncated=false

### AI 总结重点(源码 diff 为据)

- `src/runtime/containerd.rs`:`register_oci_runtime` 的 match 从 `Some(3)` 扩成 `Some(3 | 4)`,v3 和 v4 共用改名后的 `register_oci_runtime_v3_v4`,即都注册到 `plugins."io.containerd.cri.v1.runtime".containerd.runtimes`。读取 `version` 从 `self.doc["version"]` 改成 `self.doc.get("version")`,缺这个键时不再 panic,而是走报错分支。报错信息也写全了:配置文件路径、实际 version 值(缺失时显示 `<missing>`),并提示期望 2/3/4。

  <details><summary>代码依据 src/runtime/containerd.rs</summary>

  ```diff
  -    fn register_oci_runtime_v3(&mut self, name: &str, binary: &str) {
  +    // Config versions 3 and 4 share the CRI runtime registration schema.
  +    fn register_oci_runtime_v3_v4(&mut self, name: &str, binary: &str) {
  -        match self.doc["version"].as_integer() {
  +        match self.doc.get("version").and_then(toml::Item::as_integer) {
  -            Some(3) => {
  +            Some(3 | 4) => {
  -            _ => bail!("unsupported container runtime config"),
  +            _ => bail!(
  +                "unsupported container runtime config {}: version {}; expected integer 2, 3 or 4",
  ```
  </details>

- **没进 RC**:`release-26.12.0-rc.1...master` 实查多出的正是 `08ad67b2` + `de8da78c` 两条,所以 `v26.12.0-rc.1` 遇到 containerd 2.2+ 默认生成的 `version = 4` 配置仍会报 unsupported。https://gitcode.com/openFuyao/npu-container-toolkit/commit/08ad67b2caca5f611744ebd1857705425065bc91

### 后续发展方向 [AI]

- 补的是新版 containerd 的配置兼容性,是"对标 nvidia-container-toolkit"的基础能力,算不上新能力。v4 写在 CRI v1 runtime 同一路径下,说明它只是把 v4 当 v3 的超集处理,没有做 v4 特有字段的适配。证据只覆盖这一个文件。

## 本期无实质改动

<details><summary>10 个仓(锚点已保留)</summary>

- npu-operator —— 无新提交
- npu-driver-installer —— 无新提交
- vNPU —— 无新提交
- npu-node-provision —— 无新提交
- npu-dra-plugin —— 无新提交
- npu-feature-discovery —— 无新提交
- volcano-ext —— 无新提交
- ub-network-device-plugin —— 无新提交
- ub-network-bandwidth-operator —— 无新提交
- equivalent-compute-unit —— 无新提交

</details>

## 盲区核对(每期必做)

- **不带 PATHPREFIX 的全量 compare**:127 个文件、未截断。顶层目录分布:`component`(56)、`docker`(44)、`docs`(26)、`.gitcode`(1)。**`helm-deploy-tool` 本期 0 文件**。前缀之外的 `docker/` 为 v26.3.0 镜像交付件(已读,见 mind-cluster 第 5 条),`.gitcode` 为 CI 命名改动(已读)。
- **`contents/component?ref=master` 目录差集**:19 个目录 vs 19 个 PATHPREFIX,双向差集为空。
- **顶层目录**(`git/trees/master`):`.devcontainer / .gitcode / .gitee / build / component / docker / docs / helm-deploy-tool / pre-commit / presmoke`,与上期一致。
- **`presmoke/cases` 能力域**:23 个目录,与上期完全一致,无增减;本期 compare 中没有 presmoke 改动。
- **mind-cluster tag**:按 semver 最大仍为 `v26.3.0-beta.2`,虽然已有 v26.3.0 交付件和文档,但还没打 `v26.3.0` 正式 tag。
- **openFuyao RC 盲区**:本期只有 npu-container-toolkit 的 master 有新提交,已核实它没进 `release-26.12.0-rc.1`;其余仓 master 未动,与上期结论相同。
- **空壳仓实查**:`repos/openFuyao/compute-fusion/commits?per_page=3` 仍只有 `f436b509 Initial commit`(2026-10-23),继续不纳入扫描。
- **锚点 tag 并列**:`npu-driver-installer`(`v26.9.0`)、`npu-node-provision`(`v26.6.0`)两行锚点的 tag 仍显示旧值,原因同上期(多个 tag 指向同一 commit,helper 按日期排序时并列),两仓实际都已有 `v26.12.0-rc.1`。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=equivalent-compute-unit sha=5f6b90863b1b128dc6295d46361da3d1d80d37b6 tag=— scanned=2026-12-16 -->
<!-- ANCHOR repo=mind-cluster sha=c5376784c594de31e846bf124853de8b7fb41c19 tag=v26.3.0-beta.2 scanned=2026-12-16 -->
<!-- ANCHOR repo=npu-container-toolkit sha=de8da78ca68c2492c3a3ef2241d0a6703ab2d250 tag=v26.12.0-rc.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.12.0-rc.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-16 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.12.0-rc.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-16 -->
<!-- ANCHOR repo=npu-operator sha=67d74bebc19accfa7891f3882491011bab249a1e tag=v26.12.0-rc.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-16 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=b7139a93f914c5474d50cc99c21f8766cc0e71e3 tag=v26.12.0-rc.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.12.0-rc.1 scanned=2026-12-16 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-16 -->
