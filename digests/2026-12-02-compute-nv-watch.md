# NVIDIA 算力栈 diff 雷达 2026-12-02

## 摘要
- **dcgm-exporter 发布 4.10.0(4.9.0 → 4.10.0,跨 minor),有两处破坏性改动**:① 默认采集的 PCIe/NVLink 吞吐指标改名,加了 `_PER_SECOND` 后缀(`DCGM_FI_PROF_PCIE_TX_BYTES` → `DCGM_FI_PROF_PCIE_TX_BYTES_PER_SECOND` 等 4 个),依赖旧名的告警和大盘会静默断数;② 删除 metrics 端口上的 `/health`,探针改为走独立 health 监听(`/healthz` / `/readyz`,Helm 默认端口 9401)。**gpu-operator main 仍默认用 4.9.0,自带 DaemonSet 探针仍打 `:9400/health`**,所以只把 operator 里的 exporter 镜像覆盖成 4.10.0,三个探针都会 404。
- **gpu-operator**:ClusterPolicy 里 `dcgmExporter.annotations` 原来只作用于 Pod,现在也会合并到 exporter 的 Service 上(ClusterPolicy 和独立 DCGMExporter CR 两条路径都改了),而且用户值可以覆盖默认的 `prometheus.io/scrape: "true"`。没有改 CRD 字段。
- **KAI-Scheduler 两个修复**:① PodGroup 注解更新从 JSON Patch(RFC 6902)换成 Merge Patch。原来在途更新没落地时,下一次 patch 会被 API Server 拒绝,然后无限重试。② LeaderWorkerSet 同时用 `LeaderReady` 启动和分段(subGroupSize)时,未调度的 leader 以前会因为 `segmentSize > replicasSize=1` 报错、无法分组,现在改为不分段处理。KAI 最大 semver 从 v0.19.0 到 v0.19.1,只是补丁版,不算跨档。

## 当日重要改变
- NVIDIA/dcgm-exporter [版本跨档] 4.9.0 → 4.10.0(2026-11-30),区间里只有一个发版 squash 提交 517dd340。https://github.com/NVIDIA/dcgm-exporter/releases/tag/4.10.0
- NVIDIA/dcgm-exporter [弃用/移除] 4 个 profiling 指标改名(默认采集的 PCIe TX/RX、可选的 NVLink TX/RX)。证据:`etc/default-counters.csv` 和 `etc/dcp-metrics-included.csv` 中的同一组 4 行替换。https://github.com/NVIDIA/dcgm-exporter/commit/517dd340bea6a7af9688a0f39992b203aec21bfe
- NVIDIA/dcgm-exporter [弃用/移除] metrics 监听不再提供 `/health`。HEAD `internal/pkg/server/server.go` 里路由只剩 `/`、`/metrics`、`/debug/pprof/*`;探针迁到新文件 `internal/pkg/server/health.go` 的独立 `newHealthServer`(只注册 `/healthz` 和 `/readyz`),而且要配置 `server.listen_health` 才会启动。Helm chart 的三个探针同步改了。**跨仓影响**:gpu-operator HEAD 的 `manifests/state-dcgm-exporter/0700_daemonset.yaml` 三个探针仍是 `port: 9400, path: /health`,默认镜像 `version: 4.9.0`。https://github.com/NVIDIA/dcgm-exporter/releases/tag/4.10.0

## NVIDIA/gpu-operator: 877c9860 -> a3a7be2b
- 比较: 877c98604aa7e9d88bf5b805307172acdf73548e -> a3a7be2b | ahead=4 | files=9 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/877c98604aa7e9d88bf5b805307172acdf73548e...a3a7be2b64dd1cfb9665475d25a8dc6fc9ee9091
- 实质提交只有 #3298:https://github.com/NVIDIA/gpu-operator/pull/3298 。另一个是 dependabot 的 k8sio 依赖升级(#3287,只动 go.mod/vendor),全量标题已用 compare API 核过,被过滤的 Bump 行里没有默认版本号改动。

