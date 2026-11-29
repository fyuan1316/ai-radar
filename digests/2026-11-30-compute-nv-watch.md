# NVIDIA 算力栈 diff 雷达 2026-11-30

## 摘要
- **8 个 NVIDIA 官方仓连续第三期零提交**,HEAD 仍停在 11-24/11-25(DCGM 10-21、dcgm-exporter 11-06),已逐仓用 `commits/{branch}` 复核,不是假 EMPTY。唯一有改动的仍是 `kai-scheduler/KAI-Scheduler`,2 个提交。
- **KAI podgrouper 不再把 `kubectl.kubernetes.io/last-applied-configuration` 从工作负载 owner 复制到 PodGroup。** `DefaultGrouper.CalcPodGroupAnnotations` 照旧继承 owner 的全部注解,但随后会删掉这一个键。此前用 `kubectl apply` 创建的 Job/PyTorchJob 等,其完整清单(含明文 env)会原样复制进每个 PodGroup,可读 PodGroup 的主体就能看到,这是一个 RBAC 越权暴露面。
- KAI 规模测试脚本把 binder 提到 2→4 核、16Gi 内存、200 并发 reconcile,queue controller 内存从 1000Mi 提到 2Gi。PR 自述 2000 节点下 binder 跑满 2 核上限、queue controller 在 1000Mi 处 OOM。**这只改了测试脚本,chart 默认值未动**,但它是大规模部署的容量参考。五类官方信号均未命中,KAI releases 最大 semver 仍是 `v0.19.0`。

## 当日重要改变
- `kai-scheduler/KAI-Scheduler` **[安全·行为变更]** PodGroup 不再继承 owner 的 `last-applied-configuration` 注解(`pkg/podgrouper/podgrouper/plugins/defaultgrouper/default_grouper.go`)。PodGroup 体积不再随 owner 清单膨胀,也不再借 PodGroup 读权限泄露 owner 的 spec。其余 owner 注解(含 KAI 的 topology/preemption/staleness 注解)照常继承。 https://github.com/kai-scheduler/KAI-Scheduler/pull/2783
- 五类官方信号均未命中:
  - `[版本跨档]`:9 仓 Release 与上期逐仓相同。KAI 的 `releases?per_page=100` 按 semver 排序,最大值仍是 `v0.19.0`;helper 报的 `v0.18.9` 是 0.18 分支 backport。
  - `[API/CRD变更]`:改动文件都不在 `_types.go`/`config/crd`/`apis/`/`/crds/` 下;`api/nvidia/v1/clusterpolicy_types.go` 未动。
  - `[弃用/移除]`、`[架构方向]`、`[新能力]`:无对应提交、路径或新 package。
- NVIDIA 特有关注点全部零信号(对应仓均零提交):driver 容器 OS/预编译矩阵、time-slicing/MPS→DRA 迁移、ClusterPolicy 字段、dcgm 指标语义。

## kai-scheduler/KAI-Scheduler: 9b8f4b3d -> 1233347b
- 比较: 9b8f4b3d5f6e68c719659c7f8ce1d96f3bfa04f2 -> 1233347b | ahead=2 | files=4 | Release: v0.18.9(0.18 分支 backport;releases 最大 semver 为 v0.19.0)
- compare: https://github.com/kai-scheduler/KAI-Scheduler/compare/9b8f4b3d5f6e68c719659c7f8ce1d96f3bfa04f2...1233347b794327116a38e8846e8040dc8f3fc507
- 提交(已用 compare API 核对全量标题,`Bump ` 前缀过滤没有吞掉实质提交):
  - https://github.com/kai-scheduler/KAI-Scheduler/commit/45be78c6 test: size binder and queue controller for scale tests(PR https://github.com/kai-scheduler/KAI-Scheduler/pull/2808)
  - https://github.com/kai-scheduler/KAI-Scheduler/commit/1233347b fix(podgrouper): don't copy last-applied-configuration to PodGroups(PR https://github.com/kai-scheduler/KAI-Scheduler/pull/2783,Fixes https://github.com/kai-scheduler/KAI-Scheduler/issues/2786)

