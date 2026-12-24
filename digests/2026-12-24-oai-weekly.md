# OpenShift AI 周报 2026-12-24

窗口:2026-12-17 -> 2026-12-24(7 天)

## 摘要(3 条以内)
- ODH Dashboard 本周明显转向 MaaS 门户化：新增调用方 token 的租户发现、AI tenant 访问和服务模板管理，同时补齐模型部署事件/日志与模型表的 User access。来源：https://github.com/opendatahub-io/odh-dashboard/commit/2991cc966677039c0afdbc8b1e12aa660d94173
- ODH operator 新增 GKE CloudManager provider，并把 aipipelines 纳入组件映射；这说明发行版安装层继续向多云 provider + 组件可组合演进。来源：https://github.com/opendatahub-io/opendatahub-operator/commit/4e85ff60a62f260d641c14a9a64b8580418e7fde
- ODH KServe fork 继续做企业默认值收敛：COO dashboard 写操作授权、Go 1.27 与 UBI10 镜像升级；本周没有看到新的上游推理 API 形态。来源：https://github.com/opendatahub-io/kserve/commit/f5b27b5403bd8bf1019d21f85a56e2a7c534869d0

## 新功能 / 能力
- [MaaS 租户与调用方身份](https://github.com/opendatahub-io/odh-dashboard/commit/2991cc966677039c0afdbc8b1e12aa660d94173) — Dashboard 增加 caller-token tenant discovery，并授予 Dashboard ServiceAccount AI tenant 访问能力。
  - 启示:我们产品的模型服务入口应把“租户发现、调用方身份、服务模板、模型部署权限”作为一条完整控制面链路，不要只做 namespace 级隔离。
- [模型部署可运营性](https://github.com/opendatahub-io/odh-dashboard/commit/c952a608a0c681d7c4c73c2d4cc0a6037f1a15be) — 增加模型部署 Events/Logs 的 E2E 覆盖，并在模型部署表中补 User access。
  - 启示:企业用户的首要体验是可解释的部署状态与权限边界；建议把事件、日志、调用者和 rollout revision 固化成统一 API。
- [多云与组件映射](https://github.com/opendatahub-io/opendatahub-operator/commit/4e85ff60a62f260d641c14a9a64b8580418e7fde) — operator 新增 GKE provider，并预取 Training API Helm chart、把 aipipelines 加入 component mapping。
  - 启示:安装器需要 provider adapter 与组件依赖图，支持离线/受限网络预取；这比继续堆 Helm values 更适合发行版级产品。
- [安全边界与基础镜像](https://github.com/opendatahub-io/kserve/commit/f5b27b5403bd8bf1019d21f85a56e2a7c534869d0) — KServe fork 收紧 COO dashboard 写操作授权，并同步 Go 1.27/UBI10。
  - 启示:平台 fork 的安全修补要能回溯到上游，同时建立 runtime/base-image 兼容矩阵，避免升级只停留在镜像替换。

## 架构 / 依赖变化
- Dashboard 的 MaaS 相关提交把 Keycloak realm、tenant discovery、service template 和调用方 token 串到同一套入口；这是从“模型目录 UI”向“多租户模型服务门户”迁移的信号。来源：https://github.com/opendatahub-io/odh-dashboard/commit/c965fede40a69483b0391603e6e3b3389aff04be
- Notebooks 本周主要是 Konflux/base image 与 disconnected branch pin 同步，说明供应链可复现和断网构建仍是发行版交付重点；未见工作台产品能力的大幅变化。来源：https://github.com/opendatahub-io/notebooks/commit/ca988dccdbb1756fe4813b079558a3cdcc4d2c8f
- DSPO 本周有一项 RBAC 收窄，模型注册中心和 TrustyAI operator 未见实质功能增量。来源：https://github.com/opendatahub-io/data-science-pipelines-operator/commit/807c3867cc34afef7a464e7e590bb6a6c968345e

## 上游生态整合动向
- ODH Dashboard 继续围绕 llm-d/KServe 模型部署体验做封装，但本周的增量主要在租户、权限和可观测性，而不是推理 runtime 本身。
- ODH operator 对 Training API、AI Pipelines 的组件映射，反映出训练与服务组件正在以“可选模块”方式纳入平台安装面。

## 值得跟进
- [ ] 复盘 MaaS tenant discovery + Keycloak realm 的权限模型，确认是否能映射到我们的 Project/Workspace/ServingEndpoint 三层资源。
- [ ] 对比 KServe fork 的 COO dashboard authorization 与我们的平台 RBAC，补一条跨控制面写操作审计链路。
- [ ] 评估 GKE provider 与离线预取 Training API chart 的安装器抽象，避免多云/断网场景分别维护脚本。

## 原始材料
<details>
<summary>本次扫描清单</summary>

- https://github.com/opendatahub-io/odh-dashboard/commit/e73b83fff7d804219aed3216e3d7f80514f93f55
- https://github.com/opendatahub-io/odh-dashboard/commit/ae94179fd5fc501de63e467d5698aaefcb288614
- https://github.com/opendatahub-io/odh-dashboard/commit/2991cc966677039c0afdbc8b1e12aa660d94173
- https://github.com/opendatahub-io/odh-dashboard/commit/c952a608a0c681d7c4c73c2d4cc0a6037f1a15be
- https://github.com/opendatahub-io/opendatahub-operator/commit/533b876c2268b8d446a6856643b3eb968df7610b
- https://github.com/opendatahub-io/opendatahub-operator/commit/55a20f4e21034aabc3e107f0918d2645884b339b
- https://github.com/opendatahub-io/kserve/commit/f5b27b5403bd8bf1019d21f85a56e2a7c534869d0
</details>
