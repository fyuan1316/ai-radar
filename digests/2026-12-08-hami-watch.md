# HAMi diff 雷达 2026-12-08

## 摘要

- **HAMi 新增 Google TPU 设备后端(#3489)**,命中 [新能力]。新包 `pkg/device/googletpu` 只负责"选节点 + 记账":它不自带 device plugin,芯片仍由 GKE 以 `google.com/tpu` 扩展资源挂载;不做任何显存/算力切分;`Fit` 强制一个 Pod 拿满整节点的芯片,只有 TPU7x(Ironwood)允许同一 Pod 内的多个容器分芯片。webhook 对 TPU Pod 放开了 privileged 拒绝,scheduler 新增指标 `hami_node_tpu_chips`。这是 HAMi 第一次接入"整卡、无软隔离"的云厂商加速器,调度器正在从"vGPU 切分器"往"异构加速器统一调度/观测面"扩展。
- **ascend-device-plugin 一次合入 50 个提交,主线是 Ascend 950DT 落地 + 超节点拓扑标签**:节点被打上 `hami.io/superpodid` / `hami.io/rackid` 两个 label(A3/A5 超节点,rack 层只在 A5 1D/2D 组网时才有);device-share 开启失败不再让插件启动失败,改为按芯片重试,`Allocate` 最多等待 40s 并在等待前后校验 node lock;同一物理 NPU 分给多个容器时保留各自的配额;新增 `runtime-950dt` 镜像 target(打包 UMDK)和 chart `daemonSet.ascendVisibleDevices`;`hami-vnpu-core` 改为 amd64/arm64 双架构构建。
- **HAMi-WebUI 两处行为变化**:一是 pending 工作负载识别从"只认 NVIDIA 默认键"改为自动读取 HAMi `device-config.yaml` 中所有厂商的资源键,`scheduling.resourceNames` 从"替换默认键"改为"在默认键上追加"(有升级注意事项);二是 NVIDIA 的温度、功耗、风扇、XID 改由 DCGM telemetry dialect 批量读取,兼容 DCGM 4.9+ 的 `*_BYTES`/`*_CELSIUS`/`*_WATTS` 新指标名。此外,调度诊断新增识别 HAMi 原因码 `GPULinkNotFit` 和约束注解 `amd.com/link-bind`。HAMi-core、volcano-vgpu 无新提交。

## 当日重要改变

- Project-HAMi/HAMi [新能力] 新增独立设备后端包 `pkg/device/googletpu`(`GoogleTPUDevices` 实现 `device.Devices` 接口),`config.Config` 新增 `googletpu` 段,chart 新增 `devices.googletpu.*`(默认 enabled)。证据:`pkg/device/googletpu/device.go`、`pkg/scheduler/config/config.go`、`charts/hami/values.yaml` — https://github.com/Project-HAMi/HAMi/commit/e90d1f7bfb0a9afaed990948a99ccf50885e64ab
- Project-HAMi/HAMi [弃用/移除] 提交标题为 "drop null entries"(#3643):`UnMarshalNodeDevices` 解码时丢掉 JSON null 项;`NvidiaGPUDevices.GetNodeDevices` 删除了"注解为空就返回 `no gpu found on node` 错误"的分支,改为返回零设备。这是行为收敛,没有删除 API 或 flag。证据:`pkg/device/devices.go`、`pkg/device/nvidia/device.go` — https://github.com/Project-HAMi/HAMi/commit/011d8688c7309c0a8cf98b711db5ebf1166c1081
- Project-HAMi/ascend-device-plugin [弃用/移除] `ascend-runtimeclass.yaml` 删除重复的 `handler: ascend` 键(文件末尾还保留一行),语义不变(#154)。证据:`ascend-runtimeclass.yaml` — https://github.com/Project-HAMi/ascend-device-plugin/commit/ee57fe75a96c581d6f6e5f8072884ef72c0b7559

其余信号表未命中:没有 `*_types.go`、CRD、proposal 或 design 改动。Release 与上期相同(HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0),没有跨档。ascend 新增的节点 label `hami.io/superpodid`、`hami.io/rackid` 属于对外契约,但不在 CRD 路径里,所以只放摘要。HAMi `docker/Dockerfile` 本期没有改动(HEAD 上仍只拷 `libvgpu.so`),HAMi-core 无新提交,Vulkan 软切分的状态与上期相同。

## Project-HAMi/HAMi: 55fffea3 -> 011d8688

- 比较: https://github.com/Project-HAMi/HAMi/compare/55fffea30c4df3f40aa03a0a85e2cc5d0a216d68...011d8688c7309c0a8cf98b711db5ebf1166c1081 | ahead=5 | files=32 | Release: v2.11.1(未变)
- 提交:#3644 https://github.com/Project-HAMi/HAMi/commit/452fc1c848a83c872d9bc98e1abbb01608d9975f 、#3645 https://github.com/Project-HAMi/HAMi/commit/72132a57405f8c91c79481e1e79cd203cad9b83c 、#3489 https://github.com/Project-HAMi/HAMi/commit/e90d1f7bfb0a9afaed990948a99ccf50885e64ab 、#3626 https://github.com/Project-HAMi/HAMi/commit/1c48c315e8ecc2cc8c950d78dde405b125fc279f 、#3643 https://github.com/Project-HAMi/HAMi/commit/011d8688c7309c0a8cf98b711db5ebf1166c1081
- 注:helper 节选里的 `googletpu/device.go` 被截断,也没有 `superpod.go`、`devices.go`、`_helpers.tpl`、`values.yaml`、`deployment.yaml` 的 hunk。这些都用 compare API 补拉了全量 patch。用 compare 核对过全量提交标题,5 个提交都已列出,没有被 Bump 过滤掉的。

### AI 总结重点(源码 diff 为据)

- **Google TPU 后端:只做整节点放置和记账,不做切分(#3489)。**
  - `GetNodeDevices` 读节点 `Capacity["google.com/tpu"]`,按芯片数虚构 N 个 `DeviceInfo`。ID 格式为 `<node>-GoogleTPU-<i>`,`Type` 由 `GoogleTPU-` 加 GKE label `cloud.google.com/gke-tpu-accelerator` 拼成。健康判断只有一条整节点规则:`Allocatable >= Capacity`;少一颗芯片,整节点不可用。
  - `LockNode`/`ReleaseNodeLock` 是空实现,因为没有 HAMi device plugin 来释放锁。`ScoreNode` 恒为 0。
  - `Fit` 要求 `wanted == len(devices)`,不等就返回 `NodeRequiresAllDevices`。只有 Type 以 `-tpu7x` 结尾时,`wanted` 才取 `podChips(pod)`,即按 K8s effective request 规则算 Pod 的峰值(sidecar 累加,普通 init 容器取最大值)。这样 Ironwood 上可以由多个容器分摊芯片。
  <details><summary>代码依据 pkg/device/googletpu/device.go</summary>

  ```diff
  +	// ironwood is the AcceleratorLabel value of TPU7x, the one generation where
  +	// GKE lets the containers of a pod divide the chips of a node.
  +	ironwood = "tpu7x"
  ...
  +	allocatable := n.Status.Allocatable[resourceName]
  +	healthy := allocatable.Value() >= chips
  ...
  +func (dev *GoogleTPUDevices) LockNode(n *corev1.Node, p *corev1.Pod) error {
  +	return nil
  +}
  ...
  +	wanted := request.Nums
  +	if len(devices) > 0 && strings.HasSuffix(devices[0].Type, "-"+ironwood) {
  +		wanted = max(wanted, dev.podChips(pod))
  +	}
  +	if int(wanted) != len(devices) {
  +		return false, tmpDevs, common.GenReason(map[string]int{common.NodeRequiresAllDevices: int(wanted)}, len(devices))
  +	}
  ```
  </details>
- **TPU 接入改动了调度主路径的三处。**
  - `Scheduler.Bind`:TPU Pod 不再写 `DeviceBindPhase=allocating`,因为 GKE 分配芯片后没有 HAMi device plugin 回写结果,写了会永远卡在 allocating。
  - webhook:新增 `isolated` 变量,只有申请了"由 HAMi 或厂商在容器内隔离"的设备时才拒绝 privileged 容器,TPU 不在此列(注释:GKE 1.28 之前 TPU Pod 需要 privileged)。
  - chart:`_helpers.tpl` 把 TPU 资源以 `ignoredByScheduler: false` 写进 extender 配置。效果是 kube-scheduler 自己也做容量检查,其他调度器放置的 Pod 也会被计入。
  <details><summary>代码依据 pkg/scheduler/scheduler.go、pkg/scheduler/webhook.go、charts/hami/templates/_helpers.tpl</summary>

  ```diff
  -		util.DeviceBindPhase:     "allocating",
   		util.BindTimeAnnotations: strconv.FormatInt(time.Now().Unix(), 10),
   	}
  +	// GKE allocates TPU chips without reporting a HAMi device-plugin result.
  +	if s.podAllocationType(current) != googletpu.GoogleTPUDevice {
  +		tmppatch[util.DeviceBindPhase] = util.DeviceBindAllocating
  +	}
  ---
  +			isolated = isolated || found && val.CommonWord() != googletpu.GoogleTPUCommonWord
  -	if hasPrivileged && hasResource {
  +	if hasPrivileged && isolated {
  ---
  +{{- if .Values.devices.googletpu.enabled -}}
  +{{- $resources = append $resources (dict "name" . "ignoredByScheduler" false) -}}
  ```
  </details>
- **新增 TPU 库存指标 `hami_node_tpu_chips{node,accelerator,topology,state}`。** `state` 取 `discovered`/`eligible`/`reserved` 三档:eligible 表示健康且未被 cordon,reserved 表示 `Used>0`。由 `collectTPUChipMetrics` 在 `ClusterManagerCollector.Collect` 中输出。
  <details><summary>代码依据 cmd/scheduler/metrics.go</summary>

  ```diff
  +	collectTPUChipMetrics(ch, nu)
  +var tpuChipsDesc = prometheus.NewDesc(
  +	"hami_node_tpu_chips",
  +	[]string{"node", "accelerator", "topology", "state"}, nil,
  +			if _, blocked := cordoned[chip.ID]; chip.Health && !blocked {
  +				eligible++
  ```
  </details>
- **多实例部署时 leader 标签按 release 隔离。** `updateSchedulerLabel` 先 `Get` 自身 Pod,取其 `app.kubernetes.io/instance`,然后只给同 instance 的 scheduler Pod 打 leader/follower 标签。之前同 namespace 下装两套 HAMi 时会互相改写标签。chart 还新增了 `scheduler.priorityClassName`(默认 `system-node-critical`;设为空字符串即不设置),用于限制 system 优先级的集群。
  <details><summary>代码依据 pkg/scheduler/scheduler.go、charts/hami/templates/scheduler/deployment.yaml</summary>

  ```diff
  +	instance := self.Labels[instanceLabel]
  +		if pod.Labels[instanceLabel] != instance {
  +			continue
  +		}
  -		if pod.Name == os.Getenv("POD_NAME") {
  +		if pod.Name == podName {
  ---
  -      priorityClassName: system-node-critical
  +      {{- if hasKey .Values.scheduler "priorityClassName" }}
  +      {{- $priorityClassName = .Values.scheduler.priorityClassName }}
  ```
  </details>
- **超节点主机容量:已绑定但正在终止的 Pod 继续占用资源(#3645)。** `hostResourceFitLimits.addPod` 原来跳过所有 terminating Pod,现在只跳过 `Spec.NodeName == ""` 的 terminating 预约。已上节点的 Pod 在优雅退出期间仍计入主机 CPU/内存,避免超分。
  <details><summary>代码依据 pkg/scheduler/superpod.go</summary>

  ```diff
  -			util.IsPodTerminating(existing) || util.IsPodInTerminatedState(existing) {
  +			(util.IsPodTerminating(existing) && existing.Spec.NodeName == "") || util.IsPodInTerminatedState(existing) {
  ```
  </details>
- **设备注册注解稳定化(#3644/#3643/#3626)。**
  - NVIDIA device plugin 的 `getAPIDevices` 原来遍历 map,顺序随机;现在按 `(Index, ID)` 排序后返回,`RegisterInAnnotation` 与缓存比对时不再因为顺序变化而反复 patch 节点。健康判断也从内层二次遍历简化为直接看 `dev.Health`。
  - `UnMarshalNodeDevices` 用 `slices.DeleteFunc` 去掉 nil 项。`NvidiaGPUDevices.GetNodeDevices` 删除了"空列表就报错"的分支,空注解、全是 null、只有 lupine 远端卡这三种情况都返回 `nil, nil`,`Scheduler.register` 因此能清掉过期缓存。
  - nvidia/hygon/iluvatar 的 `EncodeNodeDevices` 只在 `klog.V(5).Enabled()` 时才执行,省掉热路径上的序列化。
  <details><summary>代码依据 nvinternal/plugin/register.go、pkg/device/devices.go、pkg/device/nvidia/device.go</summary>

  ```diff
  +	slices.SortFunc(res, func(a, b *device.DeviceInfo) int {
  +		return cmp.Or(cmp.Compare(a.Index, b.Index), strings.Compare(a.ID, b.ID))
  +	})
  ---
  -	err := json.Unmarshal([]byte(str), &dlist)
  -	return dlist, err
  +	if err := json.Unmarshal([]byte(str), &dlist); err != nil {
  +		return dlist, err
  +	}
  +	return slices.DeleteFunc(dlist, func(d *DeviceInfo) bool { return d == nil }), nil
  ---
  -	if len(nodedevices) == 0 {
  -		return []*device.DeviceInfo{}, errors.New("no gpu found on node")
  -	}
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi 调度器的定位在扩展,从"软切分 vGPU 的 extender"变成"任意加速器的放置 + 库存层"。** TPU 后端完全不碰隔离:没有 device plugin,没有 hook,`LockNode` 是空实现,只复用 Filter/Bind/记账/指标这条链路。此前已合入的 remotegpu(lupine)也是"非本地切分"的路子。推测接下来会有更多"整卡、厂商自管挂载"的后端(例如其他云 TPU/NPU)以同样方式接入。证据只覆盖 `googletpu` 包和接线代码,没有看到对应的 roadmap/proposal 改动。
- **`isolated` 区分开始成为 webhook 的一等概念**:"是否由 HAMi 或厂商在容器内强制隔离"第一次被单独建模。这为以后按设备类型放宽或收紧安全策略留出了入口。证据只覆盖 webhook 中这一处判断。

## Project-HAMi/ascend-device-plugin: 9325759b -> 11b04448

- 比较: https://github.com/Project-HAMi/ascend-device-plugin/compare/9325759b9d297302908e91e17d81a2676ffd7a6f...11b044485a76fce3fa86f2ed17f5efd7e62c6d09 | ahead=50 | files=31 | Release: ascend-device-plugin-0.2.2(未变)
- 主要 PR:#153 vNPU 双架构 https://github.com/Project-HAMi/ascend-device-plugin/pull/153 、#154 RuntimeClass https://github.com/Project-HAMi/ascend-device-plugin/pull/154 、#155 共享卡分容器配额 https://github.com/Project-HAMi/ascend-device-plugin/pull/155 、#157 超节点 label https://github.com/Project-HAMi/ascend-device-plugin/pull/157 、#162 950DT 可见设备/UMDK 镜像 https://github.com/Project-HAMi/ascend-device-plugin/pull/162 、#163 device-share 重试 https://github.com/Project-HAMi/ascend-device-plugin/pull/163
- 注:helper 节选中的 `manager.go`、`device_share.go`、`register.go`、`server.go` 都被截断,另外缺 Dockerfile、chart、CI 的 hunk。这些都用 compare API 补拉了全量 patch。50 个提交里有 11 个 merge,标题中的 "split the aicore 28 change" 在最终 diff 里没有对应的 aicore 改动。

### AI 总结重点(源码 diff 为据)

- **节点超节点拓扑 label(#157)。**
  - `Manager` 接口新增 `GetSuperPodID()` 和 `GetRackID()`。classic devmanager 路径走 `mgr.GetSuperPodInfo`;950DT 走新的 DCMI v2 调用 `dcmiv2_get_device_info(main=12, sub=1)`,两个符号用 `LOAD_DCMI_V2_OPTIONAL` 加载,旧驱动缺符号时不会让整个 v2 适配器失效。
  - `GetRackID` 只在 `SuperPodType` 为 1(A5 1D)或 2(A5 2D)时返回值,A3 单层超节点没有 rack 层。
  - `supportsTopologyLabels` 只对 Ascend910C、Ascend910A5 和整卡模式开启。`registerHAMi` 原来用 `PatchNodeAnnotations`,现在改为一次 strategic merge patch,同时写 annotations 和 labels。`topologyLabels` 初值为 nil,查询失败时 patch 出去的 null 会删除已有 label。注意:SuperPodId 为 0 是合法值,`0xFFFFFFFF` 才表示未配置。
  <details><summary>代码依据 internal/server/server.go、register.go、internal/manager/manager.go、dcmiv2_linux.go</summary>

  ```diff
  +	SuperPodIDLabel = "hami.io/superpodid"
  +	RackIDLabel = "hami.io/rackid"
  ---
  +		superPodType := int(spInfo.SuperPodType)
  +		if superPodType != ProductType1D && superPodType != ProductType2D {
  +			return 0, fmt.Errorf("superpod type %d has no rack layer, skip rack ID", superPodType)
  +		}
  ---
  -	err = util.PatchNodeAnnotations(node, annos)
  +	metadata := map[string]any{"annotations": annos}
  +	if len(ps.topologyLabels) > 0 {
  +		metadata["labels"] = ps.topologyLabels
  +	}
  +	_, err = client.KubeClient.CoreV1().Nodes().Patch(context.Background(),
  +		node.Name, types.StrategicMergePatchType, patch, metav1.PatchOptions{})
  ---
  +    LOAD_DCMI_V2_OPTIONAL(dcmiv2_get_device_info, dcmiv2_get_device_info_func);
  +    return dcmiv2_get_device_info_func(id, (enum dcmi_main_cmd)12, 1, info, &size);
  ```
  </details>
- **950DT 识别前移到 devmanager 初始化成功后。** `NewAscendManager` 原来只在 `devmanager.AutoInit` 失败时才尝试 DCMI v2。现在 AutoInit 成功、且 devType 是 Ascend910A5 系列时,会再用 `GetValidChipInfo` 判断是不是 950DT:是 950DT 就切到 v2 适配器,不是就保留 classic 路径("keep classic devmanager for non-950dt a5 chips")。
  <details><summary>代码依据 internal/manager/manager.go</summary>

  ```diff
  +	devType := mgr.GetDevType()
  +	if isAscend910A5DevType(devType) {
  +		chipInfo, err := mgr.GetValidChipInfo()
  +		if isAscend950DT(chipInfo) {
  +			klog.Infof("detected Ascend950DT chip (devType %q), using DCMI v2 adapter", devType)
  +			v2Mgr, err := newAscend950DTManager()
  ```
  </details>
- **device-share 失败从"插件起不来"变成"逐卡挂起 + 分配时等待"(#163)。**
  - `Start` 中 `enableNodeDeviceShare` 的错误由 `return err` 改为 Warning。npu-smi 失败的芯片记为 `shareTarget{hardFailure: true}` 放入挂起队列,由 `retryPendingDeviceShare` 每个 tick 按 UUID 重新定位 card/chip/logicID 后重试。设置前后都调用 `shareTargetMatchesInventory`,防止设备映射漂移。
  - `registerHAMi` 在所有设备都 hard-fail 时不再删除注解,而是把原有设备以 `Count=0, Health=false` 发布(`withdrawAll`),调度器能看到"卡在、但不可用"。
  - `Allocate` 遇到挂起中的 UUID 时,先读并校验 node lock(`deviceShareNodeLock`),然后 `waitForDeviceShare` 每 200ms 轮询,最长 `deviceShareAllocateTimeout = 40s`。等待结束后,`checkAllocationBinding` 重新核对 Pod UID、bind-phase 和三个分配注解,以及 node lock 是否没变;不一致就失败,并通过 `preserveBinding` 保证 defer 不误清绑定。
  <details><summary>代码依据 internal/server/device_share.go、server.go、register.go</summary>

  ```diff
  +	ps.loadTopologyLabels()
   	if err := ps.enableNodeDeviceShare(); err != nil {
  -		return err
  +		klog.Warningf("device-share is pending on node %s: %v", ps.nodeName, err)
   	}
  ---
  +		case err != nil:
  +			errs = append(errs, err)
  +			c.hardFailure = true
  +			pending = append(pending, c)
  ---
  +var deviceShareAllocateTimeout = 40 * time.Second
  +		waitErr := ps.waitForDeviceShare(ctx, pendingUUIDs)
  +		if err := ps.checkAllocationBinding(ctx, pod, lock); err != nil {
  ---
  +		if withdrawAll {
  +			device.Count = 0
  +			device.Health = false
  +		}
  ```
  </details>
- **同一物理 NPU 分给多个容器时保留各自的配额(#155)。** `buildRuntimeInfoLookup` 的返回值从 `map[uuid]RuntimeInfo`(后写覆盖前写)改为 `map[uuid][]RuntimeInfo`,保持调度器写入的顺序。`skipAllocatedDevices` 按 pending 注解剩余的容器数裁掉之前 Allocate 调用已用掉的前缀,`forContainer` 逐容器弹出一条。修复前,共享同卡的多个容器都会拿到最后一个容器的显存/算力配额。
  <details><summary>代码依据 internal/server/allocate.go</summary>

  ```diff
  -	lookup := make(map[string]RuntimeInfo, len(rtInfo))
  +	lookup := make(runtimeInfoLookup, len(rtInfo))
  -			lookup[info.UUID] = info
  +			lookup[info.UUID] = append(lookup[info.UUID], info)
  +func (lookup runtimeInfoLookup) forContainer(devices device.ContainerDevices) map[string]RuntimeInfo {
  +		containerLookup[dev.UUID] = entries[0]
  +		if len(entries) > 1 {
  +			lookup[dev.UUID] = entries[1:]
  ```
  </details>
- **950DT 镜像与部署(#162)。**
  - Dockerfile 新增 target `runtime-950dt`:从华为云镜像站下载 `umdk-urma-26.06.0-B016` 并做 sha256 校验,安装 `libummu`/`umdk-urma-lib`(UB 用户态库)。
  - chart 新增 `daemonSet.ascendVisibleDevices`。设为非空且不等于 `void` 时,改用 `runtimeClassName: ascend` 加 `ASCEND_VISIBLE_DEVICES` 由 Ascend Docker Runtime 注入设备,同时去掉 `hiai-driver`、`host-sbin` 两个 hostPath。默认值为空,行为不变。
  - 文档要求 950DT 只用整卡(`hamiVnpuMode: template` + `vDeviceCount: 1`);混合集群需要按 `ascend-model` label 拆成两个 DaemonSet。
  <details><summary>代码依据 Dockerfile、charts/ascend-device-plugin/templates/daemonset.yaml</summary>

  ```diff
  +FROM runtime-release AS runtime-950dt
  +    apt-get install -y --no-install-recommends \
  +        /tmp/umdk-urma/libummu_*.deb /tmp/umdk-urma/umdk-urma-lib_*.deb && \
  ---
  +{{- $runtimeMounts := and $visibleDevices (ne $visibleDevices "void") }}
  +      {{- if $runtimeMounts }}
  +      runtimeClassName: {{ .Values.runtimeClass.name | quote }}
  +            {{- if not $runtimeMounts }}
  +            - name: hiai-driver
  ```
  </details>
- **`hami-vnpu-core`(Ascend 软切分 libvnpu)改为 amd64/arm64 双架构(#153)。** CI 的 `build-vnpu` 从单个 `ubuntu-22.04-arm` 改为 matrix,产物按架构命名为 `vnpu-artifacts-<arch>`。镜像构建时用 `readelf` 校验 ELF Machine,并核对 `build-info.json` 里的 architecture、source_commit、sha256。文档把"软切分仅支持 ARM"改为"CI 分别编译 AMD64 和 ARM64;ENPU 仍仅 ARM64"。
  <details><summary>代码依据 .github/workflows/ci.yml、docs/hami.md</summary>

  ```diff
  -    runs-on: ubuntu-22.04-arm
  +          - arch: amd64
  +            runner: ubuntu-22.04
  +          - arch: arm64
  +            runner: ubuntu-22.04-arm
  -      run: make build-in-docker PLATFORM=linux/arm64 OUT_DIR=../artifacts
  +      run: make build-in-docker PLATFORM=linux/${{ matrix.arch }} OUT_DIR=../artifacts
  ---
  -**Note:** `hami-vnpu-core` soft slicing currently only supports ARM platforms; template-based hard slicing has no such restriction.
  +**Note:** CI builds `hami-vnpu-core` libraries separately for Linux AMD64 and ARM64. Each plugin image packages the matching architecture. ENPU runtime assets remain ARM64-only.
  ```
  </details>

### 后续发展方向 [AI]

- **HAMi 的 Ascend 路径正在接入超节点拓扑感知调度。** 插件已经把 `hami.io/superpodid`/`rackid` 写到节点上(注释写明"used by the HAMi scheduler for topology-aware scheduling"),但本期 HAMi 主仓的 diff 里没有任何读取这两个 label 的调度代码。HAMi 现有的 `superpod.go` 是另一套主机容量逻辑。推测下一步 HAMi 调度器会出 superpod/rack 亲和的 filter/score。证据只覆盖插件侧打标签,没有看到消费侧。
- **软切分的硬件覆盖在扩大,950DT 却先以整卡形态上线。** libvnpu 扩到 x86 意味着 vNPU 软切分开始面向 x86 + Ascend 机型。950DT 被文档限定为 `vDeviceCount: 1`,说明 A5 代际的软切分还没落地。证据只覆盖 CI/文档和部署配置,没有看到 libvnpu 子模块对 950DT 的改动。
- **device-share 的可用性语义从"全有或全无"变成"逐卡降级 + 带锁等待"**,和上期 HAMi 主仓对预约/绑定做的一致性加固方向一致。证据只覆盖插件 `Allocate` 和注册路径。

## Project-HAMi/HAMi-WebUI: 777dc3ef -> 34a46049

- 比较: https://github.com/Project-HAMi/HAMi-WebUI/compare/777dc3efe180e9af8598f0dcb6c3066e9912f4bd...34a460494f6ccc4c5f19dc54595a4cccefcb0f39 | ahead=8 | files=95 | Release: v1.3.0(未变)
- 提交:#411 https://github.com/Project-HAMi/HAMi-WebUI/commit/de8606306cd697a1353b1892599fbcd63410d5db 、#413 https://github.com/Project-HAMi/HAMi-WebUI/commit/34a460494f6ccc4c5f19dc54595a4cccefcb0f39 、donut 统一 https://github.com/Project-HAMi/HAMi-WebUI/commit/af6074d313ee26f38949e5621dccb63753a59291 ;其余为测试拆分和 CI(#408/#409/#410/#412),以及 vue-i18n bump(#401)。
- 注:helper 的 patch 节选几乎被前端 browser test 拆分(−11851 行)占满,没有任何 `server/**` hunk。以下内容全部来自 compare API 补拉的 server 侧 patch。前端 donut 重构只看了标题,不写结论。

### AI 总结重点(源码 diff 为据)

- **pending 工作负载的资源键改为"默认键 + 目录键 + 自定义键"的并集(#413)。**
  - `schedulingResources` 原来的逻辑是:配置非空就替换 4 个 NVIDIA 默认键。现在始终保留默认键,配置项变成追加。
  - 新增 `mergeSchedulingResources`,把 `devicecatalog.Snapshot.AllResourceNames()` 合进来。这是新函数,汇总 device-config 中各厂商的 count/memory/compute/memory-percentage 键;`DeviceResourceNames` 新增 `MemoryPercentage` 字段,`parse.go` 新增 `remotegpu` 段。
  - Pod 索引从固定 key `"gpu"` 改为按每个扩展资源名建 key(`schedulingPodIndexKeys`),查询时用 `Indexer.Index` 传入键的并集,目录变化后不必重建索引。
  - 结果:Ascend、Hygon、MetaX、AMD、RemoteGPU 等厂商的 pending Pod 不用手工配置就能出现在调度诊断里。
  <details><summary>代码依据 server/internal/data/scheduling_pod.go、server/internal/devicecatalog/catalog.go</summary>

  ```diff
  -	names := config.GetResourceNames()
  -	if len(names) == 0 {
  -		names = defaultSchedulingResources
  +	configured := config.GetResourceNames()
  +	for _, name := range defaultSchedulingResources {
  +		result[corev1.ResourceName(name)] = struct{}{}
  +	}
  ---
  +func mergeSchedulingResources(base map[corev1.ResourceName]struct{}, snapshot *devicecatalog.Snapshot) map[corev1.ResourceName]struct{} {
  +	catalogNames := snapshot.AllResourceNames()
  ---
  -	if ok && r.schedulingCandidate(pod) {
  -		return []string{"gpu"}, nil
  +	case *corev1.Pod:
  +		return schedulingPodIndexKeys(v), nil
  ---
  -	objects, err := r.podIndexer.ByIndex(schedulingGPUIndex, "gpu")
  +	objects, err := r.podIndexer.Index(schedulingGPUIndex, indexKeys)
  ```
  </details>
- **调度诊断识别 GPU 互联约束(#413)。** HAMi 原因码白名单新增 `GPULinkNotFit`,调度约束注解列表新增 `amd.com/link-bind`,前端映射为 `gpuLink`/`linkBind` 文案。文档说明这两项对应 HAMi v2.11.0+ 的 HAMi#3191。
  <details><summary>代码依据 server/internal/data/scheduling_pod.go</summary>

  ```diff
  -	"CardNotFoundCustomFilterRule", "ModeNotFit",
  +	"CardNotFoundCustomFilterRule", "ModeNotFit", "GPULinkNotFit",
  ---
  -	... "hami.io/gpu-scheduler-policy", "nvidia.com/numa-bind"} {
  +	... "hami.io/gpu-scheduler-policy", "nvidia.com/numa-bind", "amd.com/link-bind"} {
  ```
  </details>
- **NVIDIA 遥测统一走 DCGM telemetry dialect,兼容 DCGM 4.9+(#411)。**
  - `dcgmPhysicalMetrics` 原有 3 项,本期新增 GPU_TEMP、MEMORY_TEMP、POWER_USAGE、FAN_SPEED、XID_ERRORS 五项,每项同时认旧名和新名(`*_CELSIUS`/`*_BOARD_POWER_WATTS`/`*_RATIO`/`DCGM_FI_DEV_XID_ERROR`)。
  - 新增 `FloorLegacyMiB` 对账规则:旧的 MiB 指标等于新 `*_BYTES` 除以 2^20 后向下取整时,视为同一读数,不再判为 ambiguous。XID 必须是整数。
  - `PhysicalReadings` 新增 Temperature、Power、FanSpeedPercent、LastErrorCode、DriverVersion、DeviceNo,其中 driver/device 标签由 `dcgmVerifiedMetadata` 从同源样本中提取。
  - exporter 删除了 NVIDIA 分支的逐卡 PromQL(`avg(DCGM_FI_DEV_GPU_TEMP{UUID=...})` 等)和整个 `lastXIDErrorCode`,改读批量 observation。其他厂商仍走逐卡查询。
  <details><summary>代码依据 server/internal/provider/nvidia/telemetry_dialect.go、server/internal/exporter/exporter.go</summary>

  ```diff
  +	"DCGM_FI_DEV_GPU_TEMP":    {"DCGM_FI_DEV_GPU_TEMP", "DCGM_FI_DEV_GPU_TEMP_CELSIUS", 1, 1, false, false, false},
  +	"DCGM_FI_DEV_POWER_USAGE": {"DCGM_FI_DEV_POWER_USAGE", "DCGM_FI_DEV_BOARD_POWER_WATTS", 1, 1, false, false, false},
  +	"DCGM_FI_DEV_XID_ERRORS":  {"DCGM_FI_DEV_XID_ERRORS", "DCGM_FI_DEV_XID_ERROR", 1, 1, false, false, true},
  ---
  +	if spec.FloorLegacyMiB {
  +		return legacy.RawName == spec.LegacyName && current.RawName == spec.CurrentName && legacy.Value == math.Floor(current.Value)
  +	}
  ---
  -	case biz.NvidiaGPUDevice:
  -		query = fmt.Sprintf("avg(DCGM_FI_DEV_GPU_TEMP{UUID=\"%s\"})", deviceUUID)
  -func (s *MetricsGenerator) lastXIDErrorCode(ctx context.Context, provider, deviceUUID string) (float32, error) {
  +		if provider == biz.NvidiaGPUDevice {
  +			if rawObs, ok := lookupRawDeviceObservation(observations, provider, device.NodeName, device.NodeUid, device.Id, device.AliasId); ok {
  ```
  </details>

### 后续发展方向 [AI]

- **WebUI 在把"厂商差异"收进 HAMi 的 device-config 目录和 per-vendor dialect 里。** 资源键不再靠人工配置,而是从目录推导;NVIDIA 遥测从散落的 PromQL 迁到 dialect。这延续了 11-27 起的 Inventory/Allocation/Telemetry 三类 Dialect 架构,下一步大概率把 Ascend/Cambricon 的逐卡查询也迁进 dialect(目前 exporter 的 else 分支仍是旧逻辑)。证据只覆盖 NVIDIA dialect 和 scheduling 资源键,没有看到其他厂商 dialect 的改动。

## 本期无实质改动

- Project-HAMi/HAMi-core:f0288c05,无新提交
- Project-HAMi/volcano-vgpu-device-plugin:c0032095,无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=011d8688c7309c0a8cf98b711db5ebf1166c1081 branch=master release=v2.11.1 scanned=2026-12-08 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f0288c05339a5bbd568e534141688978a2b45c4f branch=main release=— scanned=2026-12-08 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-08 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-08 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=34a460494f6ccc4c5f19dc54595a4cccefcb0f39 branch=main release=v1.3.0 scanned=2026-12-08 -->