### AI 总结重点(源码 diff 为据)
- **`DefaultGrouper.CalcPodGroupAnnotations` 的注解继承从"全量复制"改为"全量复制再剔除 `v1.LastAppliedConfigAnnotation`"。**
  - 函数先写入 `UserLabelKey`(来自 Pod)和 `TopOwnerMetadataKey`(owner 元数据 YAML),再 `maps.Copy(pgAnnotations, topOwner.GetAnnotations())`,现在在其后紧跟一行 `delete(...)`。
  - 删除动作在 `maps.Copy` **之后**,而且只删这一个键。owner 的其他注解仍会覆盖同名键,包括覆盖 grouper 自己写的两个键,这一点与改动前相同。
  - 删除对象是 `pgAnnotations` 这个新 map,不会修改 owner。
  - 新单测 `TestCalcPodGroupAnnotations_SkipsLastAppliedConfiguration` 断言该键不存在,同时断言普通注解 `test_annotation` 仍被继承。
  - 做法与上游 Deployment controller 复制注解到 ReplicaSet 时的 `annotationsToSkip` 一致(PR 描述)。
  <details><summary>代码依据 pkg/podgrouper/podgrouper/plugins/defaultgrouper/default_grouper.go</summary>

  ```diff
  @@ -112,6 +112,7 @@ func (dg *DefaultGrouper) CalcPodGroupAnnotations(topOwner *unstructured.Unstruc
   	}
   
   	maps.Copy(pgAnnotations, topOwner.GetAnnotations())
  +	delete(pgAnnotations, v1.LastAppliedConfigAnnotation)
   
   	return pgAnnotations
   }
  ```
  ```diff
  +func TestCalcPodGroupAnnotations_SkipsLastAppliedConfiguration(t *testing.T) {
  +	owner := &unstructured.Unstructured{}
  +	owner.SetAnnotations(map[string]string{
  +		v1.LastAppliedConfigAnnotation: `{"kind":"Job"}`,
  +		"test_annotation":              "test_value",
  +	})
  +	annotations := NewDefaultGrouper(queueLabelKey, nodePoolLabelKey, nil).CalcPodGroupAnnotations(owner, &v1.Pod{})
  +	assert.NotContains(t, annotations, v1.LastAppliedConfigAnnotation)
  +	assert.Equal(t, "test_value", annotations["test_annotation"])
  +}
  ```
  </details>
- **影响面**:修复只落在 `defaultgrouper` 这一个函数里。
  - 本期 diff 没有改动其他 grouper 插件。若某个插件自己实现注解计算而不复用 `DefaultGrouper.CalcPodGroupAnnotations`,它是否仍会复制该注解,本期证据无法判断。
  - 存量 PodGroup 上已有的该注解,在 podgrouper 下次更新时会不会被清掉,取决于更新路径是"覆盖"还是"合并",本期 diff 未涉及,未核实。
  - changelog 片段 `.changes/unreleased/fixed-20261126-165755.yaml` 记为 `kind: Fixed`,会进下个版本的 release notes。
- **规模测试基线上调(仅改 `hack/setup-scale-test-env.sh`,不改 chart 默认值)**:
  - binder:`maxConcurrentReconciles` 100→200,资源 requests 1c/8Gi→2c/16Gi,limits 2c/8Gi→4c/16Gi;`k8sClientConfig` 仍是 qps 500 / burst 2000。
  - queueController:内存 1000Mi→2Gi。
  - PR 描述:2000 节点下 binder 跑满 2 核上限,queue controller 在 1000Mi 处 OOM。调整后完整饱和用例 62m49s 通过,但同时还依赖"indexed binder build"和并行清理,这两项不在本期 diff 中。
  <details><summary>代码依据 hack/setup-scale-test-env.sh</summary>

  ```diff
  -kubectl patch config.kai.scheduler kai-config --type merge -p '{"spec":{"binder": {"maxConcurrentReconciles": 100}}}'
  +kubectl patch config.kai.scheduler kai-config --type merge -p '{"spec":{"binder": {"maxConcurrentReconciles": 200}}}'
  @@
  -...{"binder":{"service":{"resources":{"requests":{"cpu":"1","memory":"8Gi"},"limits":{"cpu":"2","memory":"8Gi"}},"k8sClientConfig":{"qps":500,"burst":2000}}}}}'
  +...{"binder":{"service":{"resources":{"requests":{"cpu":"2","memory":"16Gi"},"limits":{"cpu":"4","memory":"16Gi"}},"k8sClientConfig":{"qps":500,"burst":2000}}}}}'
  @@
  -...{"queueController":{"service":{"resources":{"requests":{"cpu":"50m","memory":"1000Mi"},"limits":{"cpu":"200m","memory":"1000Mi"}}}}}}'
  +...{"queueController":{"service":{"resources":{"requests":{"cpu":"50m","memory":"2Gi"},"limits":{"cpu":"200m","memory":"2Gi"}}}}}}'
  ```
  </details>

