# 昇腾算力栈 diff 雷达 2026-12-09

## 摘要
- **DRA 节点故障明细注解改名，健康度整体标为 POC**(!5522):`huawei.com/npu.Fault` 改为全小写 `huawei.com/npu.fault`(上期 digest 按旧名记录，已失效)。同批文档把 `chipHealth` / `networkHealth` 属性、两个健康 DeviceClass、节点故障注解**全部标为"概念验证(POC)特性"**,并给出用 ConfigMap 覆盖 `/usr/local/faultCode.json` 的挂载方式。
- **clusterd 修复 UCE/HCCL 重试故障在亚健康跳过路径上被去重吞掉**(!5544):新增 `pruneMissingRetryFaults`。之前在亚健康跳过期间消失的重试类故障，其 key 会残留在 `currentFaults` 里，再次出现时被当成旧故障去重，不再触发 `FaultOccurEvent`,导致"多次 UB 链路快恢概率失败"。
- **ub-host-device-cni 的 inheritHostIP 改为同时搬迁策略路由**(!5445):把容器网卡继承的 host 地址扩展到"源地址匹配的 ip rule + rule 所指路由表中的路由";DEL 时在移回 host 前抓取、移回后重放。UB 模式一次只挂一个设备,NAD `device` 直接作为 host 网卡名使用。npu-operator 补齐 910 `d803` 的 NodeFeatureRule;其余 10 个 openFuyao 仓 EMPTY。

## 当日重要改变
- mind-cluster [API变更] DRA 节点注解键 `huawei.com/npu.Fault` → `huawei.com/npu.fault`(只差大小写，按旧键读取的消费方会读不到);健康属性/DeviceClass/注解在文档中标为 POC。https://gitcode.com/Ascend/mind-cluster/commit/7c3e857a814974c7c2318dc42690c360fc167ea4
- mind-cluster [行为变更] clusterd 在亚健康跳过路径上清理残留的 UCE/HCCL 重试故障 key,重复发生的重试故障可以再次触发恢复流程。https://gitcode.com/Ascend/mind-cluster/commit/9a27514f56053310d0dcc660de99b377c007dbb5
- mind-cluster [行为变更] ub-host-device-cni 继承 host IP 时连同源地址策略路由和对应路由表一起搬进容器,DEL 时重放回 host;去掉多设备循环。https://gitcode.com/Ascend/mind-cluster/commit/2cff85ea13201a33e6b33540406558e7f93da17e
- npu-operator [新机型纳管] chart 的 NodeFeatureRule 新增 PCI `19e5:d803`(910 系列)规则，此前这类节点不会被识别为 NPU 节点。https://gitcode.com/openFuyao/npu-operator/commit/6c34d9e11db59da89e2cb8e108bea8ac59e5f042

## mind-cluster: df3b9a54 -> e57e2e6a
- 比较: https://gitcode.com/Ascend/mind-cluster/compare/df3b9a5465fc1abc3d8df6d6f5af0a825fe35904...e57e2e6a28aaf526f8be6f0cf5472f8804cd9195 | tag: v26.3.0-beta.2(未变)| commits=14(7 实质 + 7 merge)| files=300(截断)| truncated=true
- 读取方式:helper 落入 `__OVERVIEW__`,原因是**截断而不是积压**。版权头统一提交 `5b7898d5`(`chore: 源码文件头统一版权声明-part1`)单个提交就超过 300 个文件(`stats.too_large=true`),把整区间 compare 的文件位占满了。因此对其余 6 个实质提交逐个做 `compare/{parent}...{sha}` 下钻(均未截断，共 28 个文件),逐文件读了 patch。版权提交的前 300 个文件用脚本筛过非注释改动，只剩 4 个文件：新增的 `.gitcode/opensource-repo-layout.yaml`(版权扫描目录分类)、`.pre-commit-config.yaml` 给 3 个 hook 加 `exclude: _pb2(_grpc)?\.py$`、`deviceswitch/library.h` 的大括号换行格式化、`devmanager_v2.go` 补 License 正文;没有逻辑改动。300 之后被截掉的部分没有看到(提交标题是 part1,推断同质)。

