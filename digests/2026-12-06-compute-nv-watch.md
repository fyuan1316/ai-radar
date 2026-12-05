# NVIDIA 算力栈 diff 雷达 2026-12-06

## 摘要
- **gpu-operator 部署 DRA driver 时，给 `gpu.nvidia.com` DeviceClass 加了 `extendedResourceName: nvidia.com/gpu`**:只在集群 DeviceClass API 是 `resource.k8s.io/v1` 时渲染,v1beta1/v1beta2 不加;`mig.nvidia.com`、vfio、compute-domain 三个 DeviceClass 不映射。作用是让 Pod 里原有的 `resources.limits: nvidia.com/gpu` 写法可以由 DRA 满足，不必改成 ResourceClaim。但需要 kube 端开启 alpha 特性门 `DRAExtendedResource`(按 PR 描述,v1.34/v1.35 默认关闭)(#2859)。这是"device-plugin → DRA"迁移路径上的兼容层信号。
- dra-driver 只有一个测试修复:claim admission 压测把 fake watch 通道调大到 100000,避免 burst 时溢出(#1682);生产代码没有改动。gpu-operator 另一个 PR(#3313)是 e2e CI 改用 AWS IAM role。
- toolkit、gpu-driver-container、device-plugin、dcgm-exporter、DCGM、mig-parted、KAI 都没有新提交。没有任何仓改到 CRD(包括 `clusterpolicy_types.go`)。

## 当日重要改变
五类官方信号都没有命中:
- `[API/CRD变更]`:改动不在 `_types.go`/`config/crd`/`apis/`/`/crds/` 下,`api/nvidia/v1/clusterpolicy_types.go` 未改动。
- `[版本跨档]`:9 个仓的 Release 都和上期相同。KAI 的 releases 列表里最大 semver 仍是 v0.19.1。
- `[弃用/移除]`、`[架构方向]`、`[新能力]`:没有命中。

需要知道的行为变更(不属于官方信号，单独列出):
- NVIDIA/gpu-operator [行为变更·DRA 迁移] 在 resource.k8s.io/v1 集群上，operator 渲染的 `gpu.nvidia.com` DeviceClass 新增 `extendedResourceName: nvidia.com/gpu`。开启 `DRAExtendedResource` 后，申请 `nvidia.com/gpu` 的 Pod 可以落到 DRA 管理的整卡上;不开启时该字段不起作用。 https://github.com/NVIDIA/gpu-operator/pull/2859

## NVIDIA/gpu-operator: f90dc80d -> 62dec25c
- 比较: f90dc80d727395a7a51833b4a11e2fdac1205931 -> 62dec25c | ahead=4 | files=8 | Release: v26.7.3
- https://github.com/NVIDIA/gpu-operator/compare/f90dc80d727395a7a51833b4a11e2fdac1205931...62dec25cbffa2db8e1b321509f364c589a812a0b
- 全量提交标题已核对(compare API,4 个提交):#2859 https://github.com/NVIDIA/gpu-operator/pull/2859 (代码);#3313 https://github.com/NVIDIA/gpu-operator/pull/3313 (只改 CI)。#2859 的提交时间是 2026-09-04,12-05 才合入，搁置了约 3 个月。

### AI 总结重点(源码 diff 为据)
- **`manifests/state-dra-driver/0400_deviceclass-gpu.yaml` 按 API 版本条件渲染 `extendedResourceName`**:模板变量 `.DeviceClassAPIVersion` 等于 `resource.k8s.io/v1` 时，在 spec 里追加 `extendedResourceName: nvidia.com/gpu`;旧版 API 的 DeviceClass 没有这个字段，所以不渲染。原来的 CEL selector(`device.attributes['gpu.nvidia.com'].type == 'gpu'`)没变，映射只针对整卡。
  <details><summary>代码依据 manifests/state-dra-driver/0400_deviceclass-gpu.yaml</summary>

  ```diff
     selectors:
       - cel:
           expression: "device.driver == 'gpu.nvidia.com' && device.attributes['gpu.nvidia.com'].type == 'gpu'"
  +{{- if eq .DeviceClassAPIVersion "resource.k8s.io/v1" }}
  +  extendedResourceName: nvidia.com/gpu
  +{{- end }}
  ```
  </details>
- **新增测试 `TestDRADriverDeviceClassExtendedResourceName` 锁定了映射范围**:v1 下期望的映射表只有 `{"gpu.nvidia.com": "nvidia.com/gpu"}`(用例名写明 "maps nvidia.com/gpu to the full-GPU class only"),v1beta2/v1beta1 期望为空。用例遍历所有 DeviceClass 对象，所以如果 mig/vfio/compute-domain 的 class 误带这个字段，测试会失败。3 个 golden 文件(full-spec、gpus-only、passthrough-support)都在 `gpu.nvidia.com` 下加了同一行。
  <details><summary>代码依据 internal/state/dra_driver_test.go</summary>

  ```diff
  +		"v1 maps nvidia.com/gpu to the full-GPU class only": {
  +			version:  "v1",
  +			expected: map[string]string{"gpu.nvidia.com": "nvidia.com/gpu"},
  +		},
  +		"v1beta2 omits the mapping": {
  +			version:  "v1beta2",
  +			expected: map[string]string{},
  +		},
  ...
  +				extendedResourceName, found, err := unstructured.NestedString(o.Object, "spec", "extendedResourceName")
  ...
  +			require.Equal(t, tc.expected, extendedResourceNames)
  ```
  </details>
- **与上游对齐**:dra-driver-nvidia-gpu 在 HEAD 12fc5077 的 helm 模板 `deployments/helm/dra-driver-nvidia-gpu/templates/deviceclass-gpu.yaml` 里已经有同样的 `if eq $resourceApiVersion "resource.k8s.io/v1"` 条件块(已拉 raw 文件核对),上游 `demo/specs/extended-resources/` 下还有 gpu-full 和 mig-1g-12gb 两个示例。所以 operator 这一改是补上与独立 chart 的差异，不是新语义。注意上游 demo 里有 MIG 示例，但 operator 和上游 chart 的 mig DeviceClass 都没有映射(本期没有核对 demo 的具体写法)。
- **前提条件**(来自 PR 描述，不是代码证据):需要开启 alpha 特性门 `DRAExtendedResource`,它在 Kubernetes v1.34、v1.35 都默认关闭。PR 描述称用户可以继续用扩展资源请求来申请 device-plugin 或 DRA 提供的 GPU。
- #3313 只改 CI:e2e/forward-compatibility/ci 三个 workflow 的 secret 从 `AWS_ACCESS_KEY_ID/SECRET` 换成 `AWS_ROLE_ARN`,加 `aws-actions/configure-aws-credentials` 并设 `role-duration-seconds: 7200`,holodeck 增加 `aws_session_token`。和前几天 toolkit #2260、device-plugin #2192 是同一轮 CI 迁移。

### 后续发展方向 [AI]
- **operator 在为 device-plugin → DRA 的平滑迁移铺路**:有了 `extendedResourceName`,存量工作负载不改 YAML 也能被 DRA 驱动满足。按 KEP-5004 的设计，节点上如果有 device-plugin 上报的同名扩展资源，就优先走 device-plugin;没有时由 DRA 按 DeviceClass 分配(这一点来自 KEP 设计，本期 diff 不涉及调度器)。由此推断，后续可能出现"同一集群按节点池从 device-plugin 切换到 DRA"的 operator 配置。证据只覆盖 DeviceClass 模板，未见 ClusterPolicy 新字段，也没有改动 device-plugin 与 DRA 的互斥逻辑。
- **MIG/时间片还没有进入兼容层**:映射被测试明确锁定为只有整卡;`nvidia.com/mig-*` 这类 MIG 扩展资源名和 time-slicing 副本还不能通过这条路径用 DRA 满足。证据只覆盖 gpu DeviceClass,未见 mig DeviceClass 的改动。

### 对我们产品的启示
- 如果我们的平台在 K8s ≥1.34 上同时支持 device-plugin 和 DRA,可以用同样的 DeviceClass `extendedResourceName` 方式让用户的 `nvidia.com/gpu` 申请透明迁移到 DRA。但 alpha 特性门默认关闭，面向企业客户的版本要把"是否开启 DRAExtendedResource"写进兼容矩阵。
- 配额和计量要跟着调整：同一个 `nvidia.com/gpu` 请求可能由 device-plugin 满足，也可能由 DRA 满足，基于 ResourceQuota 扩展资源计数的多租户配额需要确认在 DRA 路径下是否仍然生效(本期未验证)。

## kubernetes-sigs/dra-driver-nvidia-gpu: 7e6200c1 -> 12fc5077
- 比较: 7e6200c16fb34eece99fbe497bbf1b80b3c6ab9e -> 12fc5077 | ahead=1 | files=2 | Release: v0.5.1
- https://github.com/kubernetes-sigs/dra-driver-nvidia-gpu/pull/1682

### AI 总结重点(源码 diff 为据)
- **只改了测试**:`startAdmission` 把包级变量 `watch.DefaultChanSize` 临时调到 100000,`t.Cleanup` 时还原，让 fake tracker 的 watch 通道在大量 create 和 status 更新时不溢出(注释说明这个 fixture 不能并行跑)。`EnqueueInvalid` 子测试改为捕获 klog 输出，并断言出现 `unexpected object type string: runtime.Object required`。生产代码没有改动，标题里的 "buffer overflow" 指的是测试 fixture 的通道溢出。
  <details><summary>代码依据 cmd/compute-domain-controller/claimadmission_scale_test.go</summary>

  ```diff
  +	prev := watch.DefaultChanSize
  +	watch.DefaultChanSize = 100000
  +	t.Cleanup(func() { watch.DefaultChanSize = prev })
   	bufferWatches(f.client)
  ```
  </details>

### 后续发展方向 [AI]
- 无。证据只有测试稳定性修复，看不出能力方向。

## 本期无实质改动(折叠)
- NVIDIA/nvidia-container-toolkit:00348b56 无新提交(Release v1.20.2)
- NVIDIA/gpu-driver-container:86e09d34 无新提交
- NVIDIA/k8s-device-plugin:df9a2c90 无新提交(Release v0.20.2)
- NVIDIA/dcgm-exporter:517dd340 无新提交(Release 4.10.0)
- NVIDIA/DCGM:6ef20c75 无新提交
- NVIDIA/mig-parted:89e02642 无新提交(Release v0.15.2)
- kai-scheduler/KAI-Scheduler:80fdef63 无新提交(releases 最大 semver 仍是 v0.19.1)

## 扫描锚点(机器可读，勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=62dec25cbffa2db8e1b321509f364c589a812a0b branch=main release=v26.7.3 scanned=2026-12-06 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=00348b56c9b18481a9225ad0ee2fd6303eac2b79 branch=main release=v1.20.2 scanned=2026-12-06 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=86e09d3497b78790c94799f3b78e74c93504557b branch=main release=— scanned=2026-12-06 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=df9a2c9002ab4342e0a192f01ba58843df973d90 branch=main release=v0.20.2 scanned=2026-12-06 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=12fc507721d399a1fbcc922cb05f7abc6afca32a branch=main release=v0.5.1 scanned=2026-12-06 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=517dd340bea6a7af9688a0f39992b203aec21bfe branch=main release=4.10.0 scanned=2026-12-06 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=6ef20c75d2ef92f627d8c0bfec5cbf4adf3435bf branch=master release=— scanned=2026-12-06 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=89e02642f8c47c4c831bb764dafaa9b64b1f2307 branch=main release=v0.15.2 scanned=2026-12-06 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=80fdef6373cedf3cec052b2942b8da82bce576db branch=main release=v0.19.1 scanned=2026-12-06 -->