### 后续发展方向 [AI]
- **PodGroup 正在从"owner 的影子"收敛为"只含调度输入的对象"。** 依据是 #2783 的 `delete` hunk 和 PR 中"不是调度输入"的表述。对我们产品的启示:若自家调度器或队列也有"owner 注解全量透传到 PodGroup/Workload"的逻辑,应同样剔除 `last-applied-configuration`。多租户场景下 PodGroup 的读权限往往比业务 Job 宽(例如平台运维、配额看板),这是一个实打实的 spec/明文 env 泄露面。证据边界:只覆盖 defaultgrouper,未逐个核对其他 grouper 插件。
- **KAI 的扩展瓶颈正在从 scheduler 本体转向 binder 和 queue controller。** 依据是 #2808 资源上调的 hunk,以及 PR 中 binder 2 核跑满、queue controller OOM 的记录。这与上期 `generatorsForJob` 优化 scheduler 求解路径前后衔接。可以预期 chart 默认资源或 binder 实现(PR 提到的 indexed binder build)会有后续改动。证据边界:本期只看到测试脚本,未见 chart values 或 binder 代码的改动。

## 本期无实质改动(折叠)

<details><summary>8 仓零提交(逐仓 HEAD 与最后提交时间,已用 commits/{branch} 复核)</summary>

| repo | 分支 | HEAD | 最后提交时间(UTC) | Release |
|---|---|---|---|---|
| `NVIDIA/gpu-operator` | main | 877c9860 | 2026-11-25T19:53 | v26.7.3 |
| `NVIDIA/nvidia-container-toolkit` | main | 8abf9478 | 2026-11-24T21:26 | v1.20.2 |
| `NVIDIA/gpu-driver-container` | main | 24e26a1a | 2026-11-24T22:33 | —(不发 GitHub Release) |
| `NVIDIA/k8s-device-plugin` | main | c22b0c89 | 2026-11-25T22:46 | v0.20.2 |
| `kubernetes-sigs/dra-driver-nvidia-gpu` | main | 5da6f625 | 2026-11-24T21:04 | v0.5.1 |
| `NVIDIA/dcgm-exporter` | main | 4e663a52 | 2026-11-06T18:45 | 4.9.0 |
| `NVIDIA/DCGM` | master | 9fae2867 | 2026-10-21T16:46 | — |
| `NVIDIA/mig-parted` | main | 6cf77a2b | 2026-11-24T16:12 | v0.15.2 |
</details>

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=877c98604aa7e9d88bf5b805307172acdf73548e branch=main release=v26.7.3 scanned=2026-11-30 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=8abf947869fd1f97019c267e9f02397c3ce4dc97 branch=main release=v1.20.2 scanned=2026-11-30 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=24e26a1ab32df265a298e95a4ec9116789d0b140 branch=main release=— scanned=2026-11-30 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c22b0c894ebfdb779b6285ee980377032f28de3c branch=main release=v0.20.2 scanned=2026-11-30 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=5da6f62540fe3f807ba7023cc5b0690451072b3d branch=main release=v0.5.1 scanned=2026-11-30 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=4e663a526c4624ad0e18ad816f09b7be2c5348a7 branch=main release=4.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=9fae2867e6e5264fa0fca22a07dc898d591baa21 branch=master release=— scanned=2026-11-30 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=6cf77a2b52a528d2bac5468b7a33abb7bf45ac68 branch=main release=v0.15.2 scanned=2026-11-30 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=1233347b794327116a38e8846e8040dc8f3fc507 branch=main release=v0.18.9 scanned=2026-11-30 -->
