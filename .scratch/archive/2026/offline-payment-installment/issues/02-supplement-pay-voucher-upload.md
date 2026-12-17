# 02: 补款流程新增凭证上传环节

**What to build:** 既有供应商补款审批（supplierSupplementPay）增加「支付凭证上传」表单项，凭证作为补款单数据随审批表单落库。分期来源的补款（第 2…N 期付款）凭证**必传**：无凭证提交被拒；普通补款（非分期来源）不强制，保持既有行为。本工单只做「补款链路能传凭证并落库」，凭证如何增量同步到线下付款表、如何回写分期期次在 05 处理。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

> 依赖与波次视图见 [map.md](../map.md)（工单/依赖变化时须同步更新该图）。

**锚点（已核对代码）：**

- 补款表单：`ehub-web/src/views/app/approval/form.vue`（审批表单按配置渲染，补款凭证项加入表单配置；taskCustomComponent 分支渲染参照 `ApprovedTaskCustomComponent.java:35` `SUPPLIER_SUPPLEMENT_PAY = "supplierSupplementPay"`）
- 补款提交（前端壳）：`ehub-web/src/views/customer/aftersales/supplierSupplementPay.vue`（只是路由跳转到审批表单页，真正表单在 form.vue）
- 表单项收集：`ApprovedTaskSupplierPayComponent.buildInfo`（按 fieldName 收集 amount/quantity/productUrl/reason，需新增凭证 fieldName 分支）
- 落库执行：`ApprovedTaskSupplierPayComponent.execute` → `specialReimbursementOrderService.saveSpecialReimbursement(dto)`（凭证随 dto 扩展落库）

**验收清单：**

- [ ] 发起补款：表单出现「支付凭证」上传项，可上传图片并预览
- [ ] 分期来源补款不传凭证提交：被拒，提示需上传凭证
- [ ] 普通补款（非分期）不传凭证：提交成功，行为与现状一致（回归）
- [ ] 补款审批通过：凭证随补款单落库，可查
- [ ] 凭证 fieldName 分支在 buildInfo 中正确收集（与 amount/reason 同层，不破坏既有字段）

## Comments

- 2026-10-09 发布（to-tickets 拆分轮）。与 01 并行无依赖；05 依赖本工单的凭证链路。