### AI 总结重点(源码 diff 为据)
- **`TransformDCGMExporterService` 新增注解合并:`config.DCGMExporter.Annotations` 非空时,用 `maps.Copy` 覆盖写进 Service 的 `ObjectMeta.Annotations`。** 以前这个字段只进 DaemonSet 的 Pod 模板,Service 上只有 manifest 里写死的 `prometheus.io/scrape: "true"`。现在用户自定义值会覆盖同名默认键(单测 "custom annotations override defaults":`scrape: "false"` 会胜出),并用 `for range 2` 校验重复 reconcile 的幂等性。
  <details><summary>代码依据 controllers/object_controls.go</summary>

  ```diff
   func TransformDCGMExporterService(obj *corev1.Service, config *gpuv1.ClusterPolicySpec) error {
  +	if len(config.DCGMExporter.Annotations) > 0 {
  +		if obj.Annotations == nil {
  +			obj.Annotations = make(map[string]string)
  +		}
  +		maps.Copy(obj.Annotations, config.DCGMExporter.Annotations)
  +	}
  +
   	serviceConfig := config.DCGMExporter.ServiceSpec
  ```
  </details>
- **独立 DCGMExporter CR 的渲染路径(`internal/state`)也同步改了**:Service 模板遍历 `.DCGMExporter.Spec.Annotations`,只有用户没给 `prometheus.io/scrape` 时才补默认 `"true"`。单测覆盖了 `scrape: ""`(空串也算用户显式设置,不会被默认值覆盖),同时断言 DaemonSet Pod 模板注解仍等于用户值。也就是说,同一组注解现在会同时打到 Pod 和 Service 上。
  <details><summary>代码依据 manifests/state-dcgm-exporter/0500_service.yaml</summary>

  ```diff
     annotations:
  +    {{- $scrapeAnnotationSet := false }}
  +    {{- range $k, $v := .DCGMExporter.Spec.Annotations }}
  +    {{- if eq $k "prometheus.io/scrape" }}
  +    {{- $scrapeAnnotationSet = true }}
  +    {{- end }}
  +    {{ $k | quote }}: {{ $v | quote }}
  +    {{- end }}
  +    {{- if not $scrapeAnnotationSet }}
       prometheus.io/scrape: "true"
  +    {{- end }}
  ```
  </details>
- 没有动 `api/nvidia/v1/clusterpolicy_types.go`:`Annotations` 是已有字段,只是扩大了作用范围,不算 CRD 变更。helper 的"重要改变探测"命中的是 `vendor/k8s.io/client-go/tools/clientcmd/api/helpers.go`(依赖升级带进来的),属于误报。

### 后续发展方向 [AI]
- operator 正在把 dcgm-exporter 的可观测入口交给用户自己配置:ServiceMonitor relabel(仓内已有)加上这次的 Service 注解。注解式 Prometheus 发现和 ServiceMonitor 并存,而且允许关掉注解发现(`scrape: "false"`),方便只用 Prometheus Operator 的环境避免重复抓取。证据只覆盖 Service 注解这一个 hunk,没看到 ServiceMonitor 侧本期有改动。
- 与 dcgm-exporter 4.10.0 的探针变更对照看:operator 的 exporter manifest 本期没有任何 health 端口或 `/healthz` 改动,默认版本仍是 4.9.0。按 4.10.0 release note 的说法("Use a GPU Operator release that supports the new health listener"),operator 侧适配应该还在后面。本期 diff 里没看到。

