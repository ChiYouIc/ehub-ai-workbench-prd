# 2026 归档索引

本目录按年份归档本仓库**已收敛或已冻结**的特性。**归档单元是「特性」**：每个子目录自包含该特性的全部产物——PRD、interview、spec、工单及配套文件（contract / map / prompt / skill）。

- 归档日期：2026-12-17
- 归档范围：`.scratch/` 下全部 8 个 feature 目录 + `plans/` 下全部 19 个文件（11 个特性有 PRD，2 个 TAPD 来源特性无 PRD）
- 归档后 `plans/` 为空，只接收**新特性**的 PRD；规则见 [`docs/agents/work-items.md`](../../../docs/agents/work-items.md)「归档」节与 [`AGENTS.md`](../../../AGENTS.md) 硬规则 5
- 早期特性（AI Chat / 会话 / 定时任务 / 模型配置 / 画像）的 requirements / designs / specs 仍在 [`../requirements/`](../requirements/)、[`../designs/`](../designs/)、[`../specs/`](../specs/)，其 PRD 已随本目录归档，两边互链

## 目录结构（每个特性相同）

```
<feature>/
├── <feature>-prd.md          # PRD 母本（write-a-prd 七节）
├── <feature>-interview.md    # 访谈记录（Qn 溯源）
├── spec.md                   # 规格（to-spec）
├── issues/NN-<slug>.md       # 工单（to-tickets）
└── [contract.md | map.md | prompt-*.md | skill.md]   # 按需
```

> A 类特性（TAPD 来源）无 PRD，spec 即母本。

## 归档清单

