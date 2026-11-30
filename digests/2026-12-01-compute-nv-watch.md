# NVIDIA 算力栈 diff 雷达 2026-12-01

## 摘要
- **NVIDIA 官方 8 仓连续第四期零提交**(gpu-operator / container-toolkit / driver-container / k8s-device-plugin / dra-driver-nvidia-gpu / dcgm-exporter / DCGM / mig-parted),HEAD 仍停在 11-24~11-25,看起来是感恩节后的持续冻结期;本期全部增量仍只来自 KAI-Scheduler(5 个提交)。
- **KAI 给 StatefulSet 补上了真正的 gang 语义**:新增独立 package `plugins/statefulset`,PodGroup 的 `MinAvailable` 从硬编码 1 改为读 `kai.scheduler/batch-min-member`,并针对 `OrderedReady` 启动策略按 `status.replicas` 逐步放大门限,避免"等不到的 gang"自锁。
- **KAI 的 e2e 从"假 GPU Operator"切到真 GPU Operator + nvml-mock(Mokka)**:新环境装 gpu-operator v26.7.3(driver/toolkit 关、device-plugin/GFD/dcgm-exporter/CDI 开)+ NFD topology-updater,NUMA 套件整体迁走并从原 e2e 矩阵里用 `!numa` 摘除。这是上游第一次把 KAI 的调度正确性压在真实 device-plugin/CDI/NodeResourceTopology 链路上。

## 当日重要改变
- kai-scheduler/KAI-Scheduler [新能力] 新增顶层子 package `pkg/podgrouper/podgrouper/plugins/statefulset`(78 行新文件),StatefulSet 从走通用 `defaultGrouper` 改为专用 grouper,首次支持按注解设定 gang 门限。证据:`pkg/podgrouper/podgrouper/plugins/statefulset/statefulset_grouper.go`、`pkg/podgrouper/podgrouper/hub/hub.go` https://github.com/kai-scheduler/KAI-Scheduler/pull/2797
- kai-scheduler/KAI-Scheduler [弃用/移除] chart 删除已有 value `admission.cdi`(`deployments/kai-scheduler/values.yaml` -1 行)。该键此前没有任何模板读取,`--set admission.cdi=true` 是静默空操作;CDI 只认 `binder.cdiEnabled`。**但本次合入与 PR 描述不符**:PR 说会"render 时 fail"并"在 values.yaml 里以注释形式记录 binder.cdiEnabled",diff 里两者都没有(见下文核对),所以升级后老的 `--set admission.cdi=true` 仍然静默通过。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2502

## kubernetes-sigs 与 NVIDIA 官方仓
本期零提交,见文末"本期无实质改动"。

## kai-scheduler/KAI-Scheduler: 1233347b -> bb9ea430
- 比较: 1233347b794327116a38e8846e8040dc8f3fc507 -> bb9ea430 | ahead=5 | files=24 | Release: v0.18.9
- https://github.com/kai-scheduler/KAI-Scheduler/compare/1233347b794327116a38e8846e8040dc8f3fc507...bb9ea4300569dc0ae9d75bc7e28958c96ff51254
- Release 核对:helper 取到的 `v0.18.9`(2026-11-23)是 0.18.x 维护分支的 backport;全量 releases 列表里最大 semver 仍是 `v0.19.0`(2026-11-11),**未跨档**。

### AI 总结重点(源码 diff 为据)

