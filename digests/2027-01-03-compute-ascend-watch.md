# 昇腾（Ascend）算力栈 diff 雷达 2027-01-03

## 摘要

本日纳管的 12 个昇腾算力栈仓库均无实质代码改动，沿用上一期锚点。按任务要求，空日只归档并推送仓库，不发送飞书简讯。

mind-cluster 的限定路径 compare 与全仓 compare 均未返回新增文件。`component/` 当前 19 个目录与扫描前缀一致，`presmoke/cases` 能力矩阵仍覆盖调度、切分、容器快照、故障检测与推理故障重调度等方向。

## 当日重要改变

无。

## 本期无实质改动

- mind-cluster、npu-operator、npu-container-toolkit、npu-driver-installer、vNPU、npu-node-provision、npu-dra-plugin、npu-feature-discovery、volcano-ext、ub-network-device-plugin、ub-network-bandwidth-operator、equivalent-compute-unit 均无新提交。

## 扫描核对

- mind-cluster 全仓 compare 的 `truncated` 为 `false`，文件列表为空，未发现 PATHPREFIX 之外的新增改动目录。
- `component/` 目录清单与扫描前缀无差集，当前包含 `ascend-clusterops-agent`、`ascend-common`、`ascend-device-plugin`、`ascend-docker-runtime`、`ascend-dynamic-resource-allocation`、`ascend-faultdiag`、`ascend-faultdiag-online`、`ascend-for-volcano`、`ascend-operator`、`clusterd`、`container-manager`、`dpu-exporter`、`infer-operator`、`k8s-rdma-shared-dev-plugin`、`mindio`、`noded`、`npu-exporter`、`taskd`、`ub-host-device-cni`。
- `presmoke/cases` 能力目录仍包括 `tidal_scheduling`、`compute_partitioning`、`container_snapshot`、`inference_fault_rescheduling`、`fault_detection`、`resource_monitoring` 等。
- openFuyao 组织仓库清单已复核，纳管表内 11 个仓库均存在。`compute-fusion` 最近 3 条提交仍为文档/合并提交，未纳入代码扫描。

## 扫描锚点

<!-- ANCHOR repo=mind-cluster sha=5e9a7e62d90727eac33a172d29b10c3a2e1ff0ae tag=v27.0.0-beta.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=npu-operator sha=df463280fe8f4977416aecc29012cbf36404c8a2 tag=v26.12.0-rc.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=npu-container-toolkit sha=3a668501d8dbd1d8a3378a905a8349f29d28709d tag=v26.12.0-rc.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=npu-driver-installer sha=bd1b2a9eb1a1017b1d1528f420b38ed6c3020fb3 tag=v26.9.0 scanned=2027-01-03 -->
<!-- ANCHOR repo=vNPU sha=f682bc5022912e1295f1d2fdd49395879cdba5ed tag=v26.12.0-rc.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=npu-node-provision sha=717ef77727376637011fc6bd2bbeb9e24b98c530 tag=v26.6.0 scanned=2027-01-03 -->
<!-- ANCHOR repo=npu-dra-plugin sha=0dbb3b23d9a8562fc3c744448a8a4f43233b3132 tag=v26.12.0-rc.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=npu-feature-discovery sha=9376965c4d48234102528de0ea9c03dc782a70c8 tag=v26.12.0-rc.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=volcano-ext sha=0f265f98234d9bed0d1192b7f16a4763894dca77 tag=v1.9.0 scanned=2027-01-03 -->
<!-- ANCHOR repo=ub-network-device-plugin sha=c80405b98a7e0a8c81d0d4d4f70eb8685c409920 tag=v26.12.0-rc.1 scanned=2027-01-03 -->
<!-- ANCHOR repo=ub-network-bandwidth-operator sha=d4ee1a478ec50c0c543b73f01a00944467e8018d tag=— scanned=2027-01-03 -->
<!-- ANCHOR repo=equivalent-compute-unit sha=e98587afeb2aeda46e79fedab973141da6d886fa tag=— scanned=2027-01-03 -->
