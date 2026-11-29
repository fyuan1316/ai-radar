# 昇腾算力栈 diff 雷达 2026-11-30

## 摘要
- **本日无实质改动**:mind-cluster(PATHPREFIX 19 个 component + `helm-deploy-tool/app/charts`)与 openFuyao 10 仓自 2026-11-29 锚点以来零新提交,11 仓 HEAD 与上期锚点逐字符一致。mind-cluster HEAD 仍是 `04b63c71`(`!5430 merge master into master`,2026-11-28 17:52 +08:00),其前一条实质提交为 `acfd0381`「[volcano]修复chip8node8ra64sp soft策略会选择networkUnhealthy节点的问题」,已在上期区间内。用 `commits?per_page=3` 直查 API 复核过,不是 helper 误判。
- **PATHPREFIX 盲区核对**:`contents/component?ref=master` 拉到 19 个目录,与 task 里的 PATHPREFIX 清单做差集,结果为空。不带 prefix 的全量 compare 本期 base==head,没有文件可看分布,所以顶层目录(build / docker / docs / helm-deploy-tool / pre-commit / tests)同样没有改动。
- **feature 分支盲区更正**:上期(2026-11-29)称 `superpod-defrag`、`volcano-refactor` 两个分支 404、"应已合入或删除"。那次探测用的是不带前缀的分支名,结论有误。本期用全名 `poc_master_superpod-defrag`、`poc_master_volcano-refactor` 探测,两个分支都还在,HEAD 仍停在 master 的 `f393144d`(2026-11-11),没有独立提交。

## 当日重要改变
- 无(零新提交,无信号可映射)

## 本期无实质改动(折叠)
<details><summary>展开</summary>

- mind-cluster:无新提交(tag v26.3.0-beta.2,HEAD 04b63c71 未动)
- npu-operator:无新提交(tag v26.9.0)
- npu-container-toolkit:无新提交(tag v26.9.0)
- npu-driver-installer:无新提交(tag v26.9.0)
- vNPU:无新提交(tag v26.9.0)
- npu-node-provision:无新提交(tag v26.6.0)
- npu-dra-plugin:无新提交(tag v26.9.0)
- npu-feature-discovery:无新提交(tag v26.9.0)
- volcano-ext:无新提交(tag v1.9.0)
- ub-network-device-plugin:无新提交(tag v26.9.0)
- ub-network-bandwidth-operator:无新提交(无 tag)
</details>

## 后续发展方向 [AI]
- **证据边界声明**:本日没有新 diff,以下只是对取数覆盖面的说明,不构成代码趋势判断。
- 两个 POC 分支已停在 `f393144d` 将近 3 周,说明 volcano 超节点碎片整理和 volcano 重构目前没有在 GitCode 默认可见的分支上推进。后续每期继续探测这两个分支的 HEAD,一旦离开 `f393144d` 就用 `compare/f393144d...{branch}` 下钻。分支探测要用 `poc_master_` 全名。

## 扫描锚点(机器可读,勿手改——下次跑据此定 base)
<!-- ANCHOR repo=npu-container-toolkit sha=c720a3b8d142b188cc3baca1ae08ffce98a7f27e tag=v26.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=npu-operator sha=ddcf0eb7819df1c7c5dfe49270b1bb43754d87d0 tag=v26.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=9cc5dbdd87c01f90aa7f9ea8038b7a1ed5b2bd2d tag=v26.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=npu-feature-discovery sha=4ba6e58e3e132f61936ae2c619f91d9e75c5ec90 tag=v26.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2026-11-30 -->
<!-- ANCHOR repo=vNPU sha=21a52631996530ae84da9ca97eb469d9cab436f3 tag=v26.9.0 scanned=2026-11-30 -->
<!-- ANCHOR repo=mind-cluster sha=04b63c71b163d86cc08817a3189dda6ba8d1dfa9 tag=v26.3.0-beta.2 scanned=2026-11-30 -->
<!-- ANCHOR repo=npu-dra-plugin sha=4f20ad9bd8a6d248315d32f42fbd706c6e241713 tag=v26.9.0 scanned=2026-11-30 -->