- **新增 `StatefulSetGrouper`,把 StatefulSet 的 PodGroup `MinAvailable` 从常量 1 改为"注解值,且 OrderedReady 下被 `status.replicas` 夹住"。** `DefaultGrouper.GetPodGroupMetadata` 对所有 kind 都写死 `MinAvailable: 1`,所以 StatefulSet 以前根本没有 gang —— 副本能调度几个算几个。新 grouper 先继承 default 的 metadata,再用 `minmember.FromAnnotations(topOwner, "StatefulSet", 1)` 读 `kai.scheduler/batch-min-member`(常量 `constants.MinMemberOverrideKey`,值 `kai.scheduler/batch-min-member`)覆盖之;关键是第二段:`podManagementPolicy != Parallel`(即默认的 `OrderedReady`)时,`MinAvailable = min(desired, max(status.replicas, 1))`。因为 OrderedReady 下 StatefulSet 控制器要等前一个 Pod ready 才创建下一个,若直接把门限设成 N,集群里永远凑不出 N 个 Pod,gang 会永久挂起;夹住后门限随控制器实际吐出的 Pod 数逐步抬到 N。另有一条告警路径:注解显式存在且 `desiredMinMember > spec.replicas` 时打 "pods will not be scheduled until it is scaled up"。

  <details><summary>代码依据 pkg/podgrouper/podgrouper/plugins/statefulset/statefulset_grouper.go</summary>

  ```diff
  +	desiredMinMember, err := minmember.FromAnnotations(topOwner, "StatefulSet", defaultMinMember)
  +	specReplicas, found, err := unstructured.NestedInt64(topOwner.Object, "spec", "replicas")
  +	if _, annotated := topOwner.GetAnnotations()[constants.MinMemberOverrideKey]; annotated && found &&
  +		int64(desiredMinMember) > specReplicas {
  +		logger.Info("Warning: min-member annotation is higher than the StatefulSet replicas, pods will not be scheduled until it is scaled up", ...)
  +	}
  +	metadata.MinAvailable = desiredMinMember
  +
  +	// OrderedReady creates a pod only after the previous one is ready, so the gang is bounded by the pods the
  +	// controller reports in status.replicas. The default policy is OrderedReady.
  +	if policy, _, _ := unstructured.NestedString(topOwner.Object, "spec", specPodManagementPolicy); policy != policyParallel {
  +		statusReplicas, _, err := unstructured.NestedInt64(topOwner.Object, "status", "replicas")
  +		metadata.MinAvailable = min(desiredMinMember, int32(max(statusReplicas, defaultMinMember)))
  +	}
  ```
  </details>

  <details><summary>代码依据 pkg/podgrouper/podgrouper/hub/hub.go(注册点替换)</summary>

  ```diff
   		{
   			Group:   "apps",
   			Version: "v1",
   			Kind:    "StatefulSet",
  -		}: defaultGrouper,
  +		}: statefulset.NewStatefulSetGrouper(defaultGrouper),
  ```
  </details>

