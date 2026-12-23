# Work Items

`/write-a-prd`（及任何要求「create a work item」的 skill）在本仓库的发布落点。Tracker 选型：**本地 markdown**（见 `issue-tracker.md`）。

## PRD（write-a-prd）

- 产物为 markdown 文件，落 `./plans/<feature-name>-prd.md`；模板七节（Problem Statement / Solution / User Stories / Implementation Decisions / Testing Decisions / Out of Scope / Further Notes）**原样保留**
- 访谈记录随访谈结束**立即**落 `./plans/<feature-name>-interview.md`（Qn 溯源单一事实源；编号一经写出永不重排）
- **不为 PRD 创建 tracker 工单**——PRD 是本仓库的持久母本，spec/工单才进 tracker
- **PRD 的生命周期**：活跃期在 `plans/`；特性归档时 PRD + interview 随 spec/工单一起进 `.scratch/archive/<年份>/<feature>/`（见下「归档」节）

## Spec（to-spec）

- 发布为 `.scratch/<feature-slug>/spec.md`，文件头部写 `Status: ready-for-agent`
- spec 头部与 PRD 母本互链：`PRD: plans/<feature>-prd.md (vX.Y)`；涉及 ADR 的决策互链 `docs/adr/NNNN-*.md`
- **完成收敛**：实现并入代码仓库后，spec 头部 `Status:` 改为 `done`（注明日期、commit、验收口径），工单逐项勾选验收清单并在 `Status:` 行记完成态（规范无独立 done 标签，完成态以 `ready-for-agent → 已完成（日期）` 表达）

## 活跃特性

| 特性 | PRD | spec | 工单 | 状态 |
|---|---|---|---|---|
| 托管工单分析 | [plans/managed-work-order-analysis-prd.md](../plans/managed-work-order-analysis-prd.md)（v1.5） | [`.scratch/managed-work-order-analysis/spec.md`](../.scratch/managed-work-order-analysis/spec.md) | 01–04 完成，05 ready-for-agent | v1 收敛 done（2026-12-23）；未归档（05 在途、`payload` 回退待提交） |
| 百炼 Memory Store 查看 | [plans/bailian-memory-store-viewer-prd.md](../plans/bailian-memory-store-viewer-prd.md)（v1.0） | [`.scratch/bailian-memory-store-viewer/spec.md`](../.scratch/bailian-memory-store-viewer/spec.md) | 01–05 已拆（02 / 03 可并行） | spec `ready-for-agent`，工单待实现 |

## 已完成特性（收敛记录）

| 特性 | spec | 状态 | 实现落点 | 外部回写 |
|---|---|---|---|---|
| 托管工单分析（v1 提交链路） | `.scratch/managed-work-order-analysis/spec.md`（未归档，05 在途） | done（2026-12-23；真实凭证验收待跑） | ehub-ai-workbench master `f1f3d476`（工单 01–04；`payload` 回退改动待提交） | —（TAPD 9955 未回写） |
| 已退款产品自动拆单并下架订单 | `.scratch/archive/2026/refunded-sku-split-takeoff/spec.md` | done（2026-09-14） | ehub develop commit `0ed750f8ed`（工单 01–03） | TAPD 需求 1136062570001008539，评论 `1136062570001012396` |
| 供应商收款账户支付宝对公限制 | `.scratch/archive/2026/offline-payment-private-account-gate/spec.md` | done（2026-09-14） | ehub-web develop commit `5acc66c99`/`336478141`/`233c18822`（工单 01–02） | TAPD 需求 1136062570001009401，评论 `1136062570001012403` |

## 归档

**归档单元是「特性」而非「产物类型」**：一个特性收敛或冻结时，它的全部产物——PRD、interview、spec、工单、contract/map 等配套文件——**一起** `git mv` 到 `.scratch/archive/<年份>/<feature>/`，形成自包含目录。

- **触发时机**：spec `Status: done`（实现已合入代码），或维护者显式决定冻结该特性
- **搬运清单**（缺一不可）：
  1. `.scratch/<feature>/` 整目录 → `.scratch/archive/<年份>/<feature>/`
  2. `plans/<feature>-prd.md` → 同目录
  3. `plans/<feature>-interview.md` → 同目录
  4. 域子目录（如 `plans/<domain>/`）整体 → 同名归档目录
- **引用同步**：所有指向被搬文件的 `plans/...` 与 `.scratch/<feature>/...` 路径必须改写——归档树内用相对路径，根文档（`README.md` / `CONTEXT.md` / `GLOSSARY.md` / ADR）用仓库根相对路径
- **索引同步**：`.scratch/archive/<年份>/README.md` 登记每个特性（PRD 链接、状态、工单数）；本文件「已完成特性」表与 `README.md` 文档索引同步改路径
- **解冻**：整个目录 `git mv` 回 `.scratch/<feature>/`，PRD/interview 回 `plans/`，再反向改写引用

**历史**：2026-12-17 全量归档 13 个特性至 `.scratch/archive/2026/`（2 个 done + 11 个冻结/早期定版），`plans/` 清空。早期产物（designs/requirements/specs）仍留在 `archive/` 对应子目录，与 `2026/<feature>/` 的 PRD 互链。

## Tickets（to-tickets）

- 一工单一文件：`.scratch/<feature-slug>/issues/NN-<slug>.md`，从 `01` 编号
- 工单头部 `Status:` 行记 triage 状态（词表见 `triage-labels.md`）；阻塞关系用 `Blocked by: NN, NN` 行
