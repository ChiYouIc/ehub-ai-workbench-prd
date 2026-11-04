# 04: 第 1 期核销（v1 完成链路绑定期次）

**What to build:** 分期工单第 1 期走既有 v1 手动完成链路（billPaymentComplete），改造点：完成时校验实付金额 = 第 1 期应收金额（一期一核销，Q10），完成后将分期表第 1 期回写为已付款——记录实付时间、该期支付凭证、关联付款单标识（新交易号）。凭证双写的前半段：第 1 期凭证随 v1 流程自然落 bill_payment（既有行为，billImages 整体写入），再关联到分期表第 1 期行。分期工单在 v1 完成弹窗中凭证必传（既有 v1 已要求，确认不放松）。注意：v1 末尾将工单置「已处理」——分期工单第 1 期付完后主工单照常结束，后续期次凭分期表 + 补款流程继续（Q24 口径下关闭窗口在此之前，工单结束后无关闭操作）。

**Blocked by:** 03（付款入口就位才能触发完成链路）

**Status:** ready-for-agent

> 依赖与波次视图见 [map.md](../map.md)（工单/依赖变化时须同步更新该图）。

**锚点（已核对代码）：**

- v1 完成入口：`BillPaymentServiceImpl.billPaymentComplete`（:133，循环内 `v.setBillImages(data.getBillImages())` :163 —— 第 1 期凭证整体写入 bill_payment，此处同步写分期表第 1 期行）
- 回写时机：`billPaymentComplete` 末尾 `approvalTaskApprovedService.approved(taskId, PROCESSED, null, false)`（:181）前后皆可，同事务内
- 金额校验：完成弹窗实付金额 vs 分期表第 1 期应收，不等则拦截
- 关闭校验联动：`validateOfflinePaymentComplete`（`ApprovalTaskApprovedServiceImpl:150`）只拦「完成/通过」不拦关闭——分期关闭拦截在 06 单独处理

**验收清单：**

- [ ] 第 1 期付款完成（实付=第 1 期应收）：bill_payment 落凭证+备注+新交易号（既有行为不回退）；分期表第 1 期 → 已付款，实付时间/凭证/关联单据号正确
- [ ] 实付金额 ≠ 第 1 期应收：完成被拦截，提示金额不符
- [ ] 第 1 期完成后：已付合计 = 第 1 期应收；下一笔付款时间/金额指向第 2 期（若有）
- [ ] 非分期工单 v1 完成：行为与现状完全一致（回归，不误触发分期回写）
- [ ] 分期表无记录但工单存在的边界（历史单）：v1 完成不报错不回写

## Comments

- 2026-10-09 发布（to-tickets 拆分轮）。「已处理」后的续期不依赖主工单在审批流中——分期表独立于工单状态可查可发起。