- **scheduler 的 metrics 监听口与 HA EndpointSlice 从 Service `port` 改为优先取 `targetPort`,且 `targetPort` 缺失时由"解空指针 panic"改为显式报错。** 新 helper `schedulerServiceMetricsTargetPort()` 的优先级是 `TargetPort` → `Port` → `(0,false)`。`buildArgsList` 原先无条件 `*...SchedulerService.Port` 拼 `--listen-address`;`endpointSliceForShard` 原先直接 `int32(*schedulerConfig.SchedulerService.Port)` 解引用,现在 `!ok` 就返回 `scheduler metrics target port is not configured`。配套 chart 在 `_helpers.tpl` 里把 `schedulerService.targetPort` 也从 `scheduler.ports.metricsPort` 渲染出来(此前只渲染 `port`)。影响面:凡是把 Service `port` 和容器实际监听口设成不同值(典型是 Service 80 → 容器 8080)的部署,此前 scheduler 会去监听 Service 的 port,导致 EndpointSlice 指向的口没人听、Prometheus 抓不到、HA leader 探测失效。

  <details><summary>代码依据 pkg/operator/operands/scheduler/resources_for_shard.go</summary>

  ```diff
  +// schedulerServiceMetricsTargetPort returns the container TCP port for scheduler HTTP
  +// metrics from SchedulerService, preferring targetPort over port.
  +func schedulerServiceMetricsTargetPort(schedulerConfig *kaiv1scheduler.Scheduler) (int32, bool) {
  +	if schedulerConfig == nil || schedulerConfig.SchedulerService == nil { return 0, false }
  +	svc := schedulerConfig.SchedulerService
  +	if svc.TargetPort != nil { return int32(*svc.TargetPort), true }
  +	if svc.Port != nil { return int32(*svc.Port), true }
  +	return 0, false
  +}
  @@ buildArgsList
  -	if kaiConfig.Spec.Scheduler.SchedulerService.Port != nil {
  -		portNumberString := strconv.Itoa(*kaiConfig.Spec.Scheduler.SchedulerService.Port)
  -		args = append(args, fmt.Sprintf("--%s=:%s", "listen-address", portNumberString))
  +	if metricsPort, ok := schedulerServiceMetricsTargetPort(kaiConfig.Spec.Scheduler); ok {
  +		args = append(args, fmt.Sprintf("--%s=:%d", "listen-address", metricsPort))
   	}
  @@ endpointSliceForShard
  -	port := int32(*schedulerConfig.SchedulerService.Port)
  +	metricsPort, ok := schedulerServiceMetricsTargetPort(schedulerConfig)
  +	if !ok {
  +		return nil, fmt.Errorf("scheduler metrics target port is not configured")
  +	}
  ```
  </details>

  <details><summary>代码依据 deployments/kai-scheduler/templates/_helpers.tpl</summary>

  ```diff
       {{- if and .Values.scheduler.ports .Values.scheduler.ports.metricsPort }}
       schedulerService:
         port: {{ .Values.scheduler.ports.metricsPort }}
  +      targetPort: {{ .Values.scheduler.ports.metricsPort }}
       {{- end }}
  ```
  </details>

- **operator 的存活/就绪探针与 `probe` 容器端口从硬编码 8081 改为从 `operator.probeBindAddress` 解析,解析方式是"按最后一个冒号切"。** 模板新增 `$probePort := .Values.operator.probeBindAddress | default ":8081" | splitList ":" | last`,`containerPort`、`livenessProbe.httpGet.port`、`readinessProbe.httpGet.port` 三处同时改用它。此前只要改了 `probeBindAddress`(operator 进程的 `--health-probe-bind-address` 已按该值生效),探针仍打 8081,kubelet 探测直接失败、Pod 反复重启。新增的 `tests/operator_probe_test.yaml` 覆盖了 `:18081`、`0.0.0.0:18081`、`[::]:18081` 三种写法,IPv6 场景靠"取最后一段"而非"取第二段"才正确。

  <details><summary>代码依据 deployments/kai-scheduler/templates/services/operator.yaml</summary>

  ```diff
  +        {{- /* The port follows the last ":", e.g. ":8081", "0.0.0.0:8081" or "[::]:8081". */}}
  +        {{- $probePort := .Values.operator.probeBindAddress | default ":8081" | splitList ":" | last }}
           ports:
           - containerPort: 8080
             name: metrics
  -        - containerPort: 8081
  +        - containerPort: {{ $probePort }}
             name: probe
           livenessProbe:
             httpGet:
               path: /healthz
  -            port: 8081
  +            port: {{ $probePort }}
  ```
  </details>

- **chart 清掉了死键 `admission.cdi`;但"render 时拒绝"没有落地,与 PR 描述不一致。** diff 里 `values.yaml` 只有一行删除,templates 下没有新增任何 `fail` 调用,`binder.cdiEnabled` 也没有以注释形式写进 `values.yaml`(已核对 HEAD `bb9ea430` 的 `values.yaml`:全文不再出现任何 `cdi` 字样;code search 里 `admission.cdi` 只剩 changelog fragment 一处命中)。chart 没有 `values.schema.json`,因此 Helm 不会拒绝未知键 —— 结论是:**`--set admission.cdi=true` 从"静默空操作"变成"静默未知键",用户侧行为没有变化**。CDI 的真实开关仍是 `binder.cdiEnabled`,且靠 `hasKey` 门控(`_helpers.tpl` L205),不设就留给 operator 从 GPU Operator 的 `ClusterPolicy` 自动探测 —— 这一点由新增的 `tests/cdi_enabled_test.yaml` 固化(默认断言 `notExists spec.binder.cdiEnabled`)。

  <details><summary>代码依据 deployments/kai-scheduler/values.yaml + tests/cdi_enabled_test.yaml</summary>

  ```diff
   admission:
       webhookPort: 9443
       metricsPort: 8080
       probePort: 8081
  -  cdi: false
  ```

  ```yaml
  # 新增 tests/cdi_enabled_test.yaml:把"不设则不渲染"固化为契约
  - it: omits spec.binder.cdiEnabled by default so the operator can auto-detect
    asserts:
      - notExists:
          path: spec.binder.cdiEnabled
  ```
  </details>