### AI 总结重点(源码 diff 为据)

#### 1. DRA 故障上报：注解改名 + POC 定位 + 码表可覆盖(!5522)

- **`AnnotationNpuFault` 的值从 `huawei.com/npu.Fault` 改为 `huawei.com/npu.fault`**。DRA 上线这个注解刚 1 天，按 12-08 期记录的大写键读取的消费方会直接读不到。测试同步改为断言小写键。
  <details><summary>代码依据 component/ascend-dynamic-resource-allocation/pkg/consts/consts.go</summary>

  ```diff
   	// AnnotationNpuFault carries active fault details grouped by device and fault type.
  -	AnnotationNpuFault = "huawei.com/npu.Fault"
  +	AnnotationNpuFault = "huawei.com/npu.fault"
  ```
  </details>

- **文档把整套健康度能力标为 POC。** 安装确认、手动部署、API 三处文档都加了 `> [!NOTE] ... 属于Ascend DRA的概念验证(POC)特性`,覆盖健康 DeviceClass、设备健康属性和节点故障注解。确认步骤里只对 "Ascend 950PR&950DT 系列产品" 节点给出查看健康属性与注解的命令，与上期发现的"只有 `Ascend910A5` 注册了 generation"一致。
  <details><summary>代码依据 docs/zh/scheduling/03_installation_guide/03_confirming_status.md</summary>

  ```diff
  +> [!NOTE]
  +> 以下涉及的健康DeviceClass、设备健康属性及节点故障注解属于Ascend DRA的概念验证（POC）特性。
  ...
  +4. 对于部署<term>Ascend 950PR&950DT系列产品</term>的节点，查看该节点的ResourceSlice与节点故障明细。
  +    kubectl get node node1 -o 'go-template={{index .metadata.annotations "huawei.com/npu.fault"}}{{"\n"}}'
  ```
  </details>

- **故障码表可以用 ConfigMap 覆盖，只在启动时读一次。** 文档给出创建 `dra-fault-code` ConfigMap、以 `subPath` 挂载到 `/usr/local/faultCode.json` 的做法;更新后要重启 DRA Pod;读取或校验失败时故障检测继续运行，所有码按"未收录"处理。
  <details><summary>代码依据 docs/zh/scheduling/05_developer_guide/.../13_ascend_dynamic_resource_allocation.md</summary>

  ```diff
  +    - name: dra-fault-code
  +      mountPath: /usr/local/faultCode.json
  +      subPath: faultCode.json
  +      readOnly: true
  +   DRA启动故障检测时读取一次故障码表。更新ConfigMap后需要重启DRA Pod。同一故障码只可配置一次。...文件读取或校验失败时，DRA记录错误，故障检测继续运行，所有故障码按未收录处理。
  ```
  </details>

- **API 文档补全了几条上期代码里没直接看到的语义**(以下只有文档依据，未回到代码核对):
  - 检测节奏:启动时立即跑首轮;之后由故障事件订阅提前触发，或在上一轮结束 5 秒后触发;
  - **参数面故障码如果被配成重启类级别，加载码表时会降为 `NotHandleFault`**(参数面故障不触发重启);
  - `fault_code` 用大写十六进制，不带 `0x`,不足 8 位补前导零;
  - ResourceSlice 和节点注解异步写入，短时间内可能对应不同的故障版本。
  - 表 4 同时订正了 ResourceSlice 结构描述：`spec.devices` 直接挂在 Slice 下(旧文档写成 `spec.slices[].devices[]`),新增 `resourceSliceCount: 1`,`spec.nodeName` 只取环境变量 `NODE_NAME`。
  <details><summary>代码依据 docs/zh/scheduling/06_api/17_ascend_dynamic_resource_allocation.md</summary>

  ```diff
  +首次上报的芯片和网络健康属性均为`Healthy`。对于部署<term>Ascend 950PR&950DT系列产品</term>的节点，DRA启动故障检测时立即执行首轮检测。后续检测由故障事件订阅通知提前触发，或在上一轮检测结束5秒后触发。
  ...
  +DRA先确定单个故障码的重调度级别，再汇总对应维度的最高有效级别。参数面故障码若配置到重启类级别，加载故障码表时会降为`NotHandleFault`。
  ...
  -| spec.slices[].devices[] | 设备列表 | 本节点枚举到的全部NPU设备，每张卡一个Device对象。 |
  +| spec.pool.resourceSliceCount | Slice数量 | 当前资源池包含的Slice数量为1。 |
  +| spec.devices | 设备列表 | 本节点枚举到的NPU设备。 |
  ```
  </details>