## NVIDIA/dcgm-exporter: 4e663a52 -> 517dd340
- 比较: 4e663a526c4624ad0e18ad816f09b7be2c5348a7 -> 517dd340 | ahead=1 | files=300(已被 API 截断) | Release: 4.10.0
- https://github.com/NVIDIA/dcgm-exporter/compare/4e663a526c4624ad0e18ad816f09b7be2c5348a7...517dd340bea6a7af9688a0f39992b203aec21bfe
- **大区间概览,没有逐文件读代码**:这是单个 squash 发版提交 `chore(release): prepare dcgm-exporter 4.10.0 (#784)`,改动热点在 `internal/pkg`(147 个文件)、`internal/e2e`(46)、`pkg/cmd`(31)、`deployment/templates`(4)。下面只对 release note 里的破坏性条目回到 patch 或 HEAD 文件逐条核对,其余条目只按 release note 聚成主题,不当作代码证据。

### AI 总结重点(源码 diff 为据,仅已核对项)
- **4 个吞吐指标改名(单位语义不变,仍是 bytes/s)**:默认 counters 里 `DCGM_FI_PROF_PCIE_TX_BYTES` / `RX_BYTES` 是**启用**行,NVLink 两行是注释掉的可选行,四个名字都加了 `_PER_SECOND` 后缀。release note 说自定义 collector 仍可用旧名。但默认部署导出的 series 名会变,PromQL、告警、录制规则和 Grafana 大盘都要改。
  <details><summary>代码依据 etc/default-counters.csv(dcp-metrics-included.csv 为同一 hunk)</summary>

  ```diff
  -DCGM_FI_PROF_PCIE_TX_BYTES,      gauge, The rate of data transmitted over the PCIe bus ...
  -DCGM_FI_PROF_PCIE_RX_BYTES,      gauge, The rate of data received over the PCIe bus ...
  -# DCGM_FI_PROF_NVLINK_TX_BYTES,    gauge, The rate of data transmitted over NVLink in bytes per second.
  -# DCGM_FI_PROF_NVLINK_RX_BYTES,    gauge, The rate of data received over NVLink in bytes per second.
  +DCGM_FI_PROF_PCIE_TX_BYTES_PER_SECOND, gauge, The rate of data transmitted over the PCIe bus ...
  +DCGM_FI_PROF_PCIE_RX_BYTES_PER_SECOND, gauge, The rate of data received over the PCIe bus ...
  +# DCGM_FI_PROF_NVLINK_TX_BYTES_PER_SECOND, gauge, The rate of data transmitted over NVLink in bytes per second.
  +# DCGM_FI_PROF_NVLINK_RX_BYTES_PER_SECOND, gauge, The rate of data received over NVLink in bytes per second.
  ```
  </details>
- **探针从 metrics 端口拆到独立的纯 HTTP health 监听**:Helm 模板把 startup/liveness/readiness 三处 `httpGet /health` 到 `service.port`(TLS 时走 HTTPS、basicAuth 时退化为 tcpSocket)全部换成 `dcgm-exporter.probeHandler`,并新增 `health` 容器端口。startup/liveness 用 `/healthz`,readiness 用 `/readyz`。HEAD 的 `health.go`(在 compare 里 patch 被截断,从 HEAD 补拉)显示:health 路由只注册这两个路径,只接受 GET/HEAD,3s 超时;`healthProbe` 在 metrics 监听启动成功之前一律返回 503;`healthStatus` 在 reload coordinator 停止时返回 503。HEAD 的 `server.go` 里 `/health` 已经不存在,只在 `c.ListenHealth != ""` 时才 `newHealthServer`。所以不用 Helm、也没配置 `server.listen_health` 的部署,**没有任何可用的 HTTP 探针路径**。
  <details><summary>代码依据 deployment/templates/daemonset.yaml</summary>

  ```diff
           livenessProbe:
  -          {{- if not $.Values.basicAuth.users }}
  -          httpGet:
  -            path: /health
  -            port: {{ .Values.service.port }}
  -            scheme: {{ ternary "HTTPS" "HTTP" $.Values.tlsServerConfig.enabled }}
  -          {{- else }}
  -          tcpSocket:
  -            port: {{ .Values.service.port }}
  -          {{- end }}
  +          {{- include "dcgm-exporter.probeHandler" (dict "root" $ "path" "/healthz") | nindent 10 }}
  ...
           readinessProbe:
  +          {{- include "dcgm-exporter.probeHandler" (dict "root" $ "path" "/readyz") | nindent 10 }}
  ```
  </details>
  <details><summary>代码依据 internal/pkg/server/health.go(HEAD 517dd340 补拉)</summary>

  ```go
  router.HandleFunc("/healthz", s.healthProbe(s.healthStatus)).Methods(http.MethodGet, http.MethodHead)
  router.HandleFunc("/readyz", s.healthProbe(s.readinessStatus)).Methods(http.MethodGet, http.MethodHead)
  ...
  func (s *MetricsServer) healthProbe(status func() int) http.HandlerFunc {
  	return func(w http.ResponseWriter, _ *http.Request) {
  		if !s.metricsServing.Load() {
  			w.WriteHeader(http.StatusServiceUnavailable)
  			return
  		}
  		w.WriteHeader(status())
  	}
  }
  ```
  </details>
  <details><summary>跨仓对照 gpu-operator HEAD a3a7be2b manifests/state-dcgm-exporter/0700_daemonset.yaml + values.yaml</summary>

  ```yaml
          livenessProbe:
            httpGet:
              port: 9400
              path: /health
  # deployments/gpu-operator/values.yaml
  dcgmExporter:
    version: 4.9.0
  ```
  </details>