- **e2e 基座换血:新增 Mokka 环境,用 nvml-mock 造合成 GPU,再装真实的 GPU Operator v26.7.3。** `hack/e2e/mokka/install.sh` 以 `oci://ghcr.io/nvidia/k8s-test-infra/chart/nvml-mock` 0.8.0 为三种 topologyManagerPolicy(`single-numa-node` / `restricted` / `best-effort`)各装一套 node agent(`gpu.profile=a100`、`gpu.count=8`、NRI 插件开、cpu/memoryManagerPolicy=static),随后 `helm repo add nvidia` 装 gpu-operator v26.7.3。`hack/e2e/mokka/gpu-operator.yaml` 的取舍很明确:`driver.enabled=false`、`toolkit.enabled=false`(userspace 驱动与 runtime 由 Mokka 提供)、`devicePlugin`/`gfd`/`dcgmExporter` 开、`dcgm`/`nodeStatusExporter`/`migManager` 关、`mig.strategy=none`、`cdi.enabled=true` 且 `cdi.default=true`,validator 侧 `WITH_WORKLOAD=false`(合成 GPU 不跑 CUDA kernel)、`DISABLE_DEV_CHAR_SYMLINK_CREATION=true`。NFD `topologyUpdater` 打开并建 CRD,断言逐节点等到 `noderesourcetopology/<node>` 的 `node-0`/`node-1` 两个 zone 各报 `nvidia.com/gpu` capacity=4 —— 即验证 8 卡按 NUMA 对半分的拓扑确实透出来了。KAI 自身用 `scheduler.plugins.numa.enabled=true`、`binder.runtimeClassName=nvidia`、`global.gpuSharing=true`、`gpuSharingMode=NonMemoryEnforced` 安装。

  <details><summary>代码依据 hack/e2e/mokka/gpu-operator.yaml + install.sh</summary>

  ```yaml
  driver:
    enabled: false
  toolkit:
    enabled: false
  devicePlugin:
    enabled: true
  gfd:
    enabled: true
    env:
      - name: GFD_MACHINE_TYPE_FILE
        value: /etc/nvml-mock/machine-type
  cdi:
    enabled: true
    default: true
  validator:
    cuda:
      env:
        # Synthetic GPUs do not execute CUDA kernels.
        - name: WITH_WORKLOAD
          value: "false"
  node-feature-discovery:
    topologyUpdater:
      enable: true
      createCRDs: true
  ```

  ```bash
  for policy in single-numa-node restricted best-effort; do
    helm upgrade --install "mokka-$policy" "$chart" --version 0.8.0 \
      --set gpu.profile=a100 --set gpu.count=8 \
      --set nri.enabled=true --set nodeAgent.numa.cpuManagerPolicy=static \
      --set "nodeAgent.numa.topologyManagerPolicy=$policy" ...
  done
  helm upgrade --install gpu-operator nvidia/gpu-operator --version v26.7.3 \
    -f hack/e2e/mokka/gpu-operator.yaml
  kubectl wait --for="jsonpath={.status.allocatable.nvidia\.com/gpu}=8" nodes -l mokka.nvidia.com/e2e-gpu=true
  ```
  </details>