#### 2. clusterd:亚健康跳过路径上的重试故障 key 清理(!5544)

- **`notifyFaultInfoForJob` 在 `skipHandleSubHealthyFaults` 为真、提前返回之前，先调用新增的 `pruneMissingRetryFaults`。** 这个函数在锁内删除 `s.currentFaults[jobId]` 里所有以 `_UceFaultType` / `_HcclFaultType` 结尾的 key。
  - 原问题(函数注释原文的意思):亚健康跳过路径提前返回，不走 `getAdditionFault`,所以 `currentFaults` 不会刷新;期间已经消失的 UCE/HCCL 重试故障 key 会残留，**同一故障再次发生时被去重掉，不会重新触发 `FaultOccurEvent`**,对应提交标题里的"多次 UB 链路快恢概率失败"。
  - 注意实现和注释不完全一致：注释说"删掉最新快照里已经不存在的 key",代码实际是**无条件删掉所有重试类 key**,没有和 `info` 里的快照比对(`info` 只用到 `JobId`)。效果是亚健康期间仍存在的重试故障，下一次也会被当作新故障。UT 只覆盖了"UCE/HCCL 被删、Normal 保留"这一种情况。
  <details><summary>代码依据 component/clusterd/pkg/application/recover/fault_recover_service.go</summary>

  ```diff
   	if s.skipHandleSubHealthyFaults(controller, &faultInfo) {
  +		s.pruneMissingRetryFaults(faultInfo)
   		hwlog.RunLog.ErrorfWithLimit(constant.SubHealthyState, ...
   		return
  ...
  +func (s *FaultRecoverService) pruneMissingRetryFaults(info constant.JobFaultInfo) {
  +	s.lock.Lock()
  +	defer s.lock.Unlock()
  +	previous := s.currentFaults[info.JobId]
  +	for key := range previous {
  +		if strings.HasSuffix(key, "_"+constant.UceFaultType) ||
  +			strings.HasSuffix(key, "_"+constant.HcclFaultType) {
  +			delete(previous, key)
  ```
  </details>

#### 3. ub-host-device-cni:策略路由随网卡搬迁(!5445)

- **`hostAddrs` 新增 `rules` 字段，`listHostAddrs` 的取数方式从"网卡上的路由"改成"策略路由"。**
  - 旧逻辑:`netlink.RouteList(link)`,只取挂在这张网卡上的路由;
  - 新逻辑:`netlink.RuleList` 列出全部 ip rule,保留 `Src` 覆盖本网卡任一非 link-local 地址、且 `Table` 非 UNSPEC 的 rule,再按 (family, table) 去重，用 `RouteListFiltered(..., RT_FILTER_TABLE)` 拉取该表的全部路由。
  - 也就是说，继承 host IP 的 UB 网卡**带着源地址策略路由进入容器**,多网卡各走各的路由表这一配置在容器内仍然有效。
  - `applyHostAddrs` 按"地址 → rule → 路由"的顺序写入;写入前用 `ruleIdentity`(family+mark+String)对比目标 ns 里已有的 rule,已存在的跳过。
  <details><summary>代码依据 component/ub-host-device-cni/cmd/main.go</summary>

  ```diff
   type hostAddrs struct {
   	addrs  []netlink.Addr
  +	rules  []*netlink.Rule
   	routes []netlink.Route
   }
  -	routes, err := netlink.RouteList(link, netlink.FAMILY_ALL)
  +	rules, err := netlink.RuleList(netlink.FAMILY_ALL)
  ...
  +			if rule.Src.Contains(addrs[j].IP) {
  ...
  +		routes, err := netlink.RouteListFiltered(family, &netlink.Route{Table: rule.Table}, netlink.RT_FILTER_TABLE)
  ```
  </details>

