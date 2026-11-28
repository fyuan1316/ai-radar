# NVIDIA 算力栈 diff 雷达 2026-11-29

## 摘要
- **本日无实质改动:9 仓全部零新提交**,每一仓的 HEAD 与上期(11-28)锚点逐字相同,`ahead=0`。这是本 task 自建立锚点以来第一个"全 EMPTY"日。
- 冻结窗口继续扩大:上期尚有 `kai-scheduler/KAI-Scheduler` 的 2 个提交,本期连 KAI 也停了——其 HEAD `9b8f4b3d` 停在 2026-11-27T10:49Z。8 个 NVIDIA 官方仓的 HEAD 仍停在 11-24/11-25,与上期同一批提交(感恩节—周末窗口,今天是周日)。
- **Release 面同样零位移**:9 仓 Release 字段与上期逐仓全同;KAI releases 列表最大 semver 仍为 `v0.19.0`(`v0.18.9` 是 0.18 分支 backport,不构成跨档)。无任何版本跨档。

## 当日重要改变
无。本期无新提交,五类信号(`[弃用/移除]`、`[API/CRD变更]`、`[架构方向]`、`[版本跨档]`、`[新能力]`)均无命中,无可映射的证据文件。

NVIDIA 特有关注点同样全部零信号(均因对应仓零提交):driver 容器化的 OS/预编译矩阵(`gpu-driver-container`)、time-slicing/MPS→DRA 迁移(`k8s-device-plugin`、`dra-driver-nvidia-gpu`)、ClusterPolicy CRD 字段增删(`api/nvidia/v1/clusterpolicy_types.go` 未改动)、dcgm 指标语义(`dcgm-exporter`、`DCGM`)。

## 本期无实质改动(折叠)

<details><summary>9 仓全部零提交(逐仓 HEAD 与最后提交时间)</summary>

| repo | 分支 | HEAD | 最后提交时间(UTC) | Release |
|---|---|---|---|---|
| `NVIDIA/gpu-operator` | main | 877c9860 | 2026-11-25T19:53 | v26.7.3 |
| `NVIDIA/nvidia-container-toolkit` | main | 8abf9478 | 2026-11-24T21:26 | v1.20.2 |
| `NVIDIA/gpu-driver-container` | main | 24e26a1a | 2026-11-24T22:33 | —(不发 GitHub Release) |
| `NVIDIA/k8s-device-plugin` | main | c22b0c89 | 2026-11-25T22:46 | v0.20.2 |
| `kubernetes-sigs/dra-driver-nvidia-gpu` | main | 5da6f625 | 2026-11-24T21:04 | v0.5.1 |
| `NVIDIA/dcgm-exporter` | main | 4e663a52 | 2026-11-06T18:45 | 4.9.0 |
| `NVIDIA/DCGM` | master | 9fae2867 | 2026-10-21T16:46 | —(master 长期低频,不发 Release) |
| `NVIDIA/mig-parted` | main | 6cf77a2b | 2026-11-24T16:12 | v0.15.2 |
| `kai-scheduler/KAI-Scheduler` | main | 9b8f4b3d | 2026-11-27T10:49 | v0.18.9(0.18 backport;最大 semver v0.19.0) |

> 全 9 仓的 HEAD SHA、默认分支、提交时间已用 `repos/{repo}/commits/{branch}` 单独复核一遍,确认是真"无新提交"而非 helper 瞬时取数失败造成的假 EMPTY(helper 的 `FETCH FAILED` 分支与 `__EMPTY__` 分支输出不同,本期 9 仓均落在后者且 SHA 非空)。Release 面用 `releases?per_page=3` 复核,KAI 另用 `per_page=100` 取全量标签排序确认最大 semver。
</details>

### 跟踪说明 [AI]
- 本日无 diff 可读,故不写"AI 总结重点"与"后续发展方向"——按质量要求,没有 patch 依据的结论不写,commit 标题与"仓库沉寂"本身都不构成能力/架构层面的判断依据。
- 唯一可留的观察:连续两期(11-28、11-29)NVIDIA 8 个官方仓零提交,冻结已持续 4-5 天。这只是节假日取数事实,不足以推断发布节奏或路线变化;**证据只覆盖默认分支的 commit 流,未覆盖 PR 队列、release 分支与 fork 上的在途工作**,下期若恢复提交会出现一次积压(可能触发 helper 的 `__OVERVIEW__` 概览模式)。
- 空日按 task 约定只归档保锚点链、不推飞书。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=NVIDIA/gpu-operator sha=877c98604aa7e9d88bf5b805307172acdf73548e branch=main release=v26.7.3 scanned=2026-11-29 -->
<!-- ANCHOR repo=NVIDIA/nvidia-container-toolkit sha=8abf947869fd1f97019c267e9f02397c3ce4dc97 branch=main release=v1.20.2 scanned=2026-11-29 -->
<!-- ANCHOR repo=NVIDIA/gpu-driver-container sha=24e26a1ab32df265a298e95a4ec9116789d0b140 branch=main release=— scanned=2026-11-29 -->
<!-- ANCHOR repo=NVIDIA/k8s-device-plugin sha=c22b0c894ebfdb779b6285ee980377032f28de3c branch=main release=v0.20.2 scanned=2026-11-29 -->
<!-- ANCHOR repo=kubernetes-sigs/dra-driver-nvidia-gpu sha=5da6f62540fe3f807ba7023cc5b0690451072b3d branch=main release=v0.5.1 scanned=2026-11-29 -->
<!-- ANCHOR repo=NVIDIA/dcgm-exporter sha=4e663a526c4624ad0e18ad816f09b7be2c5348a7 branch=main release=4.9.0 scanned=2026-11-29 -->
<!-- ANCHOR repo=NVIDIA/DCGM sha=9fae2867e6e5264fa0fca22a07dc898d591baa21 branch=master release=— scanned=2026-11-29 -->
<!-- ANCHOR repo=NVIDIA/mig-parted sha=6cf77a2b52a528d2bac5468b7a33abb7bf45ac68 branch=main release=v0.15.2 scanned=2026-11-29 -->
<!-- ANCHOR repo=kai-scheduler/KAI-Scheduler sha=9b8f4b3d5f6e68c719659c7f8ce1d96f3bfa04f2 branch=main release=v0.18.9 scanned=2026-11-29 -->