| 特性 | 目录 | PRD | 归档时状态 | spec | 工单 | 配套 |
|---|---|---|---|---|---|---|
| 已退款产品自动拆单并下架订单 | [`refunded-sku-split-takeoff/`](./refunded-sku-split-takeoff/) | —（TAPD 1008539） | **done** 2026-09-14，ehub develop `0ed750f8ed` | [spec](./refunded-sku-split-takeoff/spec.md) | 01–03 全部完成 | — |
| 供应商收款账户支付宝对公限制 | [`offline-payment-private-account-gate/`](./offline-payment-private-account-gate/) | —（TAPD 1009401） | **done** 2026-09-14，ehub-web develop `5acc66c99` 等 | [spec](./offline-payment-private-account-gate/spec.md) | 01–02 全部完成 | — |
| 线下付款分期付款 | [`offline-payment-installment/`](./offline-payment-installment/) | [v0.4 草案](./offline-payment-installment/offline-payment-installment-prd.md) + [interview](./offline-payment-installment/offline-payment-installment-interview.md) | 冻结（07 已完成，其余 ready-for-agent） | [spec](./offline-payment-installment/spec.md) | 01–08 | [map.md](./offline-payment-installment/map.md) |
| 供应商线下协议价 AI 录入 | [`offline-agreement-price-ai-import/`](./offline-agreement-price-ai-import/) | [v0.7 草案](./offline-agreement-price-ai-import/offline-agreement-price-ai-import-prd.md) + [interview](./offline-agreement-price-ai-import/offline-agreement-price-ai-import-interview.md) | 冻结（03 done，其余 ready-for-agent） | [spec](./offline-agreement-price-ai-import/spec.md) | 01–07 | — |
| 用户画像付款/履约异常（卡点定位） | [`customer-profile-stuck-locator/`](./customer-profile-stuck-locator/) | [v1.5 定稿待评审](./customer-profile-stuck-locator/customer-profile-stuck-locator-prd.md) + [interview](./customer-profile-stuck-locator/customer-profile-stuck-locator-interview.md) | 冻结（全部 ready-for-agent） | [spec](./customer-profile-stuck-locator/spec.md) | 01–09 | [contract.md](./customer-profile-stuck-locator/contract.md)、[prompt](./customer-profile-stuck-locator/prompt-customer_stuck_point.md) |
| 国际端售后监控 P1 | [`intl-after-sales-monitor-p1/`](./intl-after-sales-monitor-p1/) | [v0.6 草案](./intl-after-sales-monitor-p1/intl-after-sales-monitor-p1-prd.md) + [interview](./intl-after-sales-monitor-p1/intl-after-sales-monitor-p1-interview.md) | 冻结（00 completed，01–11 ready-for-agent） | [spec](./intl-after-sales-monitor-p1/spec.md) | 00–11 | — |
| 1688 复购合约价接入 | [`repurchase-contract-price/`](./repurchase-contract-price/) | —（TAPD 1009339，spec 即母本） | 冻结（01 ready-for-agent，02 ready-for-human） | [spec](./repurchase-contract-price/spec.md) | 01–02 | — |
| 88 生意通担保交易 | [`alipay-88-trade/`](./alipay-88-trade/) | [v1.2](./alipay-88-trade/alipay-88-trade-prd.md) + [interview](./alipay-88-trade/alipay-88-trade-interview.md) | 冻结（spec ready-for-agent，未拆工单） | [spec](./alipay-88-trade/spec.md) | — | — |
| AI 对话 v1 | [`ai-chat-sse/`](./ai-chat-sse/) | [v1.2 已定版](./ai-chat-sse/ai-chat-sse-prd.md) | 已定版，实现完成 | [../specs/ai-chat-spec.md](../specs/ai-chat-spec.md) | — | [requirements](../requirements/ai-chat/)、[designs](../designs/ai-chat/) |
| 会话组与对话内容管理 v1 | [`chat-conversation-management/`](./chat-conversation-management/) | [v1.0 已定版](./chat-conversation-management/chat-conversation-management-prd.md) | 已定版 | [../specs/chat-conversation-spec.md](../specs/chat-conversation-spec.md) | — | [requirements](../requirements/chat-conversation/)、[designs](../designs/chat-conversation/) |
| 会话内容管理（只读查询）v1 | [`chat-conversation-content/`](./chat-conversation-content/) | [v1.0 已定版](./chat-conversation-content/chat-conversation-content-prd.md) | 已定版，并入上模块 | — | — | — |
| 定时任务 v1 | [`scheduled-task/`](./scheduled-task/) | [v1.0 已定版](./scheduled-task/scheduled-task-prd.md) | 已定版 | — | — | [requirements](../requirements/scheduled-task/)、[designs](../designs/scheduled-task/) |
| 模型配置管理 v1 | [`model-config/`](./model-config/) | [v1.0 已定版](./model-config/model-config-prd.md) + [interview](./model-config/model-config-interview.md) | 已定版 | — | — | [requirements](../requirements/model-config/) |
| 用户画像（新用户转化）v1 | [`customer-profile/`](./customer-profile/) | [v1.3 草案待审](./customer-profile/customer-profile-prd.md) + [interview](./customer-profile/customer-profile-interview.md) | PRD 草案待审 | — | — | [skill.md](./customer-profile/skill.md)、[requirements](../requirements/customer-profile/)、[designs](../designs/customer-profile/) |

## 解冻规则

归档目录为只读历史。若需重启某特性：

1. `git mv .scratch/archive/2026/<feature>/ .scratch/<feature>/`
2. 从中把 `<feature>-prd.md` 与 `<feature>-interview.md` 移回 `plans/`
3. 反向改写引用：归档树内 spec → PRD 改回 `plans/<feature>-prd.md`；根文档（README / CONTEXT / GLOSSARY / ADR）改回 `plans/...`
4. 更新 [`docs/agents/work-items.md`](../../../docs/agents/work-items.md) 与 [`README.md`](../../../README.md) 索引
5. 需求变更仍遵循「先改 PRD（`plans/`）再改 spec/工单」

## 变更记录

- 2026-12-17 创建：`.scratch/` 8 个 feature 目录 + `plans/` 全部 19 个文件（13 个特性）整体归档；**确立「PRD 随 spec 一起归档」规则**（此前曾约定 PRD 永留 `plans/`，经用户决定推翻）。