- **`cmdDelUB` 新增回滚重放。** 开启 `InheritHostIP` 时，在容器 ns 里读出网卡 alias(ADD 时记录的 host 原名)并 `listHostAddrs`;`moveLinkOut` 之后，在 host ns 里把地址、rule、路由重新写回。alias 为空直接报错。之前 DEL 只把网卡移回，host 侧的 IP 和路由不会恢复。
  <details><summary>代码依据 component/ub-host-device-cni/cmd/main.go</summary>

  ```diff
  +		// The alias holds the host name recorded by ADD.
  +		hostDevName = link.Attrs().Alias
  +		if hostDevName == "" {
  +			return fmt.Errorf("failed to find original ifname for %q (alias is not set)", args.IfName)
  +		}
  +		ha, herr = listHostAddrs(link)
  ...
  -	return moveLinkOut(containerNs, args.IfName)
  +	if err := moveLinkOut(containerNs, args.IfName); err != nil {
  +		return err
  +	}
  +	if !cfg.InheritHostIP {
  +		return nil
  +	}
  +	hostNs, err := ns.GetCurrentNS()
  ```
  </details>

- **UB 设备选择简化为单设备。** 删除 `getUBDeviceIDs`,不再循环 `deviceIDs`,只对 `cfg.RuntimeConfig.DeviceID` 调一次 `setupUBDevice`;NAD 的 `device` 不再通过 `ubDeviceIDFromNAD` 解析成 UB 地址，而是直接 `LinkByName(cfg.Device)` 作为 host 网卡名，为空时才按 deviceID 查 sysfs。同时删除了 `init()` 里的 `runtime.LockOSThread()`(ns 切换依赖 `ns.Do` 内部锁线程);README 写明 NAD 的 `HWAddr`/`DPDKMode`/`KernelPath`/`PCIAddr` 在 UB 模式下不支持，PCIe 网卡建议改用原生 host-device。
  <details><summary>代码依据 component/ub-host-device-cni/cmd/main.go</summary>

  ```diff
  -	for _, deviceID := range deviceIDs {
  -		if err := setupUBDevice(cfg, args, containerNs, deviceID, result); err != nil {
  +	if err := setupUBDevice(cfg, args, containerNs, cfg.RuntimeConfig.DeviceID, result); err != nil {
  ...
  -	hostDev, err := getHostLink(deviceID)
  +	if cfg.Device != "" {
  +		hostDev, err = netlinksafe.LinkByName(cfg.Device)
  +	} else {
  +		devRef = deviceID
  +		hostDev, err = getHostLink(deviceID)
  +	}
  ...
  -func init() {
  -	runtime.LockOSThread()
  -}
  ```
  </details>

#### 4. 其他小改动
- **k8s-rdma-shared-dev-plugin(!5470)**:`initAndStartDevices` 增加 `error` 返回值;`ValidateConfigs` / `ValidateRdmaSystemMode` 失败时，之前只打一行 "Exiting.." 日志然后**继续运行**,现在返回错误，`main` 中 `os.Exit(1)`。配置非法时插件从"带病启动"变为直接退出。UB `InitServers` / `runPeriodicUpdate` 把 `GetDevices()` 提到循环外，每轮只枚举一次设备;其余是故障检测日志补充。
  <details><summary>代码依据 component/k8s-rdma-shared-dev-plugin/cmd/k8s-rdma-shared-dp/main.go</summary>

  ```diff
   	if err := rm.ValidateConfigs(); err != nil {
   		hwlog.RunLog.Errorf("Exiting.. one or more invalid %s configuration(s) given: %v", deviceType, err)
  +		return nil, nil, err
   	}
  ...
  +		if err != nil {
  +			os.Exit(1)
  +		}
  ```
  </details>
