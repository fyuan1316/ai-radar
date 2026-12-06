# HAMi diff 雷达 2026-12-07

## 摘要

- **HAMi chart 新增 `scheduler.preemption.enabled`(#3639,默认关)**。开启后,chart 生成的 KubeSchedulerConfiguration 会给 HAMi extender 加上 `preemptVerb: preempt`,把 extender 早已有的 `/preempt` 路由真正接进 kube-scheduler 的抢占流程;chart 要求 kube-scheduler ≥ 1.38,版本不够会直接让 render 失败。这是 HAMi 软切分设备第一次能通过 chart 一键开启"按优先级抢占 vGPU"。
- **HAMi device-plugin 删除一批未使用的导出 helper 和 MPS 空壳(#3631)**,命中 [弃用/移除]:`GetNextDeviceRequest`、`GetMigGpuInstanceIdFromIndex`、`GetDeviceNums`、`GetDeviceNames`、`NewMigInstanceManager`,以及 CDI 生成/校验函数和整个 `mps.go`。另外两个调度记账修复:一是 init 容器在同一张卡上有多条分配时峰值改为先求和(#3642),二是释放预约的 JSON Patch 不再丢掉空 allocation ID(#3637)。
- **HAMi-WebUI 新增"控制器级工作负载分组"(#399/#400)**,命中 [新能力] 和 [API变更]。新包 `server/internal/workloadowner` 用 metadata-only GET 沿 ownerReferences 一路上溯到 Deployment/StatefulSet/Job,可选再上溯到 RayCluster/JobSet;同时新增 `GET /api/v1/workloads` 和 `/api/v1/workloads/{uid}`,ClusterRole 按需追加对应资源的 get 权限。informer 启动加 30s 同步超时,超时后进程报错退出,不再一直卡住(#402)。HAMi-core、volcano-vgpu、ascend-device-plugin 无新提交。

## 当日重要改变

- Project-HAMi/HAMi [弃用/移除] `nvinternal/plugin` 删除导出函数 `GetNextDeviceRequest`、`GetMigGpuInstanceIdFromIndex`、`GetDeviceNums`、`GetDeviceNames`、`NewMigInstanceManager`,删除 CDI 相关的 `checkCDISpecFile`/`checkCDISpec`/`createSpecFile`,并删除整个 `mps.go`(MPS 选项本来就是空实现)。证据:`pkg/device-plugin/nvidiadevice/nvinternal/plugin/util.go`、`mps.go`、`migmgr.go` — https://github.com/Project-HAMi/HAMi/pull/3631
- Project-HAMi/HAMi-WebUI [新能力] 新增顶层包 `server/internal/workloadowner`(owner resolver),以及 `service/workload_group*.go` 分组账本。证据:`server/internal/workloadowner/owner_resolver.go` — https://github.com/Project-HAMi/HAMi-WebUI/pull/399
- Project-HAMi/HAMi-WebUI [API变更] `resources.proto` 新增两个 RPC:`ListWorkloadGroups`(GET /api/v1/workloads)和 `GetWorkloadGroup`(GET /api/v1/workloads/{uid});`ContainerReply` 新增字段 `owner = 34`(WorkloadOwner);`conf.Bootstrap` 新增 `workloads = 8`。证据:`server/api/v1/resources.proto`、`container.proto`、`workload.proto`、`server/internal/conf/conf.proto` — https://github.com/Project-HAMi/HAMi-WebUI/pull/399

其余信号表未命中:没有 CRD、proposal 或 design 改动;Release 与上期相同(HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0),没有跨档。#3639 的 preemption 开关只是 chart values 新增项,没有新 package,所以不列入信号表,只放摘要。HAMi `docker/Dockerfile` 本期没有改动,仍未打包 `libvgpu_vk.so`,Vulkan 软切分的状态与上期相同。

## Project-HAMi/HAMi: d54c2e3c -> 55fffea3

- 比较: https://github.com/Project-HAMi/HAMi/compare/d54c2e3c7789c3c087303488067676639b23e569...55fffea30c4df3f40aa03a0a85e2cc5d0a216d68 | ahead=6 | files=20 | Release: v2.11.1(未变)
- 提交:#3637 https://github.com/Project-HAMi/HAMi/commit/bc8e5ab91fe4006b2b34d2a510c38fa9654388c0 、#3638 https://github.com/Project-HAMi/HAMi/commit/63ec0e4a572b7bfff0197bbdd80613e9242bbd35 、#3639 https://github.com/Project-HAMi/HAMi/commit/63f891bbdd4dafbc20fe9cd2559b605b2d79730c 、#3631 https://github.com/Project-HAMi/HAMi/commit/88a1c3b349d8b6ee969f2eba6de350673bc8efc7 、#3640 https://github.com/Project-HAMi/HAMi/commit/060f0d58f2de1102bfe17b6afc7e02fcff237e04 、#3642 https://github.com/Project-HAMi/HAMi/commit/55fffea30c4df3f40aa03a0a85e2cc5d0a216d68
- 注:helper 的节选里没有 `configmap.yaml`、`reservation_release.go`、`migmgr.go` 这三个文件的 hunk,`util.go` 的节选也被截断。这几处都是用 compare API 补拉的全量 patch。用 compare 核对过全量提交标题,本期没有被 Bump 过滤掉的提交。

### AI 总结重点(源码 diff 为据)

- **chart 打通 extender 抢占(#3639)**。`values.yaml` 新增 `scheduler.preemption.enabled: false`。设为 true 时,`scheduler/configmap.yaml` 会在 `filterVerb` 和 `bindVerb` 之间插入 `preemptVerb: preempt`。`_helpers.tpl` 新增模板 `hami-vgpu.kubeSchedulerVersion`:先从 kube-scheduler 镜像 tag 里取 major.minor(兼容 `v1.38.0-rc.0`、`1.38.0`、`@sha256` 等写法);tag 不以版本号开头(比如 `latest`)时退回用集群版本。拿到的版本 < 1.38 就 `fail`。注释里给的原因是:1.38 之前,kube-scheduler 对 extender 管理的资源会在调用 extender 之前就结束抢占,所以 preempt verb 不起作用。extender 端的 `router.POST("/preempt", routes.PreemptRoute(s))`(`cmd/scheduler/main.go`)和 `pkg/scheduler/preempt.go` 在本区间之前就已存在(在 HEAD 上核实过),本期只改了 chart 的接线。只在 `scheduler.kubeScheduler.enabled` 为 true 时生效;自带 kube-scheduler 的用户要自己在 extender 配置里加这个 verb。
  <details><summary>代码依据 charts/hami/templates/scheduler/configmap.yaml、_helpers.tpl</summary>

  ```diff
         filterVerb: filter
  +      {{- if .Values.scheduler.preemption.enabled }}
  +      preemptVerb: preempt
  +      {{- end }}
         bindVerb: bind
  ...
  +{{/* Before 1.38, kube-scheduler ends a preemption for extender-managed resources
  +     before it calls the extender, so the preempt verb has no effect. */}}
  +{{- if and .Values.scheduler.kubeScheduler.enabled .Values.scheduler.preemption.enabled -}}
  +  {{- $version := include "hami-vgpu.kubeSchedulerVersion" . -}}
  ...
  +  {{- if or (lt $major 1) (and (eq $major 1) (lt $minor 38)) -}}
  +    {{- fail (printf "scheduler.preemption.enabled requires kube-scheduler 1.38 or later, got %s" $version) -}}
  ```
  </details>

- **init 容器同卡多分配的峰值改为先求和(#3642)**。`CollapseInitContainerUsage` 在处理 init 容器(`cidx < numInit`)时,原来对每条分配分别算 `max(peak, sc+dev.Usedmem)`。同一个 init 容器在同一张卡(同一 UUID)上有多条分配时,例如多个 MIG 或多个 vGPU 切片,峰值只取到其中最大的一条。现在先按 UUID 把 mem/cores/slots 累加进 `perDevice`,再和 sidecar 基线相加后取 max。测试 `MultipleAllocationsOnSameGPU` 里,gpu0 的两条分配 100+200 合计为 300,不再只算 250。修复前的效果是 init 阶段的峰值预留偏低,同卡可能被超卖。
  <details><summary>代码依据 pkg/device/initContainer.go</summary>

  ```diff
   			case cidx < numInit:
  +				perDevice := make(map[string]usage)
   				for _, dev := range ctrDevs {
  -					s := get(dev.UUID)
  -					s.peak.mem = max(s.peak.mem, s.sc.mem+dev.Usedmem)
  +					u := perDevice[dev.UUID]
  +					u.mem += dev.Usedmem
  +					u.cores += dev.Usedcores
  +					u.slots += slotsOf(dev)
  +					perDevice[dev.UUID] = u
  +				}
  +				for uuid, u := range perDevice {
  +					s := get(uuid)
  +					s.peak.mem = max(s.peak.mem, s.sc.mem+u.mem)
  ```
  </details>

- **释放预约的 Patch 保留空 allocation ID(#3637)**。`releasedAllocationPatch` 内部 `operation` 结构的 `Value` 从 `string` 改成 `any`。原来用 `string` 加 `omitempty` 时,值为 `""` 的操作会把 `value` 字段整个丢掉。注解 `hami.io/vgpu-allocation-id` 合法地为空串时,生成的 JSON Patch 不合法,预约注解就清不掉,残留在 Pod 上。改成 `any` 后,`""` 是非 nil 接口,不会被 omit。这个函数是 12-05 #3523(Filter 预占释放)那条链路的一部分。新增测试 `TestReleasedAllocationPatchEmptyID` 验证了三个注解都能被清除。
  <details><summary>代码依据 pkg/scheduler/reservation_release.go</summary>

  ```diff
   	type operation struct {
   		Op    string `json:"op"`
   		Path  string `json:"path"`
  -		Value string `json:"value,omitempty"`
  +		Value any    `json:"value,omitempty"`
   	}
  ```
  </details>

- **device-plugin 死代码清理(#3631)**。`util.go` 删除了 `GetNextDeviceRequest`(按注解找下一个待分配容器的旧路径)、`GetMigGpuInstanceIdFromIndex`、`GetDeviceNums`、`GetDeviceNames`,以及调用 `/usrbin/nvidia-ctk cdi generate` 的 `createSpecFile` 和 `checkCDISpec*`。`migmgr.go` 删除 `NewMigInstanceManager()`,只保留可注入 nvml 的 `newMigInstanceManager(lib)`。`mps.go` 整个删除,其中 `getMPSOptions`/`waitForDaemon`/`updateResponse` 原本都是空实现。在 Project-HAMi org 内搜索调用方:volcano-vgpu、amd、biren 三个 plugin 各自在自己的 `pkg/util` 里实现了同名的 `GetNextDeviceRequest`,没有 import HAMi 的版本(只看了搜索命中的路径,没有逐个读 import);`NewMigInstanceManager` 只有 HAMi 自己的测试在引用。`cmd/vGPUmonitor` 同步删除了薄包装 `runWholeGPUDryRun`。
  <details><summary>代码依据 pkg/device-plugin/nvidiadevice/nvinternal/plugin/util.go、mps.go(hunk 截断,未覆盖全部)</summary>

  ```diff
  -func GetNextDeviceRequest(dtype string, p corev1.Pod) (corev1.Container, device.ContainerDevices, error) {
  -func GetMigGpuInstanceIdFromIndex(uuid string, idx int) (int, error) {
  -func GetDeviceNums() (int, error) {
  -func GetDeviceNames() ([]string, error) {
  -func checkCDISpecFile(filePath, kind string) error {
  -func checkCDISpec(spec specs.Spec, kind string) error {
  -func createSpecFile(outputPath string) error {
  -	nvidiaCtkPath := "/usrbin/nvidia-ctk"
  ...
  -func (o *options) getMPSOptions(resourceManager rm.ResourceManager) (mpsOptions, error) {
  -	return mpsOptions{}, nil
  -}
  ```
  </details>

- 工程脚本(#3638/#3640):`verify-license.sh` 改用 `command -v` 解析 `addlicense` 的路径,`go install` 之后从 GOBIN/GOPATH 推出二进制路径;原来的 `|| true` 改成记录 `check_status`,检查器以非零状态退出时脚本也以非零退出,不再误报"全部通过"。`verify-staticcheck.sh` 同样改为使用解析出来的 `lint_bin` 路径。这些只影响 CI,与运行时无关。

### 后续发展方向 [AI]

- **抢占从"extender 有路由"推进到"chart 可开启"**。HAMi 的 vGPU 抢占依赖 kube-scheduler 1.38 对 extender 管理资源的抢占修正,这意味着软切分路径的高级调度语义受上游 kube-scheduler 版本节奏约束。本期证据只覆盖 chart 接线,没有展开 #1878 和 `preempt.go` 本身的受害者选择逻辑;预计后续会补 Volcano/自带 scheduler 路径的文档,以及 1.38 GA 之后把默认值翻成 true。
- **记账正确性仍是主线**:继 12-05 #3523(预占释放)之后,本期又修了 init 峰值和空 ID patch 两处边界,修的都是预约与注解的一致性问题,没有新能力。
- **device-plugin 继续向"只保留实际在用的 NVIDIA 路径"收缩**:MPS 空壳和直接调 nvidia-ctk 生成 CDI 的代码被删,说明 HAMi 的 NVIDIA plugin 不打算自行管理 MPS daemon,也不打算自己生成 CDI spec。证据只覆盖删除 hunk,不能据此推断 MPS 共享会以别的形式回归。

## Project-HAMi/HAMi-WebUI: 0ea6ed59 -> 777dc3ef

- 比较: https://github.com/Project-HAMi/HAMi-WebUI/compare/0ea6ed599d6f3713e97ad01bad917f46799597df...777dc3efe180e9af8598f0dcb6c3066e9912f4bd | ahead=6 | files=130 | Release: v1.3.0(未变)
- 提交:#399 https://github.com/Project-HAMi/HAMi-WebUI/commit/49167b71e011cc8f19cffc0a7d3707b230aae402 、#400 https://github.com/Project-HAMi/HAMi-WebUI/commit/1b0384d0ed8774167819095076dc9960a5657929 、#402 https://github.com/Project-HAMi/HAMi-WebUI/commit/7bba5df44443c8a23a3eb1fa03fbb6d2dc0e2f51 、#403 https://github.com/Project-HAMi/HAMi-WebUI/commit/41bcf86e4d917a0a5d1ee428235a3a51308981c6 、https://github.com/Project-HAMi/HAMi-WebUI/commit/d764cee8571a38e4243d1d066251042169861351 、https://github.com/Project-HAMi/HAMi-WebUI/commit/777dc3efe180e9af8598f0dcb6c3066e9912f4bd
- 注:helper 的节选全部被 proto 和前端 client 文件占满。这个区间的 compare 响应里有 24 个文件(多数是 server 文件)不带 patch,所以 `server/**` 和 `charts/**` 的 patch 是按 commit 逐个补拉的。`packages/web` 下 71 个前端文件(#400 拓扑画布、筛选器等)没有逐文件读。

### AI 总结重点(源码 diff 为据)

- **新增 owner 上溯解析器 `workloadowner.Resolver`(#399)**。它用 `metadata.Interface`(只取元数据的 client,`data.go` 里新建的 `metadataCl`)沿着 Pod 的 ownerReferences 往上逐级 GET。内置支持的种类是 `apps/ReplicaSet|Deployment|StatefulSet` 和 `batch/Job`;通过 `frameworks` 可以选择性追加 `ray.io/v1 RayCluster` 和 `jobset.x-k8s.io/v1alpha2 JobSet`。每次 GET 有 `defaultGetTimeout = 1500ms` 的超时,同一个 key 的并发请求用 singleflight 合并;结果带 TTL 缓存,失败原因分为 forbidden/timeout/not_found/uid_mismatch。刷新超时时,会继续沿用上一次已验证的父对象(`handleTimeout`)。`main.go` 的 `provideOwnerResolver` 在 `owner_lookup=false` 时返回 nil,此时退化为"Pod 的直接 controller 就是 workload"。
  <details><summary>代码依据 server/internal/workloadowner/owner_resolver.go、server/cmd/hami-webui/main.go</summary>

  ```diff
  +	defaultGetTimeout       = 1500 * time.Millisecond
  +var lookupResources = map[schema.GroupKind]schema.GroupVersionResource{
  +	{Group: "apps", Kind: "ReplicaSet"}:  {Group: "apps", Version: "v1", Resource: "replicasets"},
  +	{Group: "apps", Kind: "Deployment"}:  {Group: "apps", Version: "v1", Resource: "deployments"},
  +	{Group: "apps", Kind: "StatefulSet"}: {Group: "apps", Version: "v1", Resource: "statefulsets"},
  +	{Group: "batch", Kind: "Job"}:        {Group: "batch", Version: "v1", Resource: "jobs"},
  +var frameworkResources = map[string]map[schema.GroupKind]schema.GroupVersionResource{
  +	"ray":    {{Group: "ray.io", Kind: "RayCluster"}: {Group: "ray.io", Version: "v1", Resource: "rayclusters"}},
  +	"jobset": {{Group: "jobset.x-k8s.io", Kind: "JobSet"}: {Group: "jobset.x-k8s.io", Version: "v1alpha2", Resource: "jobsets"}},
  ...
  +func provideOwnerResolver(d *data.Data, cfg *conf.Bootstrap) service.OwnerResolver {
  +	if d == nil || !cfg.GetWorkloads().GetOwnerLookup() {
  +		return nil
  +	}
  ```
  </details>

- **新增 API 和配置(#399)**。`Resources` 服务新增两个 RPC,`ListWorkloadGroups` 对应 `GET /api/v1/workloads`,`GetWorkloadGroup` 对应 `GET /api/v1/workloads/{uid}`。`workload.proto` 新增 `WorkloadCardSummary`(含 `other_workload_count` 和 `card_memory_complete` 这两个"同卡有几个外部 workload、数据是否完整"的字段)、`WorkloadMemberGroup`(按 revision、role 或 LWS replica group 分组)、`WorkloadClusterCapacity` 等消息。`ContainerReply` 新增 `owner = 34`。原来的 `ListWorkloads` 也会通过 `AttachContainerOwners` 给每一行带上 owner。
  <details><summary>代码依据 server/api/v1/resources.proto、container.proto、server/internal/service/workload.go</summary>

  ```diff
  +  rpc ListWorkloadGroups (ListWorkloadGroupsRequest) returns (WorkloadGroupsReply) {
  +    option (google.api.http) = { get: "/api/v1/workloads" };
  +  rpc GetWorkloadGroup (GetWorkloadGroupRequest) returns (WorkloadGroupDetailReply) {
  +    option (google.api.http) = { get: "/api/v1/workloads/{uid}" };
  ...
  +  // Resolved controlling workload owner (e.g. Deployment, Job, PyTorchJob, or standalone Pod).
  +  WorkloadOwner owner = 34;
  ...
   	result.Items = filtered[start:end]
  +	s.AttachContainerOwners(ctx, result.Items)
  ```
  </details>

- **Helm 端的 RBAC 随开关扩展(#399)**。`values.yaml` 新增 `workloads.ownerLookup: true`,`frameworks.ray/jobset` 默认为 false。只要 `ownerLookup` 为 true,`role.yaml` 的 ClusterRole `hami-webui-reader` 就会追加 `apps` 下 replicasets/deployments/statefulsets 和 `batch` 下 jobs 的 **get** 权限;打开对应 framework 开关后,再追加 rayclusters 或 jobsets 的 get 权限。同时删除了 ClusterRole 上本来就无意义的 `namespace` 字段。**升级后默认就会多出这几项集群级读权限**。
  <details><summary>代码依据 charts/hami-webui/templates/role.yaml、values.yaml</summary>

  ```diff
  -  namespace: {{ include "hami-webui.namespace" . }}
  ...
  +  {{- if $ownerLookup }}
  +  - apiGroups: [ "apps" ]
  +    resources: [ "replicasets", "deployments", "statefulsets" ]
  +    verbs: [ "get" ]
  +  - apiGroups: [ "batch" ]
  +    resources: [ "jobs" ]
  +    verbs: [ "get" ]
  ...
  +workloads:
  +  ownerLookup: true
  +  frameworks:
  +    ray: false
  +    jobset: false
  ```
  </details>

- **informer 启动设上限(#402)**。`startInformers()` 的返回值从无改为 `error`,用 `informerCacheSyncTimeout = 30 * time.Second` 包住 `WaitForCacheSync`。超时后会列出没同步完成的资源类型,先 `d.close()`(cancel 加 `informers.Shutdown()`),再返回包装了 `context.DeadlineExceeded` 的错误。原来的 `stopCh` 换成从 `NewData(ctx, ...)` 派生的可取消 context。修复前的问题是:RBAC 不足或 APIServer 不可达时,进程会无限期卡在启动阶段。
  <details><summary>代码依据 server/internal/data/data.go</summary>

  ```diff
  -const informerResyncPeriod = time.Hour
  +	informerCacheSyncTimeout = 30 * time.Second
  ...
  -func (d *Data) startInformers() {
  -	d.informers.Start(d.stopCh)
  -	d.informers.WaitForCacheSync(d.stopCh)
  +func (d *Data) startInformers() error {
  +	syncCtx, cancelSync := context.WithTimeout(runCtx, timeout)
  +	synced := d.informers.WaitForCacheSync(syncCtx.Done())
  ...
  +		return fmt.Errorf("sync kubernetes informer caches (%s) timed out after %s: %w", strings.Join(unsynced, ", "), timeout, context.DeadlineExceeded)
  ```
  </details>

- **Pod 分配账本加 CAS(d764cee8)**。`podfacts.Ledger` 新增 `PutIfAssignmentUnchanged(f, current, revision, expected, assignment)`:只有存储中的 `NodeAssignment` 仍等于 `expected` 时才提交;如果期间被并发改动,返回 `assignmentChanged=true`,由调用方重新观察。`PutWithRevision` 去掉了变参 `assignment ...NodeAssignment`,改为不覆盖已有的 assignment。`biz.PodOwnerReader` 新增按 UID 单查的 `GetPodOwnerMeta`,用来把 owner 查找限定在单个 Pod 范围内。
  <details><summary>代码依据 server/internal/podfacts/ledger.go、server/internal/biz/pod.go</summary>

  ```diff
  -func (l *Ledger) PutWithRevision(f *Facts, current func() bool, revision string, assignment ...NodeAssignment) bool {
  +func (l *Ledger) PutWithRevision(f *Facts, current func() bool, revision string) bool {
  +	committed, _ := l.put(f, current, revision, nil, nil)
  +func (l *Ledger) PutIfAssignmentUnchanged(f *Facts, current func() bool, revision string, expected, assignment NodeAssignment) (committed, assignmentChanged bool) {
  ...
  +	if expected != nil && !l.assignments[f.Metadata.UID].equal(*expected) {
  +		return false, true
  +	}
  ...
  +	GetPodOwnerMeta(ctx context.Context, podUID string) (PodOwnerMeta, bool, error)
  ```
  </details>

- 前端(#400/#403/777dc3ef,没有逐文件读):`physical-inventory.mjs` 新增 `resolveNodeDeviceHealth`,用物理 inventory 来确认设备健康状态,因为注册 payload 里省略的 proto3 bool 会被序列化成 false,导致误判为不健康;Ascend910C 按模块注册,所以单独回退到注册时上报的 health。

### 后续发展方向 [AI]

- **WebUI 的观察单位从"容器/卡"升到"工作负载"**。owner 上溯加上按 revision/role/LWS 分组,目标是回答"一个 Deployment、RayCluster 或 JobSet 整体占了多少 vGPU、和谁共卡"(见 `other_workload_count`)。这是从运维视角向租户/应用视角的转变。证据只覆盖 proto 和 resolver,没有读 `workload_group_ledger.go` 的聚合逻辑(969 行),也没看到配额或成本相关字段。
- **框架接入采用"opt-in 白名单 + RBAC 联动"**。目前只有 ray 和 jobset 两项;proto 注释里提到 PyTorchJob,但 resolver 的映射里没有 kubeflow 的种类。后续大概率会扩展 frameworks 列表(Kubeflow Trainer、LWS 等),每加一种都需要同步改 role 模板。

## 本期无实质改动

- Project-HAMi/HAMi-core:f0288c05,无新提交
- Project-HAMi/volcano-vgpu-device-plugin:c0032095,无新提交
- Project-HAMi/ascend-device-plugin:9325759b,无新提交

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=55fffea30c4df3f40aa03a0a85e2cc5d0a216d68 branch=master release=v2.11.1 scanned=2026-12-07 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=f0288c05339a5bbd568e534141688978a2b45c4f branch=main release=— scanned=2026-12-07 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=c00320958a805fb7eb19d0778645834bde31de40 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-07 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-07 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=777dc3efe180e9af8598f0dcb6c3066e9912f4bd branch=main release=v1.3.0 scanned=2026-12-07 -->