- **NUMA 套件被整体迁出旧 e2e 矩阵,只在 Mokka 上跑。** `on-release.yaml` 的 ginkgo label-filter 从 `'!autoscale && !scale && !upgrade && !gitops'` 加到 `&& !numa`;`hack/e2ebuckets/main.go` 的 `defaultDedicated` 加入 `test/e2e/suites/numa`;`on-pr.yaml` 与 `on-release.yaml` 各新增 `e2e-mokka` job,PR 门禁的汇总与 `cleanup-images-cache` 的 `needs` 都把它纳入。`setup-e2e-cluster` action 新增 `feature_config: mokka` 分支:走固定的 `hack/e2e/mokka/kind.yaml`(1 control-plane + 4 个按 numa-policy 打标的 GPU worker + 1 个 e2e-cpu worker,containerd 开 NRI)而不是生成 kind 配置,并跳过原来的 "Deploy fake gpu operator"。还有一个运维细节:`place-addons.sh` 把集群里**所有** Deployment 都 patch 上 `nodeSelector: mokka.nvidia.com/e2e-cpu=true`,把控制面组件从 GPU 节点上赶走。

  <details><summary>代码依据 .github/workflows/on-release.yaml + hack/e2ebuckets/main.go + .github/actions/setup-e2e-cluster/action.yaml</summary>

  ```diff
  -          go tool ginkgo ... --label-filter '!autoscale && !scale && !upgrade && !gitops' ...
  +          go tool ginkgo ... --label-filter '!autoscale && !scale && !upgrade && !gitops && !numa' ...
  ```

  ```diff
  -	defaultDedicated = "test/e2e/suites/gitops,test/e2e/suites/upgrade"
  +	defaultDedicated = "test/e2e/suites/gitops,test/e2e/suites/numa,test/e2e/suites/upgrade"
  ```

  ```diff
       - name: Generate kind config
  +      if: inputs.feature_config != 'mokka'
  @@
  -        config: /tmp/kind-config.yaml
  +        config: ${{ inputs.feature_config == 'mokka' && 'hack/e2e/mokka/kind.yaml' || '/tmp/kind-config.yaml' }}
  @@
  +    - name: Deploy Mokka and GPU Operator
  +      if: inputs.feature_config == 'mokka'
  +      run: hack/e2e/mokka/install.sh
  +
       - name: Deploy fake gpu operator
  +      if: inputs.feature_config != 'mokka'
  ```
  </details>

