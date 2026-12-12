# HAMi diff 雷达 2026-12-13

## 摘要
- HAMi 主仓合了 3 个修复,都在收紧调度器的正确性和权限边界。第一,scheduler ClusterRole 去掉集群级 configmaps 的 get/list/watch/patch 权限,改成在 kube-system 绑定内置 Role `extension-apiserver-authentication-reader`,最小权限化。第二,正在删除的 Pod 改了 activeDeadlineSeconds 后会刷新配额 scope,修复 Terminating 范围配额漏算、可能超配 GPU 的问题。第三,NVIDIA device plugin 不再只信本地缓存,节点上的注册注解被删或被覆盖时会重新写回。
- volcano-vgpu-device-plugin 的 Kubernetes API 客户端 QPS/Burst 可以配置了:新增 flag、环境变量和 Helm 值 `kubeAPI.qps/burst`,默认 5/10,非法值回落默认。另有 Go 1.27.5、ubuntu 基础镜像、go-nvml 0.13.5 的升级。
- HAMi 的 libvgpu 子模块推到 HAMi-core HEAD b13e30a8,但区间内只有 graph 显存测试和 OWNERS 的改动,hook 内核行为不变。Dockerfile 仍只拷 `libvgpu.so`,Vulkan 软切分还没打包。HAMi-core、ascend-device-plugin、HAMi-WebUI 无新提交。

## 当日重要改变
- Project-HAMi/HAMi [行为变更/权限收窄] scheduler ClusterRole 删除 `configmaps` 资源,改为 `scheduler.kubeScheduler.enabled=true` 时在 kube-system 新建 RoleBinding,绑定 `extension-apiserver-authentication-reader`。严格信号表本期**未命中**:标题没有 deprecate/remove/drop,也没有改 API/CRD/proposal 路径。这里沿用 2026-12-01 期 `[行为变更]` 的口径列出,原因是它影响 RBAC 审计和安装权限:chart 现在要往 kube-system 写对象。证据:`charts/hami/templates/scheduler/clusterrole.yaml`、`charts/hami/templates/scheduler/rolebinding.yaml` — https://github.com/Project-HAMi/HAMi/pull/3704
- 其余未命中信号:Release 没有变化(HAMi v2.11.1、volcano-vgpu 1.13.0、ascend-device-plugin 0.2.2、WebUI v1.3.0),没有新 package。

## Project-HAMi/HAMi: 7f889fae -> fcebce91
- 比较: 7f889fae07106f58df6f35a175d9d8f9d73bc8c6 -> fcebce91 | ahead=7 | files=10 | Release: v2.11.1
- https://github.com/Project-HAMi/HAMi/compare/7f889fae07106f58df6f35a175d9d8f9d73bc8c6...fcebce91c6fbf45ed4ecd0bfcc125cdcd1fe610f
- 7 个提交里有 4 个是 bump(libvgpu、gomega、go-safecast、ginkgo),3 个是实质修复。