- **taskd(!5545)**:`getCmRetryTims` 读取 `reset.json` 时，从 `LoadFile`(拒绝软链接)改为新增的 `LoadFileWithSymlink`,校验回调恒返回 `true`,也就是**允许任意软链接目标**。`reset.json` 通常由 ConfigMap 挂载(kubelet 挂载用的是 `..data` 软链接),推断这是修复 ConfigMap 挂载下重试次数读不到的问题;代价是放弃了路径校验。
  <details><summary>代码依据 component/taskd/.../pod/pod_rescheduling.go</summary>

  ```diff
  -	configBytes, err := commonutils.LoadFile(constant.ResetConfigPath)
  +	configBytes, err := commonutils.LoadFileWithSymlink(constant.ResetConfigPath, func(realPath string) bool {
  +		return true
  +	})
  ```
  </details>
- **ascend-faultdiag(!5528)**:traceback 类故障实体的 `suggestion_zh` / `suggestion_en` 从换行拼接的字符串改为 2 元素列表，与其他实体的格式统一。下游如果按字符串解析会受影响。
  <details><summary>代码依据 component/ascend-faultdiag/src/ascend_fd/utils/regular_table.py</summary>

  ```diff
  -    "suggestion_zh": f"{zh_lb.traceback_former_suggestion}\n{zh_lb.traceback_latter_suggestion}",
  +    "suggestion_zh": [zh_lb.traceback_former_suggestion, zh_lb.traceback_latter_suggestion],
  ```
  </details>
- **版权头统一(!5547,part1)**:`ascend-common`(faultdetection 83、common-utils 57、devmanager 42 等)和 `ascend-device-plugin`(73)两组目录的文件头从 `Copyright(C) 2024. Huawei Technologies Co.,Ltd. All rights reserved.` 改为标准 Apache 头。新增 `.gitcode/opensource-repo-layout.yaml`,把 `build` / `tests` 目录和 rdma-dp 的 NVIDIA 上游文件(type: upstream)排除在版权扫描外。没有逻辑改动(见上方"读取方式")。

### 后续发展方向 [AI]
- **DRA 健康度在官方口径上还是 POC。** 加上上期只注册了 950 的 generation,可以判断这条线短期内不会作为 910B/A3 上的生产特性交付。改键名这种破坏性调整也说明注解契约还没冻结。下期继续跟踪 `GenerationFor` 的 case 数，以及文档里 POC 标注是否撤掉。证据只覆盖本期 const 和文档 diff;faultdetection 本期只有版权头改动，没有 generation 或 `access/grpc` 实质变化，device-plugin 也没有 import faultdetection。
- **clusterd 的重试故障恢复(UCE/HCCL 快恢)仍在修边界。** 这次修的是"亚健康 + 重试故障"同时出现时状态机的去重漏洞，修法偏保守(只要进入跳过路径就全量清空重试 key)。推断后续可能出现"重试故障重复触发"类的反向 bug。证据只有这一处 hunk,没有展开 `getAdditionFault` 的去重逻辑。
- **UB 网络的容器化交付在补"多网卡/多平面"细节。** ub-host-device-cni 搬策略路由、rdma-dp 配置非法即退出，都是生产化必需的收口，方向是让 UB 网卡以 host-device 方式直通给训练 Pod 时，源路由和回滚都正确。证据只覆盖 cni 的 main.go 和 rdma-dp 的启动路径。
- **对我们产品的启示**:
  - 消费昇腾 DRA 节点注解时，键名按小写 `huawei.com/npu.fault` 处理，并把这套能力视为 POC 接口，暂不做强依赖;
  - 我们的多网卡 CNI 如果支持"继承 host IP",要像这里一样连同源地址 ip rule 和路由表一起搬，并在 DEL 时重放回 host,否则多平面网卡在容器内只能走默认路由;
  - 设备插件"配置非法仍继续运行"是常见坑，可以在我们自家 device-plugin 上做同样的 fail-fast 自查。

## npu-operator: c1713a9d -> 67d74beb
- 比较: https://gitcode.com/openFuyao/npu-operator/compare/c1713a9d7bd3554519384af7b982cd3cdf920e86...67d74bebc19accfa7891f3882491011bab249a1e | tag: v26.9.0(未变)| commits=2(1 实质 + 1 merge)| truncated=false