### 后续发展方向 [AI]
- **KAI 的 gang 语义正在按 workload 控制器的"创建节律"分型,而不是统一按 replicas 算。** 依据是 `statefulset_grouper.go` 里 `podManagementPolicy != Parallel` 那一段:它承认"期望 gang 大小"与"控制器此刻愿意创建的 Pod 数"是两个量,并选择用后者夹前者。对我们产品的启示:自家队列/gang 实现若只读 `spec.replicas` 或 `spec.parallelism` 当 minMember,在 OrderedReady StatefulSet(以及任何串行创建的控制器,例如部分 Operator 托管的有状态推理服务)上会直接把作业锁死 —— 这是个不报错、只是"永远 Pending"的故障形态,排障成本很高。建议对照检查并补上"按 status 实际 Pod 数夹门限 + 注解高于 replicas 时打警告"这两条。证据边界:只覆盖 StatefulSet grouper,未逐个核对 Deployment/Job/其他 plugin 是否也要同样处理。
- **KAI 开始把"与 NVIDIA 官方栈的集成"纳入门禁,而不是只用 fake GPU operator 自测。** 依据是 `hack/e2e/mokka/*` 与两条 workflow 的 `e2e-mokka` job:CI 里跑的是真实 device-plugin + GFD + dcgm-exporter + CDI(default=true)+ NFD NodeResourceTopology,只把 driver/toolkit 换成 mock。这意味着后续 KAI 的 NUMA / GPU 拓扑感知调度会直接以 `noderesourcetopology` 的 zone 级 `nvidia.com/gpu` capacity 为输入契约,而不是自家 fake 节点标签。对我们产品的启示:如果自家调度器也做拓扑感知,NFD topology-updater 的 NRT 对象(而非自定义 CRD)值得当作事实标准的输入;同时注意 `cdi.default=true` + `binder.runtimeClassName=nvidia` 这组合,说明 KAI 把 CDI 当默认注入路径而非可选项。证据边界:只看到 CI 配置与安装脚本,`test/e2e/suites/numa` 下的断言代码本期未改动、也不在 diff 内,实际覆盖了哪些拓扑决策无法从本期 diff 判断。
- **chart 侧连续三期在修"配置项与实际生效路径脱节"(#2718 securityContext、#2502 admission.cdi、#2759 targetPort、#2824 probeBindAddress),且新增了 helm-unittest 契约测试来兜。** 依据是本期三个新 `deployments/kai-scheduler/tests/*.yaml` 以及 `.changes/unreleased/` 四个 fragment。可以预期 chart 的"值 → Config CR → 容器 flag"这条链还会被继续收口(例如补 `values.schema.json` 来真正拒绝死键)。证据边界:#2502 声称的 render-time `fail` 本期并未进入代码,这是从 diff 与 HEAD 文件双向核对出来的,不是推测。

## 本期无实质改动(折叠)

<details><summary>8 仓零提交(HEAD 与上期完全一致,helper 判定"无新提交")</summary>

| repo | 分支 | HEAD | Release | 说明 |
|---|---|---|---|---|
| `NVIDIA/gpu-operator` | main | 877c9860 | v26.7.3 | 自 11-25 冻结 |
| `NVIDIA/nvidia-container-toolkit` | main | 8abf9478 | v1.20.2 | 自 11-24 冻结 |
| `NVIDIA/gpu-driver-container` | main | 24e26a1a | — | 自 11-24 冻结 |
| `NVIDIA/k8s-device-plugin` | main | c22b0c89 | v0.20.2 | 自 11-25 冻结 |
| `kubernetes-sigs/dra-driver-nvidia-gpu` | main | 5da6f625 | v0.5.1 | 自 11-24 冻结 |
| `NVIDIA/dcgm-exporter` | main | 4e663a52 | 4.9.0 | 自 11-06 冻结 |
| `NVIDIA/DCGM` | master | 9fae2867 | — | 自 10-21 冻结 |
| `NVIDIA/mig-parted` | main | 6cf77a2b | v0.15.2 | 自 11-24 冻结 |

本期 NVIDIA 特有关注点均未命中:`api/nvidia/v1/clusterpolicy_types.go` 无改动、driver 预编译/OS 矩阵无改动、time-slicing/MPS→DRA 无迁移信号、dcgm 指标语义无变化。

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=877c98604aa7e9d88bf5b805307172acdf73548e branch=main release=v26.7.3 scanned=2026-12-01 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=8abf947869fd1f97019c267e9f02397c3ce4dc97 branch=main release=v1.20.2 scanned=2026-12-01 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=24e26a1ab32df265a298e95a4ec9116789d0b140 branch=main release=— scanned=2026-12-01 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c22b0c894ebfdb779b6285ee980377032f28de3c branch=main release=v0.20.2 scanned=2026-12-01 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=5da6f62540fe3f807ba7023cc5b0690451072b3d branch=main release=v0.5.1 scanned=2026-12-01 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=4e663a526c4624ad0e18ad816f09b7be2c5348a7 branch=main release=4.9.0 scanned=2026-12-01 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=9fae2867e6e5264fa0fca22a07dc898d591baa21 branch=master release=— scanned=2026-12-01 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=6cf77a2b52a528d2bac5468b7a33abb7bf45ac68 branch=main release=v0.15.2 scanned=2026-12-01 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=bb9ea4300569dc0ae9d75bc7e28958c96ff51254 branch=main release=v0.18.9 scanned=2026-12-01 -->