### AI 总结重点(源码 diff 为据)
- **scheduler RBAC 最小权限化**(#3704,https://github.com/Project-HAMi/HAMi/pull/3704)。
  - 改前:ClusterRole 第一条规则是 `resources: ["pods", "configmaps"]`,动词 `get/list/watch/patch`,等于给调度器 SA 全集群 ConfigMap 的读写权限。
  - 改后:只保留 `pods`。`rolebinding.yaml` 在 `{{- if .Values.scheduler.kubeScheduler.enabled }}` 下新增 `<scheduler>-authentication-reader` RoleBinding。它的 namespace 写死为 `kube-system`,roleRef 指向内置 Role `extension-apiserver-authentication-reader`,只满足 kube-scheduler 容器委托认证读 `extension-apiserver-authentication` 这一处。
  - 新增 helm-unittest `charts/hami/tests/scheduler_rbac_test.yaml`,断言三点:ClusterRole 不含 configmaps;RoleBinding 落在 kube-system;关掉 kubeScheduler 时不渲染这个 RoleBinding。
  - PR 描述称"没有 HAMi 二进制调用 ConfigMaps API"。本期只核了 RBAC diff,没有全仓 grep 验证这一点。
  <details><summary>代码依据 charts/hami/templates/scheduler/clusterrole.yaml / rolebinding.yaml</summary>

  ```diff
   rules:
     - apiGroups: [""]
  -    resources: ["pods", "configmaps"]
  +    resources: ["pods"]
       verbs: ["get", "list", "watch", "patch"]
  ```
  ```diff
  +{{- if .Values.scheduler.kubeScheduler.enabled }}
  +# kube-scheduler reads the kube-system/extension-apiserver-authentication
  +# ConfigMap for delegated authentication. Bind the built-in reader Role there
  +# instead of granting configmaps access cluster wide.
  +apiVersion: rbac.authorization.k8s.io/v1
  +kind: RoleBinding
  +metadata:
  +  name: {{ include "hami-vgpu.scheduler" . }}-authentication-reader
  +  namespace: kube-system
  +...
  +roleRef:
  +  apiGroup: rbac.authorization.k8s.io
  +  kind: Role
  +  name: extension-apiserver-authentication-reader
  +{{- end }}
  ```
  </details>

- **Terminating Pod 的配额 scope 刷新**(#3703,https://github.com/Project-HAMi/HAMi/pull/3703)。
  - `onAddPodLocked` 的"terminating 且已缓存"分支,以及 `onUpdatePod` 的 terminating 分支,在 `podManager.UpdatePod` 之后都新增了 `s.quotaManager.RefreshPodScopes(pod)`。
  - 改前的问题:正在删除的 Pod 后续被补上 `activeDeadlineSeconds` 时,缓存更新了,但它所属的配额 scope(`Terminating` / `NotTerminating`)不变。带 `Scopes: [Terminating]` 的 ResourceQuota(如 `limits.hami.io/gpumem`)因此漏算这个仍占卡的 Pod,新 Pod 可以超配。
  - 同时把 `s.allocLock.Lock()` 从 terminating 分支之后挪到 handler 开头。terminating 分支现在也在锁内,未缓存时改调 `onAddPodLocked`(不再走会重复加锁的 `onAddPod`)。
  - 测试 `TestTerminatingPodScopeChangeUpdatesQuota` 覆盖三种情况:add/update 两种事件路径、重复事件不重复计数、删除后释放配额。
  <details><summary>代码依据 pkg/scheduler/scheduler.go</summary>

  ```diff
   		if _, cached := s.podManager.GetPod(pod); cached {
   			klog.V(5).InfoS("Pod is terminating but holding locks, preserving cache", "pod", pod.Name)
   			s.podManager.UpdatePod(pod)
  +			s.quotaManager.RefreshPodScopes(pod)
   			return
  ...
  +	s.allocLock.Lock()
  +	defer s.allocLock.Unlock()
  +
   	if util.IsPodTerminating(newPod) {
  -		// Same as onAddPod: a resync update for a terminating pod that is
  -		// missing from the cache must be accounted, not dropped.
  +		// A deleting pod still holds its devices and may have changed scope.
   		if _, cached := s.podManager.GetPod(newPod); !cached {
  -			s.onAddPod(newPod)
  +			s.onAddPodLocked(newPod, assignedNodeName)
   			return
   		}
   		s.podManager.UpdatePod(newPod)
  +		s.quotaManager.RefreshPodScopes(newPod)
   		return
   	}
  -
  -	s.allocLock.Lock()
  -	defer s.allocLock.Unlock()
  ```
  </details>

- **NVIDIA 注册注解自愈**(#3702,https://github.com/Project-HAMi/HAMi/pull/3702)。
  - `NvidiaDevicePlugin.RegisterInAnnotation` 的跳过条件改了。改前只比本地 `plugin.deviceCache`,改后要求本地缓存**且**节点上的实际注解 `node.Annotations[nvidia.RegisterAnnos]` 都等于新编码值,才跳过 patch。
  - 效果:注解被人删掉,或被其他组件覆盖成过期内容时,下一轮注册会重新 patch。不会再出现"新起的调度器发现不了这台节点的 GPU"。`node` 在函数前段已经取到(上报 capacity 也用它),不新增 API 调用。
  - 测试覆盖 deleted/overwritten 两种情况各 patch 1 次,unchanged 情况 0 次。
  <details><summary>代码依据 pkg/device-plugin/nvidiadevice/nvinternal/plugin/register.go</summary>

  ```diff
  -	if encodeddevices == plugin.deviceCache {
  +	if encodeddevices == plugin.deviceCache && node.Annotations[nvidia.RegisterAnnos] == encodeddevices {
   		klog.V(3).Info("Device info unchanged, skipping annotation update")
   		return false, nil
   	}
  ```
  </details>

- **libvgpu 子模块 f0288c05 → b13e30a8**(#3710,https://github.com/Project-HAMi/HAMi/pull/3710)。
  - helper 把这个提交当 Bump 过滤掉了。按 compare 补查 HAMi-core `f0288c05...b13e30a8`:6 个提交、3 个文件,分别是 `test/test_graph_persistent_gpu.c`(+114/-10)、`test/CMakeLists.txt`、`OWNERS`,即 HAMi-core #467(Release graph 测试核算)和 #479(approver)。`src/` 没有改动,所以镜像里的 hook 行为不变。
  - HAMi `docker/Dockerfile`(fcebce91)仍只有 `COPY --from=nvbuild /libvgpu/build/libvgpu.so`,没有 `libvgpu_vk.so` / `implicit_layer`。
  - 补查链接:https://github.com/Project-HAMi/HAMi-core/compare/f0288c05339a5bbd568e534141688978a2b45c4f...b13e30a8b16ae51d48b6d203b07ee114367c193e
  <details><summary>代码依据 libvgpu</summary>

  ```diff
  -Subproject commit f0288c05339a5bbd568e534141688978a2b45c4f
  +Subproject commit b13e30a8b16ae51d48b6d203b07ee114367c193e
  ```
  </details>

- 跟踪项:本期 HAMi patch 里 `superpodid`/`rackid` 是 0 命中。ascend-device-plugin 在 2026-12-08 期开始写的超节点/机架 label,调度器仍然没有读取方。

### 后续发展方向 [AI]
- 调度器在补"软切分配额的长尾一致性"。12-09 #3651 和本期 #3703 都在修 quota 账本和 Pod 生命周期不同步的问题(这期是 Terminating scope),锁区间也在往"一次事件一个临界区"收拢。可以推断,HAMi 的 ResourceQuota(`limits.hami.io/gpumem` 等)正被当作多租户硬约束来打磨,不再只是尽力而为。
  - 证据边界:只看了 `scheduler.go` 的 hunk 和测试,没有展开 `RefreshPodScopes` 的实现(它不在本期 diff 里)。
- 部署面在做安全合规收口,方向是最小权限。#3704 去掉集群级 configmaps 权限;volcano 插件把 API 客户端限流交给用户配置(见下节)。这对企业级多租户集群的 RBAC 审计和 apiserver 保护是加分项。
  - 证据边界:只看了 chart 和 client 构造的 diff,没有核实其他组件(device-plugin、monitor)的 ClusterRole 是否同样收紧。
- 本期没有 DRA 原生路径相关的改动,以上全部属于 HAMi 软切分(extender + hook)路径。

## Project-HAMi/volcano-vgpu-device-plugin: c0032095 -> 329d42cf
- 比较: c00320958a805fb7eb19d0778645834bde31de40 -> 329d42cf | ahead=8 | files=9 | Release: volcano-vgpu-device-plugin-1.13.0
- https://github.com/Project-HAMi/volcano-vgpu-device-plugin/compare/c00320958a805fb7eb19d0778645834bde31de40...329d42cfa8b118f5a0560a0e56152ef1a423fc19

### AI 总结重点(源码 diff 为据)
- **Kubernetes API 客户端限流可配置**(#293,https://github.com/Project-HAMi/volcano-vgpu-device-plugin/commit/22a5d324ef)。
  - `pkg/util/client` 新增 `NewClientWithConfig(pluginflags.KubeClientConfig)`。QPS 是 NaN、Inf 或 ≤0 时回落 `rest.DefaultQPS`,Burst ≤0 时回落 `rest.DefaultBurst`,都会打 warning。kubeconfig 为空时先试 `~/.kube/config`,失败再退回 in-cluster。
  - `cmd/vgpu/main.go`:`options` 新增 `kubeClientConfig` 字段,把已有的 `pkg/flags` 包里 `KubeClientConfig.Flags()` 追加到 CLI(`--kubeconfig`/`--kube-api-qps`/`--kube-api-burst`,对应环境变量 `KUBE_API_QPS`/`KUBE_API_BURST`)。`start()` 里先构造客户端再 `utilclient.SetClient`,整个进程共用一个限流器。构造失败时插件直接启动失败。
  - Helm:`values.yaml` 新增 `kubeAPI.qps: 5`、`kubeAPI.burst: 10`。daemonset 模板用 `$kubeAPI := .Values.kubeAPI | default dict` 兜底,兼容 `--reuse-values` 升级时旧 values 里没有这个键的情况,再注入两个环境变量。
  <details><summary>代码依据 pkg/util/client/client.go</summary>

  ```diff
  +// NewClientWithConfig connects using explicitly provided Kubernetes client settings.
  +func NewClientWithConfig(clientConfig pluginflags.KubeClientConfig) (kubernetes.Interface, error) {
  +	qps := float32(clientConfig.KubeAPIQPS)
  +	if math.IsNaN(float64(qps)) || math.IsInf(float64(qps), 0) || qps <= 0 {
  +		klog.Warningf("Invalid Kubernetes API QPS %v; falling back to default %v", clientConfig.KubeAPIQPS, rest.DefaultQPS)
  +		clientConfig.KubeAPIQPS = float64(rest.DefaultQPS)
  +	}
  +	if clientConfig.KubeAPIBurst <= 0 {
  +		...
  +		clientConfig.KubeAPIBurst = rest.DefaultBurst
  +	}
  ```
  </details>
  <details><summary>代码依据 cmd/vgpu/main.go / daemonset.yaml</summary>

  ```diff
  +	c.Flags = append(c.Flags, o.kubeClientConfig.Flags()...)
  ...
  +	kubeClient, err := utilclient.NewClientWithConfig(o.kubeClientConfig)
  +	if err != nil {
  +		return fmt.Errorf("failed to initialize Kubernetes client: %w", err)
  +	}
  +	utilclient.SetClient(kubeClient)
  ```
  ```diff
  +{{- $kubeAPI := .Values.kubeAPI | default dict }}
  ...
  +        - name: KUBE_API_QPS
  +          value: {{ get $kubeAPI "qps" | default 5 | toString | quote }}
  +        - name: KUBE_API_BURST
  +          value: {{ get $kubeAPI "burst" | default 10 | int | quote }}
  ```
  </details>
- 构建:`docker/Dockerfile` 的 Go 从 1.27.4 升到 1.27.5,ubuntu:26.04 digest 换新(#302、#304)。go-nvml 0.13.4-1 → 0.13.5-0(#303,只改 go.mod/go.sum)。

### 后续发展方向 [AI]
- HAMi × Volcano 这条集成路径在补大规模集群下的运维参数。默认 5/10 和 client-go 默认值一致,行为不变;新的是大集群可以调高,避免注解 patch 被客户端限流卡住,也可以调低来保护 apiserver。
  - 证据边界:只看了 client 构造和 chart。哪些调用路径(注册注解、Pod 分配读写)最受限流影响,本期 diff 没有体现。

## 本期无实质改动

<details><summary>展开</summary>

- Project-HAMi/HAMi-core:b13e30a8,无新提交
- Project-HAMi/ascend-device-plugin:11b04448,无新提交
- Project-HAMi/HAMi-WebUI:a2600cb5,无新提交

</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=Project-HAMi/HAMi sha=fcebce91c6fbf45ed4ecd0bfcc125cdcd1fe610f branch=master release=v2.11.1 scanned=2026-12-13 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-core sha=b13e30a8b16ae51d48b6d203b07ee114367c193e branch=main release=— scanned=2026-12-13 -->
<!-- ANCHOR repo=Project-HAMi/volcano-vgpu-device-plugin sha=329d42cfa8b118f5a0560a0e56152ef1a423fc19 branch=main release=volcano-vgpu-device-plugin-1.13.0 scanned=2026-12-13 -->
<!-- ANCHOR repo=Project-HAMi/ascend-device-plugin sha=11b044485a76fce3fa86f2ed17f5efd7e62c6d09 branch=main release=ascend-device-plugin-0.2.2 scanned=2026-12-13 -->
<!-- ANCHOR repo=Project-HAMi/HAMi-WebUI sha=a2600cb54b90b805b06d503e42150618480e4d73 branch=main release=v1.3.0 scanned=2026-12-13 -->