- **运行时自愈的配置开关**:`etc/config.yaml` 新增 `hostengine_unreachable_timeout: 5m`(对应 `--dcgm-hostengine-unreachable-timeout`)和 `detect_mig_changes.enabled: true / every: 10s`,`cleanup_timeout` 的语义从"等待 DCGM 释放 watch"扩展为"超时后退出"。也就是说 DCGM 连续不可达 5 分钟,或 MIG 布局变化后无法重建 watch 时,exporter 会主动退出,交给 kubelet 重启。
  <details><summary>代码依据 etc/config.yaml</summary>

  ```diff
  +    hostengine_unreachable_timeout: 5m              # --dcgm-hostengine-unreachable-timeout
  +    detect_mig_changes:
  +      enabled: true                                # --enable-mig-change-watch; connection/count checks always run
  +      every: 10s                                   # --mig-change-poll-interval
  -    # cleanup_timeout: 5m                           # --dcgm-cleanup-timeout; wait for DCGM to release watches
  +    # cleanup_timeout: 5m                           # --dcgm-cleanup-timeout; max wait for DCGM to release or change watches, then exit
  ...
   server:
  +  # listen_health: ""                              # Set an address for Kubernetes probes, for example ":9401".
  ```
  </details>
- 仅来自 release note、**本期没有回到代码核对**的主题:混合型号节点按所有 GPU 共有的 profiling 字段启动;NVLink/NVSwitch 端口按实体采集;DRA ResourceSlice 整组替换时刷新标签;新增 `config show/validate/explain` 和 `catalog list/show` 子命令;内置 DCGM 4.8.0,DEB/RPM 要求 DCGM core `1:4.8.0-1` 及以上;TLS/web-config 挂载权限从 0664 收紧到 0440(这一项在 daemonset hunk 里可以看到)。

### 后续发展方向 [AI]
- **指标命名在向"带单位后缀"规范收敛**:这次只改了 4 个 `*_BYTES` 吞吐字段。从 CSV 注释行看,`*_TOTAL` counter 已经是带后缀的命名。后面还有没有其他字段改名,证据只覆盖这 4 行,判断不了。
- **exporter 从"被动暴露指标"转向"自检后主动退出"**:独立 health 监听加 hostengine 不可达超时加 MIG 布局变化检测,方向是让 K8s 探针能真实反映 DCGM 连接和 MIG 拓扑状态。证据只覆盖 config.yaml 和 health.go,没有读 `readiness.go` 的具体判据。
- **对 operator 生态是一次强耦合升级**:health 端口、探针路径、配置文件路径都改成由 chart 管理,gpu-operator 必须跟着改 manifest 才能升默认版本。下一期 gpu-operator 出现 `0700_daemonset.yaml` 探针或 health 端口改动时,就是适配落地的信号。

