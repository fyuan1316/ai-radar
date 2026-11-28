# HAMi diff 雷达 2026-11-29

## 摘要

- **HAMi-WebUI 完成"2.0 API 收口"的最后一刀:旧 `/api/vgpu` 前缀、gRPC server、swagger `/q/` 入口、独立 `cmd/server` 二进制全部删除**,后端对外只保留两个面——`:3000` 的 Web entry 下挂 in-process `APIHandler`(服务 `/api/v1/*`),`:8000` 收窄成只有 `/metrics` + `/readyz`。这是**破坏性变更**:任何直接打 `:8000/api/v1/...`、`/v1/...` 或 `/api/vgpu/v1/...` 的集成会直接拿 404(#387)。
- **多租户配额侧继续逐厂商补洞**:HAMi 主仓把昨天那套 `FitPodQuota` 接进 Enflame vGCU 的 `Fit()`——此前 Enflame 整条路径**完全没有 ResourceQuota 检查**,显存/算力够就放过(#3565)。证据只覆盖 Enflame;amd/cambricon/nvidia 仍走各自的 `fitQuota` 私有 helper,biren/tecorigin/vastai/awsneuron/remotegpu 的 `device.go` 里**一个 Quota 字样都没有**,盲区仍在。
- **WebUI 的"真话"工程推进到多节点规模**:设备预留聚合键从 `AliasId` 单键改成 `{NodeUID, DeviceID}` 复合键(**跨节点同名 alias 此前会互相串账**)、`/api/v1/monitor/range` 新增每序列 11000 点 / 总 200000 点硬上限、exporter 在连续硬失败超过采样寿命后主动 `DeleteLabelValues` 过期 cell(此前会让 Prometheus 用新时间戳反复抓到旧值)(#385)。

## 当日重要改变

- **Project-HAMi/HAMi-WebUI [弃用/移除]** 删除 `server/internal/server/grpc.go`(整文件 46 行),`ProviderSet` 从 `wire.NewSet(NewGRPCServer, NewHTTPServer)` 改成 `wire.NewSet(NewHTTPServer, NewAPIHandler)`;`server/cmd/server/{main.go,wire.go}` 与 `server/Dockerfile` 一并删除,`go.mod` 去掉 `go-kratos/swagger-api`、`go-kratos/grpc-gateway/v2`、`rakyll/statik`、`golang/glog`、`ghodss/yaml`、`genproto` 六个依赖。**gRPC 对外服务能力就此消失**。证据:`server/internal/server/grpc.go`、`server/internal/server/server.go`、`server/go.mod` — https://github.com/Project-HAMi/HAMi-WebUI/pull/387
- **Project-HAMi/HAMi-WebUI [弃用/移除]** Web entry 删除 `apiPrefix = "/api/vgpu"` 常量、`entryHandler.api` 字段与 `http.StripPrefix(apiPrefix, ...)` 分支,`serveApplication` 里整个 `hasPathPrefix(r.URL.Path, apiPrefix)` case 被摘掉;冒烟脚本把 `/gpu-ui/api/vgpu/v1/nodes` 从"200 期望"挪进"404 期望"列表。证据:`server/internal/webentry/handler.go`、`test/unified-image/runtime-smoke.sh` — https://github.com/Project-HAMi/HAMi-WebUI/pull/387
- **Project-HAMi/HAMi-WebUI [架构方向]** 新增 `server/internal/server/APIHandler` 类型与 `NewAPIHandler()`:公开 API 不再绑监听端口,只注册 `RegisterResourcesHTTPServer` / `RegisterOverviewHTTPServer` / `RegisterTelemetryHTTPServer` 三个,由 Web entry 进程内转发;`NewHTTPServer` 的入参从 10 个 service 砍到只剩 `gatherer`+`logger`,注释改为 "builds the internal :8000 HTTP server exposing /metrics and /readyz only"。证据:`server/internal/server/http.go`、`server/cmd/hami-webui/main.go` — https://github.com/Project-HAMi/HAMi-WebUI/pull/387
- **Project-HAMi/HAMi-WebUI [API/CRD变更]** `server/api/v1/card.proto` 的 `GPUReply` 在一天内扩了 7 个字段:`core_unknown_count`(20)、`utilization_ratio`(21)、`memory_used_bytes`(22)、`memory_physical_bytes`(23)、`temperature_celsius`(24)、`power_watts`(25)、`mig_instance_memory`(26,新 message `MigInstanceMemory`),次日再加 `registration_id`(27);`container.proto` 的 `ContainerReply` 加 `cpu_limit_cores`(32)/`memory_limit_bytes`(33)。证据:`server/api/v1/card.proto`、`server/api/v1/container.proto` — https://github.com/Project-HAMi/HAMi-WebUI/pull/383 和 https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **Project-HAMi/HAMi-WebUI [API/CRD变更][新能力]** `resources.proto` 新增 RPC `GetContainerRankings` → `GET /api/v1/containers/rankings`,回包新 message `WorkloadRankingsReply`(`by_node`/`by_device`/`by_compute`/`by_memory`/`by_vgpu` 五路 Top5),后端 `WorkloadService.GetWorkloadRankings` 直接全量算、不吃表格过滤与分页。证据:`server/api/v1/resources.proto`、`server/api/v1/workload.proto`、`server/internal/service/workload.go` — https://github.com/Project-HAMi/HAMi-WebUI/pull/382
- **Project-HAMi/HAMi-WebUI [弃用/移除]** 旧 golden 契约 `test/contracts/http-goldens/gpu-detail-ok.json`(旧 `/api/vgpu` GPU 详情)与 `workloads-page.json`(旧工作负载分页)整文件删除,另两个 golden 重命名为 `api-v1-*`;后端冒烟新增一组"必须 404"断言覆盖 `/api/v1/nodes`、`/api/v1/overview/inventory`、`/v1/nodes`、`/q/openapi.yaml`。证据:`test/contracts/http-goldens/`、`test/unified-image/runtime-smoke.sh` — https://github.com/Project-HAMi/HAMi-WebUI/pull/387

## Project-HAMi/HAMi: 5eba23f5 -> 11fb0e74

- 比较: 5eba23f5680deb0703c1bcbb5cea2d365ac90631 -> 11fb0e74 | ahead=7 | files=12 | Release: v2.11.0
- 比较链接:https://github.com/Project-HAMi/HAMi/compare/5eba23f5680deb0703c1bcbb5cea2d365ac90631...11fb0e74548665f0ea71a6cc37c2b19121fecfda
- 7 个提交里 5 个是纯依赖 bump(debian base image、go-dcgm 1.4801.0→1.4801.1、cosign-installer 4.1.3→4.1.4、codeql-action、libvgpu 子模块),实质代码只有 1 个提交 + 1 个测试提交。

### AI 总结重点(源码 diff 为据)

- **Enflame vGCU 的 `Fit()` 之前没有任何 ResourceQuota 闸门,本次补上**:在"显存够 / 算力够"两道 continue 之后插入 `device.FitPodQuota(pod, allocated, EnflameVGCUDevice, tmpDevs[k.Type], device.ContainerDevice{...})`,不过就 `reason[common.ResourceQuotaNotFit]++` 并跳过该卡。注意它把**本次候选卡**(第 5 个参数,`profileMemoryMiB`/`profileCorePercent`)与**本 Pod 已试探分配的同类型卡**(`tmpDevs[k.Type]`)一起算进假设用量,所以是"整 Pod 累计 vs 命名空间配额",不是"单卡 vs 配额"。
  <details><summary>代码依据 pkg/device/enflame/device.go</summary>

  ```diff
   			klog.V(5).InfoS(common.CardInsufficientCore, "pod", klog.KObj(pod), "device", dev.ID, ...)
   			continue
   		}
  +		if !device.FitPodQuota(pod, allocated, EnflameVGCUDevice, tmpDevs[k.Type], device.ContainerDevice{
  +			UUID: dev.ID, Type: EnflameVGCUDevice, Usedmem: profileMemoryMiB, Usedcores: profileCorePercent,
  +		}) {
  +			reason[common.ResourceQuotaNotFit]++
  +			klog.V(3).InfoS(common.ResourceQuotaNotFit, "pod", klog.KObj(pod), "memreq", profileMemoryMiB, "coresreq", profileCorePercent)
  +			continue
  +		}
   		if k.Nums > 0 {
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi/pull/3565
- **`FitPodQuota` 是昨天 `quota_scope.go` 那套作用域配额的统一入口,Enflame 接入后"新式路径"覆盖 7 个厂商**:该 helper 先把 `allocated` 深拷成 `hypo`、追加 `tentative + candidates`,再过 `CollapseInitContainerUsage(pod, hypo)` 折叠 init 容器用量,最后汇总 `Usedmem`/`Usedcores` 交给 `GetLocalCache().FitQuotaForPod(pod, mem, core, devType)`——**即配额判定吃的是 pod 级而非 namespace 级签名**,这是昨天 `FitQuota(ns,...)`→`FitQuotaForPod(pod,...)` 改造的下游。
  <details><summary>代码依据 pkg/device/quota.go(现状,非本期改动)</summary>

  ```go
  func FitPodQuota(pod *corev1.Pod, allocated *PodDevices, devType string, tentative ContainerDevices, candidates ...ContainerDevice) bool {
  	hypo := PodDevices{}
  	...
  	cur := append(ContainerDevices{}, tentative...)
  	cur = append(cur, candidates...)
  	hypo[devType] = append(hypo[devType], cur)
  	var mem, core int64
  	for _, ctrDevs := range CollapseInitContainerUsage(pod, hypo)[devType] {
  		for _, val := range ctrDevs { mem += val.Usedmem; core += val.Usedcores }
  	}
  	return GetLocalCache().FitQuotaForPod(pod, mem, core, devType)
  }
  ```
  </details>
  代码检索结果(HEAD `11fb0e74`):调 `device.FitPodQuota` 的是 `enflame/device.go`(本期新增)、`metax/sdevice.go`、`kunlun/vdevice.go`、`hygon/device.go`、`ascend/device.go`、`iluvatar/device.go`、`mthreads/device.go`;`nvidia`/`amd`/`cambricon` 仍是各自的私有 `fitQuota()` 包一层再调 `FitQuotaForPod`;`biren`/`tecorigin`/`vastai`/`awsneuron`/`remotegpu` 的 `device.go` 里 grep 不到 `Quota`。
- **Metax sGPU 的 QoS 策略写入行为被测试锁定(行为本身未变)**:`TestMetaxSDevices_AddResourceUsage` 的用例表从"只校验 `*device.DeviceUsage` 整体相等"重构为逐字段断言 + 新增 `pod` 入参和 `wantQosExists`/`wantQos`,**把 `AddResourceUsage` 会按 Pod 注解 `MetaxSGPUQosPolicy` 往 `DeviceUsage.CustomInfo["QosPolicy"]` 写值、且 `Usedcores == 100`(整卡独占)时清空该键这件事固定下来**。同一提交新增 `PatchAnnotations` 用例。这是测试侧改动(+289/-31),不是功能变更。
  <details><summary>代码依据 pkg/device/metax/sdevice_test.go</summary>

  ```diff
  -		name: "test add resource usage",
  -		deviceUsage: &device.DeviceUsage{ ID: "dev-0",
  +		name: "non-online exclusive pod clears QosPolicy when Usedcores is 100",
  +		pod: &corev1.Pod{ObjectMeta: metav1.ObjectMeta{
  +			Annotations: map[string]string{MetaxSGPUQosPolicy: FixedShare}}},
  +		usage: &device.DeviceUsage{ID: "GPU-1", Used: 0, Usedcores: 0, Usedmem: 0,
  +			CustomInfo: map[string]any{"QosPolicy": BestEffort}},
  +		ctr: &device.ContainerDevice{UUID: "GPU-1", Usedcores: 100, Usedmem: 4096},
  +		wantUsed: 1, wantUsedcores: 100, wantUsedmem: 4096,
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi/pull/3563
- **主仓的 `libvgpu` 子模块指针推进到 HAMi-core `d464701`**,即把昨天那批 HAMi-core 改动(`cuMemAllocAsync` 按 stream 归属设备记账、删 `CUDA_REDIRECT`)纳入主仓镜像构建基线。
  <details><summary>代码依据 libvgpu</summary>

  ```diff
  -Subproject commit 7e686fe2b46d206fb6fcb11d24d65df8f6f72151
  +Subproject commit d4647013f3c0c451274a0dec7ad0af8646ad604c
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi/pull/3560

### 后续发展方向 [AI]

- **配额闸门会继续按厂商补齐,直到收进公共 `Fit` 骨架**:同一个 `FitPodQuota(pod, allocated, <VendorDevice>, tmpDevs[...], ContainerDevice{...})` 调用形状已在 7 个厂商包里逐字复制,本期 Enflame 的 diff 与 Metax/Kunlun 的既有调用几乎同构。落点大概率是把这段从各 `Fit()` 里抽到 `pkg/device` 的公共前置钩子。证据只覆盖 Enflame 这一处 +7 行 hunk 和 HEAD 的调用点检索,**未展开各 PR 讨论,也未见任何重构 proposal 文件**。
- **Metax sGPU 的 QoS 策略(`FixedShare`/`BestEffort`)正在从"能跑"走向"有契约"**:本期只是给 `AddResourceUsage` 的 QoS 写入/清空补断言,但这类"先补测试再改行为"的次序意味着该字段后续可能进入对外注解或 CRD。证据仅为 `sdevice_test.go` 的测试表,**`*_types.go` 与 `charts/` 本期未动**,所以目前没有对外契约化的迹象。

## Project-HAMi/HAMi-WebUI: 5cc511a1 -> 12c3e132

- 比较: 5cc511a14701da0dd267a49e966367b4d1bddaa0 -> 12c3e132 | ahead=12 | files=300 | Release: v1.3.0
- 比较链接:https://github.com/Project-HAMi/HAMi-WebUI/compare/5cc511a14701da0dd267a49e966367b4d1bddaa0...12c3e132742aba49aa66603b45be2140e3186dc3
- **取数说明**:helper 因 `files=300` 被 GitHub API 截断而落到 OVERVIEW 模式(改动量集中在 `packages/web` 的 221 个文件,主要是 #384 的目录扁平化)。下面的符号级结论是我用 per-commit commits API **单独补拉 `server/**`、`test/**`、`charts/**` 的真实 patch** 后写的;**前端 `packages/web` 的 221 个文件未逐文件读**,前端侧结论仅限于 `package.json`/脚本/契约测试这几处能看到 hunk 的地方。

### AI 总结重点(源码 diff 为据)

- **后端端口语义彻底二分:`:8000` 从"全功能 API + swagger"退化为"运维探针面"**。`NewHTTPServer` 删掉全部 11 条 `v1.Register*HTTPServer(srv, ...)` 注册和 `srv.HandlePrefix("/q/", openapiv2.NewHandler())`,只留 `/metrics` 与 `/readyz`;公开 API 搬进新类型 `APIHandler struct { nethttp.Handler }`,由 `NewAPIHandler` 构造且**不绑监听**,`main.go` 的 `newWebServer` 入参类型从 `*kratoshttp.Server` 换成 `server.APIHandler`。注意 `http.RequestQueryDecoder(overviewQuery)` 一并从 `:8000` 迁到 `APIHandler`——**旧端口即便路径对也解不了 overview 的查询串**。
  <details><summary>代码依据 server/internal/server/http.go</summary>

  ```diff
  +// APIHandler serves the public /api/v1/* endpoints in-process behind the
  +// unified Web entry on port 3000 without binding an external listener.
  +type APIHandler struct {
  +	nethttp.Handler
  +}
  +func NewAPIHandler(...) APIHandler {
  +	opts := []http.ServerOption{ http.Middleware(recovery.Recovery(), metrics.Server()),
  +		http.RequestQueryDecoder(overviewQuery), ... }
  +	srv := http.NewServer(opts...)
  +	v1.RegisterResourcesHTTPServer(srv, service.NewResourcesService(node, card, ctr, workload, scheduling, deviceConfig, about))
  +	pb.RegisterOverviewHTTPServer(srv, overview)
  +	pb.RegisterTelemetryHTTPServer(srv, telemetrySvc)
  +	return APIHandler{Handler: srv}
  +}
  +// NewHTTPServer builds the internal :8000 HTTP server exposing /metrics and /readyz only.
   func NewHTTPServer(c *conf.Bootstrap,
  -	node *service.NodeService, card *service.CardService, ctr *service.ContainerService,
  -	monitor *service.MonitorService, ... about *service.AboutService,
   	gatherer prometheus.Gatherer, logger log.Logger) *http.Server {
  -		http.RequestQueryDecoder(overviewQuery),
  -	v1.RegisterNodeHTTPServer(srv, node)
  -	v1.RegisterCardHTTPServer(srv, card)
  -	v1.RegisterMonitorHTTPServer(srv, monitor)
  -	... (共 11 条注册全删)
  -	srv.HandlePrefix("/q/", openapiv2.NewHandler())
   	srv.Handle("/metrics", promhttp.InstrumentMetricHandler(...))
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/387
- **gRPC 面消失**:`grpc.go` 整文件删除(含 `NewGRPCServer` 与 7 条 `v1.Register*Server(srv, ...)`),`ProviderSet` 同步改写。`conf` 里的 `c.Server.Grpc.{Network,Addr,Timeout}` 自此无人读取。
  <details><summary>代码依据 server/internal/server/grpc.go + server.go</summary>

  ```diff
  -// NewGRPCServer new a gRPC server.
  -func NewGRPCServer(c *conf.Bootstrap, node *service.NodeService, ... ) *grpc.Server {
  -	srv := grpc.NewServer(opts...)
  -	v1.RegisterNodeServer(srv, node)
  -	...
  -	v1.RegisterDeviceConfigServer(srv, deviceConfig)
  -	return srv
  -}
  -var ProviderSet = wire.NewSet(NewGRPCServer, NewHTTPServer)
  +var ProviderSet = wire.NewSet(NewHTTPServer, NewAPIHandler)
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/387
- **设备预留聚合从"按 alias 单键"改为"按 {节点 UID, 设备 ID} 复合键",修掉跨节点串账**:`AggregateDeviceReservations` 的返回类型由 `map[string]DeviceReservation` 变为 `map[DeviceReservationKey]DeviceReservation`,`NodeService.buildNodeReply` 与 `SummaryUseCase.GetGPUSummary` 的查表同步带上 `NodeUID`。**此前两个节点上出现相同 `AliasId`(DCU 的 `<node>-dcu-<idx>` 之外、注册 ID 被重写的场景)会把彼此的 slots/cores/memory 累加到一起**。
  <details><summary>代码依据 server/internal/biz/pod.go + summary.go</summary>

  ```diff
  +// DeviceReservationKey scopes reservations to a specific node incarnation and
  +// registered device alias so repeated aliases across nodes never bleed.
  +type DeviceReservationKey struct {
  +	NodeUID  string
  +	DeviceID string
  +}
  -func AggregateDeviceReservations(containers []*Container) map[string]DeviceReservation {
  -	res := make(map[string]DeviceReservation)
  +func AggregateDeviceReservations(containers []*Container) map[DeviceReservationKey]DeviceReservation {
  +	res := make(map[DeviceReservationKey]DeviceReservation)
  -			entry := res[cd.UUID]
  +			key := DeviceReservationKey{NodeUID: ctr.NodeUID, DeviceID: cd.UUID}
  +			entry := res[key]
  -	reservation := reservations[device.AliasId]
  +	reservation := reservations[DeviceReservationKey{NodeUID: device.NodeUid, DeviceID: device.AliasId}]
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **新增 `RegistrationID` 贯穿 provider→biz→proto,专治"厂商把 uuid 重写成物理序列号"**:`util.DeviceInfo`/`biz.DeviceInfo` 各加一个 `RegistrationID string`;Hygon provider 在用 DCU 真实 ID 覆盖 `nodedevice.ID` 之前,**先把节点注册时的原始 ID 存进 `RegistrationID`**;`card.proto` 加 `optional string registration_id = 27` 把它透出。
  <details><summary>代码依据 server/internal/provider/hygon/provider.go + api/v1/card.proto</summary>

  ```diff
  +		if devInfo.ID != "" && devInfo.ID != nodedevice.ID {
  +			nodedevice.RegistrationID = nodedevice.ID
  +		}
   		nodedevice.ID = devInfo.ID
   		nodedevice.AliasId = fmt.Sprintf("%s-dcu-%d", node.Name, devInfo.Index)
  +  // Original node-registration ID before a legacy provider (e.g. DCU) rewrites uuid to physical serial.
  +  optional string registration_id = 27;
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **`/api/v1/monitor/range` 装上三道硬边界,range 查询不再能把后端拖死**:新增常量 `maxRangePointsPerSeries = 11000`(对齐 Prometheus 自身上限)与 `maxRangeTotalPoints = 200000`;请求侧新增 `req.GetRange() == nil`、`step <= 0`、`end < start` 三个前置拒绝;回包侧按 `len(res.Data) > maxRangeTotalPoints/pointsPerSeries` 二次拒绝;`fillLessSamplePoint` 签名加 `ctx` 并可返回 error(补点循环现在可被取消)。
  <details><summary>代码依据 server/internal/service/monitor.go</summary>

  ```diff
  +const (
  +	maxRangePointsPerSeries int64 = 11000
  +	maxRangeTotalPoints     int64 = 200000
  +)
   func (s *MonitorService) QueryRange(ctx context.Context, req *pb.QueryRangeRequest) (*pb.RangeResponse, error) {
  +	if req.GetRange() == nil { return nil, pb.ErrorTransformError("range is required") }
  +	if step <= 0 { return nil, pb.ErrorTransformError("step must be positive") }
  +	if endTime.Before(startTime) { return nil, pb.ErrorTransformError("end time must not be before start time") }
  +	steps := int64(endTime.Sub(startTime) / step)
  +	if steps >= maxRangePointsPerSeries { return nil, pb.ErrorTransformError("range query exceeds maximum %d points per series", maxRangePointsPerSeries) }
  +	if len(res.Data) > 0 && int64(len(res.Data)) > maxRangeTotalPoints/pointsPerSeries {
  +		return nil, pb.ErrorTransformError("range query exceeds maximum %d total points", maxRangeTotalPoints)
  +	}
  -		sample.Values = fillLessSamplePoint(startTime, endTime, step, sample.Values)
  +		filled, err := fillLessSamplePoint(ctx, startTime, endTime, step, sample.Values)
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **exporter 新增"过期即摘牌"语义,终止"旧值配新时间戳"的假新鲜**:`MetricsGenerator` 加字段 `lastCommitAt time.Time`,`commitCycle()` 后 `recordCommitTime(finished)`;新函数 `expireCommittedCells(now, maxAge)` 在 `len(s.prev) > 0 && now.Sub(lastCommitAt) > maxAge` 时对所有保留 cell 调 `gauge.DeleteLabelValues(c.labels...)` 并清空 `s.prev`;`runOnce` 的 fatal 分支用 `provider.TelemetryMaxSampleAge` 作为 maxAge 调它并打 Warn。**此前连续硬失败只会"保留上次已提交 cell",Prometheus 每次 scrape 都给旧值盖新时间戳**。
  <details><summary>代码依据 server/internal/exporter/cells.go + exporter.go</summary>

  ```diff
  +// expireCommittedCells prunes retained legacy GaugeVec cells once repeated fatal
  +// refresh failures outlast maxAge so Prometheus stops re-scraping expired values
  +// with fresh timestamps.
  +func (s *MetricsGenerator) expireCommittedCells(now time.Time, maxAge time.Duration) bool {
  +	if len(s.prev) == 0 || s.lastCommitAt.IsZero() || maxAge <= 0 || now.Sub(s.lastCommitAt) <= maxAge { return false }
  +	for _, c := range s.prev { c.gauge.DeleteLabelValues(c.labels...) }
  +	s.prev = nil
   	if isFatalRefreshFailure(err) {
   		s.dropCurrentCycle()
  +		if s.expireCommittedCells(finished, provider.TelemetryMaxSampleAge) {
  +			s.log.Warnw("msg", "expired stale metrics cells after repeated fatal refresh failures", ...)
  +		}
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **遥测观测量从 3 项扩到 7 项,温度/功耗/MIG 显存进入同一套"已知/过期"状态机**:`resourceview.DeviceObservation` 新增 `TemperatureCelsius`、`PowerWatts`、`MigMemoryUsedBytes`、`MigMemoryTotalBytes`;`AgeObservation` 的过期遍历列表同步扩到 7 个字段(**过期判定不再只盖显存和利用率**);`PhysicalGroup.Observation` 的 legacy 回退分支加 `needTemp`/`needPower`/`needMig` 三个开关,MIG 显存按 used/total 成对回退;`mergeSupplementalObservation` 新增"base 为空才用 extra"的三段补洞(利用率/已用显存/物理显存)。
  <details><summary>代码依据 server/internal/resourceview/observations.go + physical_observations.go</summary>

  ```diff
   type DeviceObservation struct {
   	MemoryPhysicalBytes, MemoryUsedBytes, UtilizationRatio Quantity
  +	TemperatureCelsius, PowerWatts                         Quantity
  +	MigMemoryUsedBytes, MigMemoryTotalBytes                Quantity
   }
  -	for _, field := range []*Quantity{&result.MemoryPhysicalBytes, &result.MemoryUsedBytes, &result.UtilizationRatio} {
  +	for _, field := range []*Quantity{
  +		&result.MemoryPhysicalBytes, &result.MemoryUsedBytes, &result.UtilizationRatio,
  +		&result.TemperatureCelsius, &result.PowerWatts,
  +		&result.MigMemoryUsedBytes, &result.MigMemoryTotalBytes,
  +	} {
  -	if needUtil || needMemory {
  +	needTemp := needsFallback(out.TemperatureCelsius)
  +	needPower := needsFallback(out.PowerWatts)
  +	needMig := needsFallback(out.MigMemoryUsedBytes)
  +	if needUtil || needMemory || needTemp || needPower || needMig {
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/383
- **容器历史趋势查询新增"分配量对账"闸门**:`TelemetryService` 结构体新增 `containers *ContainerService` 依赖(`NewTelemetryService(promClient, containers)`),`parsedTrendsQuery` 加 `expectedDeviceCount`/`expectedVgpuCount` 两字段,`HistoricalObservationReader` 新增 `TrendsWithExpectedAllocation(...)`,原 `Trends` 退化为 `r.trends(ctx, req, 0, 0)`;新 helper `containerExpectedAllocation` 从 `ContainerReply` 取 `AllocatedDevices` 与 `DeviceIds`,**只有二者数量一致时才返回期望值,否则返回 (0,0) 不做对账**。即容器维度的趋势曲线要求 Prometheus 侧命中的设备数与 API 侧声明的分配一致,否则不出图。
  <details><summary>代码依据 server/internal/service/telemetry.go + internal/telemetry/historical.go</summary>

  ```diff
   type TelemetryService struct {
  -	reader *telemetry.HistoricalObservationReader
  +	reader     *telemetry.HistoricalObservationReader
  +	containers *ContainerService
   }
  -func NewTelemetryService(promClient *prom.Client) *TelemetryService {
  -	return NewTelemetryServiceWithReader(telemetry.NewHistoricalObservationReader(promClient))
  +func NewTelemetryService(promClient *prom.Client, containers *ContainerService) *TelemetryService {
  +	return &TelemetryService{reader: telemetry.NewHistoricalObservationReader(promClient), containers: containers}
   }
  +func containerExpectedAllocation(ctr *v1.ContainerReply) (int, int) {
  +	vgpuCount := int(ctr.GetAllocatedDevices())
  +	deviceIDs := ctr.GetDeviceIds()
  +	if vgpuCount <= 0 || len(deviceIDs) != vgpuCount { return 0, 0 }
  +// TrendsWithExpectedAllocation behaves like Trends while requiring container
  +// scope queries to match the expected unique device count and vGPU slot sum.
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/381
- **设备传感器趋势的 PromQL selector 补上 `provider` 维度,修掉多厂商同 UUID 串线**:`buildDeviceSensorTrendSpecs` 的 selector 从 `node=...,device_uuid=...` 改成 `node=...,provider=...,device_uuid=...`(`parts[0]` 即厂商)。**此前同一节点上两家厂商若出现相同 `device_uuid`,趋势序列会合并**。
  <details><summary>代码依据 server/internal/telemetry/historical.go</summary>

  ```diff
  -		selector = fmt.Sprintf("node=%s,device_uuid=%s", strconv.Quote(parts[1]), strconv.Quote(rawUUID))
  +		selector = fmt.Sprintf("node=%s,provider=%s,device_uuid=%s", strconv.Quote(parts[1]), strconv.Quote(parts[0]), strconv.Quote(rawUUID))
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **node informer 从"纯事件驱动"改成"事件 + 30s 定时兜底 + 可中断"**:`nodeRepo` 新增 `refreshInterval` 字段(常量 `defaultNodeRefreshInterval = 30 * time.Second`),`updateLocalNodes` 的 `for { select }` 从只收 `nodeNotify` 变成同时收 `ticker.C` 与 `data.stopCh`,刷新主体抽成 `refreshLocalNodes(stopCh)` 并在每个 provider、每个 node 迭代前检查 stopCh;通知入口统一成 `notifyNodeChange()`(容量 1 的 channel + default 丢弃 = **事件合并**)。
  <details><summary>代码依据 server/internal/data/node.go</summary>

  ```diff
  +const defaultNodeRefreshInterval = 30 * time.Second
  +	refreshInterval time.Duration
  +func (r *nodeRepo) notifyNodeChange() {
  +	select { case r.nodeNotify <- struct{}{}: default: }
  +}
   func (r *nodeRepo) updateLocalNodes() {
  +	stopCh := r.stopChan()
  +	if r.refreshInterval > 0 { ticker := time.NewTicker(r.refreshInterval); defer ticker.Stop(); tickCh = ticker.C }
   	for {
   		select {
  +		case <-stopCh:
  +			return
   		case <-r.nodeNotify:
  +		case <-tickCh:
   		}
  +		r.refreshLocalNodes(stopCh)
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/388
- **exporter 的 inventory 快照重试从"最多 1 次"扩成"分级重试"**:原逻辑是 `Snapshot()` 一次、变了再读一次、还变就报 `inventory changed during both reads` 直接留空窗;新逻辑引入 `snapshotRetryAttempts = 12` / `allocSnapshotRetryAttempts = 2` / `snapshotRetryDelay = 200ms`,并用新函数 `transientContinuityScope(snapshot)` 区分**节点覆盖不完整(可重试到 12 次)**与**分配面抖动(只重试 2 次)**,还会在 `ctx` 剩余时间不足 `3×delay` 时提前退出。目标是消掉趋势曲线里的空洞。
  <details><summary>代码依据 server/internal/exporter/resource_telemetry.go</summary>

  ```diff
  +const (
  +	snapshotRetryAttempts      = 12
  +	allocSnapshotRetryAttempts = 2
  +	snapshotRetryDelay         = 200 * time.Millisecond
  +)
  -	if err == nil && snapshotChanged(snapshot) {
  -		// Retry once on the local informer cache before allowing a gap.
  -		snapshot, err = s.resourceSource.Snapshot(ctx)
  -	}
  -	if err == nil && snapshotChanged(snapshot) {
  -		err = errors.New("inventory changed during both reads")
  +	for range snapshotRetryAttempts {
  +		nodeValid := snapshot.NodeCoverage.GetComplete() && resourceview.ValidateCoverage(snapshot.NodeCoverage) == nil
  +		transientNode, transientAlloc := transientContinuityScope(snapshot)
  +		if !nodeValid { if !transientNode { break } } else {
  +			if !transientAlloc || allocRetries >= allocSnapshotRetryAttempts { break }
  +			if deadline, ok := ctx.Deadline(); ok && time.Until(deadline) <= snapshotRetryDelay*3 { break }
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/391
- **Ascend 910C 的"未解析设备"元数据被捞出来补进节点清单**:新增 `addUnresolvedDeviceMetadata(nodes, snapshot.Devices)`,对 `Kind != "physical"` 或 `parentId` 未知的设备(注释点名 `Ascend910C npu_module registrations`)**只取 `Model` 和 `canonicalNodeProvider(Identity.Provider)` 合并进节点的 models/providers 集合,显式不动物理卡计数**。
  <details><summary>代码依据 server/internal/service/node_inventory.go</summary>

  ```diff
  +// Surface registered model and provider metadata from unresolved devices (e.g.
  +// Ascend910C npu_module registrations) without altering physical card counts.
  +func addUnresolvedDeviceMetadata(nodes []inventoryNode, devices []resourceview.Device) {
  +	for _, d := range devices {
  +		if d.Kind == "physical" && d.States["kind"].GetState() == resourceview.Known { continue }
  +		if d.ParentIdentity != nil && d.States["parentId"].GetState() == resourceview.Known { continue }
  +		if d.Model != "" && d.States["model"].GetState() == resourceview.Known { n.models[d.Model] = struct{}{} }
  +		if provider := canonicalNodeProvider(d.Identity.Provider); provider != "" { n.providers[provider] = struct{}{} }
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/390
- **容器维度新增 CPU/内存 limit 透出与集群级 Top5 排行**:`ContainerReply` 加 `cpu_limit_cores`/`memory_limit_bytes` 并在 `GetAllContainers`/`GetContainer` 两处赋值;新 RPC `GetContainerRankings` → `WorkloadService.GetWorkloadRankings`,常量 `workloadRankingLimit = 5`,**按节点/设备计数时若同名实体跨多个 node_uid 则把 `nodeUID` 清空并标 `ambiguousUID`**(不猜归属)。
  <details><summary>代码依据 server/api/v1/resources.proto + internal/service/workload.go</summary>

  ```diff
  +  rpc GetContainerRankings (GetContainerRankingsRequest) returns (WorkloadRankingsReply) {
  +    option (google.api.http) = { get: "/api/v1/containers/rankings" };
  +  }
  +const workloadRankingLimit = 5
  +// GetWorkloadRankings computes the cluster-wide Top 5 workload rankings from
  +// allocated containers without table-filter or pagination truncation.
  +		} else if nodeUID != "" {
  +			if entry.nodeUID == "" && !entry.ambiguousUID { entry.nodeUID = nodeUID
  +			} else if entry.nodeUID != nodeUID { entry.nodeUID = ""; entry.ambiguousUID = true }
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/382
- **`ListAll` 把锁持有范围收窄,并用 facts 回填缺失的 NodeUID**:`podRepo.ListAll` 不再 `defer r.mutex.RUnlock()` 包住整个解释过程,而是先在锁内把 `r.pods` 拷进切片再解锁;解锁后对每个容器,若 `item.NodeUID == ""` 则用 `r.facts.NodeAssignment(pod.UID).UID` **拷贝一份后回填**(不改共享对象)。同文件 `NodeHolders` 把 `CoreUnknown = CoreUnknown || d.CoreAllocationUnknown` 换成"置 true 并 `CoreUnknownCount++`",`addInitReservations` 同步计数。
  <details><summary>代码依据 server/internal/data/pod.go</summary>

  ```diff
  -	defer r.mutex.RUnlock()
  +	pods := make([]*biz.PodInfo, 0, len(r.pods))
  +	for _, pod := range r.pods { pods = append(pods, pod) }
  +	r.mutex.RUnlock()
  +		var factNodeUID string
  +		if r.facts != nil { factNodeUID = string(r.facts.NodeAssignment(pod.UID).UID) }
  +			if item.NodeUID == "" && factNodeUID != "" { copied := *item; copied.NodeUID = factNodeUID; item = &copied }
  -				total.CoreUnknown = total.CoreUnknown || d.CoreAllocationUnknown
  +				if d.CoreAllocationUnknown { total.CoreUnknown = true; total.CoreUnknownCount++ }
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/385
- **chart 侧给默认 resources 标注了适用规模**:`charts/hami-webui/values.yaml` 在 `resources:` 上方加注释"Default starting budget targets clusters with fewer than 1,000 watched Pods",配套新增 `server/internal/data/scale_bench_test.go` 与 5k–10k 规模基准/容量规划文档(`docs/installation/helm/index.md#resource-sizing`)。**默认 `limits.cpu: 250m` 本身未改**。
  <details><summary>代码依据 charts/hami-webui/values.yaml</summary>

  ```diff
  +# Default starting budget targets clusters with fewer than 1,000 watched Pods; see docs/installation/helm/index.md#resource-sizing.
   resources:
     limits:
       cpu: 250m
  ```
  </details>
  来源:https://github.com/Project-HAMi/HAMi-WebUI/pull/389

### 后续发展方向 [AI]

- **WebUI 后端正在从"Kratos 多传输微服务"收敛成"单进程 Web 应用 + 旁路 metrics"**:同一天里 gRPC server、swagger handler、独立 `cmd/server` 二进制、独立 `server/Dockerfile` 四样一起删,`:8000` 只剩探针,公开 API 变成不绑端口的 `APIHandler`。这意味着**它放弃了"被别的服务当 API 后端调用"这条路**,定位收窄为自带前端的控制台。对我们产品的启示:如果曾打算直接消费 HAMi-WebUI 的 `/api/vgpu` 或 gRPC 做二次集成,这条路已经断了,后续只能走 `/api/v1`(且需穿 Web entry 的 `:3000`);更稳的做法是直接消费 `hami_webui_device_*` / `hami_webui_prom_*` 这套 Prometheus 指标。证据覆盖 `server/**` 的真实 hunk,**未读 #384 的 221 个前端文件,也未展开各 PR 的讨论**。
- **"真值而非零值"的工程方法论已经固化成模式,并开始外溢到数据模型**:本期三处独立改动用的是同一招——`AgeObservation` 让读取时也能把 known 降级为 stale、`expireCommittedCells` 让硬失败超寿命就摘牌、`ambiguousUID` 在归属不唯一时清空而不是猜。配合 `RegistrationID`(保留被厂商重写前的原始 ID)和 `CoreUnknownCount`(从 bool 升成计数),**可以判断它在往"每个字段都带可信度/来源"的方向走**。对我们产品的启示:多厂商混合集群里"显示 0"和"不知道"必须在 API 层就区分,否则容量与计费口径没法对账。证据只覆盖 `resourceview`/`exporter`/`biz` 三个包的 hunk,**没有看到相关 proposal 或 design 文档**。
- **规模化目标明确指向 5k–10k Pod 级集群,瓶颈治理从"查询端限流"推进到"采集端连续性"**:`maxRangePointsPerSeries`/`maxRangeTotalPoints` 封住查询爆炸、`snapshotRetryAttempts = 12` 配 `transientContinuityScope` 分级重试消趋势空洞、node informer 加 30s 定时兜底 + stopCh 可中断、`ListAll` 收窄锁范围,再加上新增的 `scale_bench_test.go` 与 5k–10k 基准文档。**但 chart 默认 `limits.cpu: 250m` 没动,只加了一行"适用 <1000 Pod"的注释**——即大规模下需要用户自己按文档调资源,产品尚未提供分档预设。证据覆盖 `values.yaml` 与各 Go hunk,**基准文档正文(`docs/installation/helm/index.md`)未逐行读**。
- **证据边界**:本期 `*_types.go` / `config/crd` / `/crds/` 零命中(WebUI 是 proto 契约而非 CRD),`docs/proposals` 与 `/design/` 也未命中;Release 维持 HAMi `v2.11.0`、WebUI `v1.3.0`,**无版本跨档**。

## 本期无实质改动(折叠)

<details><summary>3 个仓零新提交</summary>

- `Project-HAMi/HAMi-core`:HEAD 仍是 `d4647013`,无新提交(昨天那批 `cuMemAllocAsync` 改动今天被主仓以子模块形式吸收)。
- `Project-HAMi/volcano-vgpu-device-plugin`:HEAD 仍是 `4781e41d`,无新提交;Release `volcano-vgpu-device-plugin-1.13.0` 未变。
- `Project-HAMi/ascend-device-plugin`:HEAD 仍是 `9325759b`,无新提交;Release `ascend-device-plugin-0.2.2` 未变(helper 首扫 Release 字段返空,重跑确认是瞬时抖动)。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)

<!-- ANCHOR repo=Project-HAMi/HAMi sha=11fb0e74548665f0ea71a6cc37c2b19121fecfda branch=master release=v2.11.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=d4647013f3c0c451274a0dec7ad0af8646ad604c branch=main release=— scanned=2026-11-29 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=4781e41df9edac3c30e882a5183409601643c644 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=9325759b9d297302908e91e17d81a2676ffd7a6f branch=main release=ascend-device-plugin-0.2.2 scanned=2026-11-29 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=12c3e132742aba49aa66603b45be2140e3186dc3 branch=main release=v1.3.0 scanned=2026-11-29 -->