### AI 总结重点(源码 diff 为据)
- **chart 的 `NodeFeatureRule` 新增 `huawei-Ascend910-d803`**:PCI vendor `19e5` + device `d803` 时打 `feature.node.kubernetes.io/pci-1200_19e5_d803.present=true`,写法与 d801/d802 一致。规则列表现为 `Ascend310 / Ascend310P / Ascend910-d801 / d802 / d803 / AscendA5-d806`。
  - 提交说明称 operator 和 npu-feature-discovery **早就消费这个 label**,只是 chart 一直没有产出，导致上报 d803 的节点"不被识别为 NPU 节点"(Fixes #51)。这是"消费先于产出"的漏配：在此之前，d803 节点上 operator 不会下发驱动和 device plugin。消费侧代码本期未核对，以提交说明为准。
  <details><summary>代码依据 charts/npu-operator/templates/nodefeaturerules.yaml</summary>

  ```diff
  +    - name: "huawei-Ascend910-d803"
  +      labels:
  +        "feature.node.kubernetes.io/pci-1200_19e5_d803.present": "true"
  +      matchFeatures:
  +        - feature: pci.device
  +          matchExpressions:
  +            vendor: {op: In, value: ["19e5"]}
  +            device: {op: In, value: ["d803"]}
  ```
  </details>

### 后续发展方向 [AI]
- 新机型纳管依赖 chart 里写死的 PCI device ID 白名单，漏一个 ID 整类节点就会失管。对我们产品的启示：基于 NFD 的厂商 operator 要把"PCI ID → 标签规则"和"消费方 label 列表"放在同一处做一致性校验。证据只有这一个 chart hunk。

## 盲区核对(每期必做)
- **PATHPREFIX 与 `contents/component` 的差集**:19 个目录与清单完全一致，差集为空。
- **不带 PATHPREFIX 的全量核对**:整区间 compare 在 300 个文件处截断，改用 7 个提交逐个 compare 合计。前缀之外的只有 `.gitcode/opensource-repo-layout.yaml`、`.pre-commit-config.yaml`(版权提交)和 `docs/zh/scheduling` 6 个文件(DRA 文档),都已在上文读过。顶层目录(`.devcontainer .gitcode .gitee build component docker docs helm-deploy-tool pre-commit tests`)与上期一致。版权提交超过 300 个文件的部分未见。
- **POC / feature 分支 HEAD**:`poc_master_superpod-defrag` 仍是 `f393144d`,`poc_master_volcano-refactor` 仍是 `8c044036`;a5_slownode_netfault `2ae7a72a`、slownode `440f7cdc`、fault-diag-online `21ba97d2`、dp-manV2.1 `3dc57d23`、branch_pre `0ad2c6ce`、resource_migration_poc `aa5fa69c` 都没有移动。
- **faultdetection 跟踪项**:`npu/domain/generation*.go` 本期只有版权头改动,`GenerationFor` 仍然只有 `Ascend910A5` 一个 case;`access/grpc` 没有改动;device-plugin 的 73 个改动文件都是版权头，没有新增对 `ascend-common/faultdetection` 的 import。
- **空壳仓实查**:`openFuyao/compute-fusion` 的 `commits?per_page=3` 仍然只有 `f436b509 Initial commit`(2026-10-23)。
- **openFuyao 组织全量仓名核对**:12-05 刚做过，本期跳过。
- **EMPTY 真伪**:10 个 EMPTY 仓都是 base == head(无新提交),不是假 EMPTY。锚点 12 行，等于仓数 12。

## 本期无实质改动(折叠)
<details><summary>10 个 repo EMPTY(无新提交)</summary>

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
<!-- ANCHOR repo=equivalent-compute-unit sha=25666bcf1e221fb9449b031c5956a1976a8214f9 tag=— scanned=2026-12-09 -->
<!-- ANCHOR repo=mind-cluster sha=e57e2e6a28aaf526f8be6f0cf5472f8804cd9195 tag=v26.3.0-beta.2 scanned=2026-12-09 -->
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=npu-operator sha=67d74bebc19accfa7891f3882491011bab249a1e tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-12-09 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=vNPU sha=4bfe84fdd9c30fb82d2ebadc848f7e508ac003d0 tag=v26.9.0 scanned=2026-12-09 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-12-09 -->