## kai-scheduler/KAI-Scheduler: bb9ea430 -> e7405f1b
- 比较: bb9ea4300569dc0ae9d75bc7e28958c96ff51254 -> e7405f1b | ahead=2 | files=8 | Release: v0.19.1
- https://github.com/kai-scheduler/KAI-Scheduler/compare/bb9ea4300569dc0ae9d75bc7e28958c96ff51254...e7405f1be6035688e3be18fed6d421adba34e3c7
- Release 核对:releases 列表里最大 semver 是 `v0.19.1`(2026-12-01),上期最大是 `v0.19.0`,只是补丁版,**不算跨档**。同日还有 backport `v0.16.19`。
- 两条 `.changes` fragment 都已回到 patch 核对,与代码一致。

### AI 总结重点(源码 diff 为据)
- **`getPodGroupPatch` 从 RFC 6902 JSON Patch(`gomodules.xyz/jsonpatch/v2.CreatePatch`)改为 RFC 7386 Merge Patch(`evanphx/json-patch/v5.CreateMergePatch`),`updatePodGroup` 的 patch 类型同步从 `types.JSONPatchType` 改为 `types.MergePatchType`。空 patch 的判断从 `len(patches)==0` 改为 `string(patch)=="{}"`。** 原来的问题是:JSON Patch 的 `remove`/`replace` 操作依赖服务端上对应路径存在。如果上一次 add 注解的更新还在 in-flight map 里、没写到服务端就被替换,下一轮 diff 会生成"删除该注解"的 op,服务端没有这个 key,就拒绝(422)并不断重新入队。Merge Patch 用 `null` 删除不存在的键是空操作,所以这类更新现在会直接生效。新单测正好复现这个"过期 add 被替换后再 remove"的序列,断言更新被消费、不再重新入队。
  <details><summary>代码依据 pkg/scheduler/cache/status_updater/default_status_updater.go / concurrency.go</summary>

  ```diff
  -	"gomodules.xyz/jsonpatch/v2"
  +	jsonpatch "github.com/evanphx/json-patch/v5"
  ...
  -	patches, err := jsonpatch.CreatePatch(origJSON, mutatedJSON)
  +	patch, err := jsonpatch.CreateMergePatch(origJSON, mutatedJSON)
  ...
  -	if len(patches) == 0 {
  +	if string(patch) == "{}" {
   		return nil, nil
   	}
  -	return json.Marshal(patches)
  +	return patch, nil
  ...
  -			ctx, podGroup.Name, types.JSONPatchType, updateData.patchData, metav1.PatchOptions{}, updateData.subResources...,
  +			ctx, podGroup.Name, types.MergePatchType, updateData.patchData, metav1.PatchOptions{}, updateData.subResources...,
  ```
  </details>
