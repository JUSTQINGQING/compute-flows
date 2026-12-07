# 算力业务流程图（目标态）

面向 **产品 / 研发** 的算力闭环说明。以 `fn-scheduler` 为主；充值、开票、账单展示等财务能力统一画在「系统」内，不按仓库拆分。

> 口径：目标态（To-Be），非现状逐页对照。

## 图目录

| 页 | 文件 | 视角 | 说明 |
|----|------|------|------|
| P0 总览 | [flows/00-overview.md](flows/00-overview.md) | 全员 | 三页关系与挂钩点 |
| P1 供给 | [flows/P1-supply.md](flows/P1-supply.md) | 管理员 | 集群节点 → 规格 → 货架 → 算力市场 |
| P2 用户主链 | [flows/P2-user-main.md](flows/P2-user-main.md) | 用户 | 充值开票、下单、资源、实例/训练/部署 |
| P3 后台计费与欠费 | [flows/P3-billing-arrears.md](flows/P3-billing-arrears.md) | 系统 | 小时扣费、提醒、暂停、清空、自动恢复 |

可在 Cursor / VS Code / GitHub 中直接预览 Mermaid。若要用 draw.io：打开 [diagrams.net](https://app.diagrams.net/) → *Arrange → Insert → Advanced → Mermaid*，粘贴对应代码块。

多页 draw.io 源文件：[flows/compute-business-flows.drawio](flows/compute-business-flows.drawio)（可直接用 diagrams.net / VS Code draw.io 插件打开）。

## 已锁定业务口径

### 对象与占用

- 一笔订单：货架产品 × N 套 → **一条**「我的资源」（N 套仍是一条资源）。
- 「我的资源」是容器实例 / 模型训练 / 模型部署的共用物料。
- 同一资源同一时刻 **互斥**占用（三者只能其一）。
- 计费只扣「我的资源」小时价；**镜像、试验场不计费**。
- 镜像供给容器实例；试验场是模型部署的下一步产物。

### 下单与资金（用户可感知部分在 P2）

- 下单条件：余额 ≥ **首小时**费用。
- 余额不足约 **7 天**用量：仅 **警告**，不拦截。
- 充值可关联发票；消耗形成账单。

### 后台欠费（用户不感知步骤细节，见 P3）

- 触发：本小时 **扣费失败** → 暂停实例 / 训练 / 部署（范围与清空相同）。
- 暂停后 **停止计费**。
- 充值足够后 **自动恢复**，本次清空计时作废；下次欠费重新起算。
- 自本次欠费起满 **2 日** → 清空资源与服务，**不可恢复**（图上不细化到小时/自然日）。
- 邮件提醒：
  - 按当前资源小时价汇总，余额不足以支撑约 **7 天** / **1 天**（跨阈值触发；资源增减重算）
  - 余额耗尽 / 进入暂停
  - 暂停后 **D0、D1** 各一封清空预警

### 非目标

- 不区分独立版 / 集成版（算力即集成形态）。
- 不梳理 Token / API 网关全量能力。
- 不拆 TokenMarketplace 与 fn-scheduler 双平台泳道。

## 维护

- 变更供给、下单、欠费规则时同步改对应页，并更新本 README「已锁定口径」。
- `TokenMarketplace`、`fn-scheduler-ui` 仓库 README 可仅保留指向本仓的链接，不复制源图。