- **LWS `LeaderReady` 加分段的 leader 分组修复**:`LeaderReady` 下未调度的 leader,`calcLeaderReadyMinAvailable` 返回 1,原来会带着 `replicasSize=1` 进入 `buildSubGroups`,再进 `getSegmentationPolicy` 和 `getSegmentSize`。只要 LWS 配了 subGroupSize(≥2),就会命中 `segmentSize %d is greater than replicasSize %d` 报错,leader 的 PodGroup 建不出来,整组卡住。现在 `GetPodGroupMetadata` 先判断 `startupPolicy == LeaderReady && isUnscheduledLeader(pod)`,命中就走 `buildSubGroupsWithoutSegmentation(leaderSubGroupSize=1, pod)`,只生成一个 leader 子组。leader 调度后再按完整 groupSize 分段。抽出来的 `isUnscheduledLeader` 也替换了 `calcLeaderReadyMinAvailable` 里的内联判断(从 `workerIndex=="0"` 改为 `isLeaderPod`)。
  <details><summary>代码依据 pkg/podgrouper/podgrouper/plugins/leaderworkerset/lws_grouper.go</summary>

  ```diff
  -	subGroups, err := lwsg.buildSubGroups(lwsJob, pod, int(podGroupMetadata.MinAvailable))
  -	if err != nil {
  -		return nil, err
  +	if startupPolicy == startupPolicyLeaderReady && isUnscheduledLeader(pod) {
  +		// Only the leader is gated for scheduling, so there is nothing to segment yet.
  +		podGroupMetadata.SubGroups = buildSubGroupsWithoutSegmentation(leaderSubGroupSize, pod)
  +	} else {
  +		subGroups, err := lwsg.buildSubGroups(lwsJob, pod, int(podGroupMetadata.MinAvailable))
  ...
  -	workerIndex, hasWorkerIndex := pod.Labels[lwsWorkerIndexLabel]
  -	isLeader := hasWorkerIndex && workerIndex == "0"
  -	isScheduled := pod.Spec.NodeName != ""
  -
  -	if isLeader && !isScheduled {
  +	if isUnscheduledLeader(pod) {
  +func isUnscheduledLeader(pod *v1.Pod) bool {
  +	return isLeaderPod(pod) && pod.Spec.NodeName == ""
  +}
  ```
  </details>

### 后续发展方向 [AI]
- **status updater 在为高并发、最终一致做加固**:继上期探针、metrics 端口之后,这期处理的是"在途更新被覆盖"的竞态,换 Merge Patch 是用幂等性换掉 JSON Patch 的前置条件语义。代价是 Merge Patch 对数组整体替换。本期 patch 只涉及注解(map),没看到 status conditions 这类数组字段的处理,证据边界到此。
- **LWS 是 KAI 在推理多机(leader+worker、PD 分离)场景的重点**:LeaderReady 加 subGroupSize 加分段拓扑约束组合到一起时,边界条件还在陆续暴露。本期只修了 leader 首次调度这一态,没看到 worker 侧或 leader 重调度时的分段变化。

## 本期无实质改动(折叠)
- NVIDIA/nvidia-container-toolkit:8abf9478 无新提交
- NVIDIA/gpu-driver-container:24e26a1a 无新提交
- NVIDIA/k8s-device-plugin:c22b0c89 无新提交
- kubernetes-sigs/dra-driver-nvidia-gpu:5da6f625 无新提交
- NVIDIA/DCGM:9fae2867 无新提交
- NVIDIA/mig-parted:6cf77a2b -> 7a204e83,仅 k8sio 依赖 bump(#604)和 renovate action 升到 47.0.0(#606),全量标题和文件已核对(go.mod/vendor/workflow),没有内容改动

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=a3a7be2b64dd1cfb9665475d25a8dc6fc9ee9091 branch=main release=v26.7.3 scanned=2026-12-02 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=5da6f62540fe3f807ba7023cc5b0690451072b3d branch=main release=v0.5.1 scanned=2026-12-02 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=24e26a1ab32df265a298e95a4ec9116789d0b140 branch=main release=— scanned=2026-12-02 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=8abf947869fd1f97019c267e9f02397c3ce4dc97 branch=main release=v1.20.2 scanned=2026-12-02 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=7a204e8386e96001179e614fbafbe3cb2aaae0c9 branch=main release=v0.15.2 scanned=2026-12-02 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=e7405f1be6035688e3be18fed6d421adba34e3c7 branch=main release=v0.19.1 scanned=2026-12-02 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=9fae2867e6e5264fa0fca22a07dc898d591baa21 branch=master release=— scanned=2026-12-02 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-02 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c22b0c894ebfdb779b6285ee980377032f28de3c branch=main release=v0.20.2 scanned=2026-12-02 -->
