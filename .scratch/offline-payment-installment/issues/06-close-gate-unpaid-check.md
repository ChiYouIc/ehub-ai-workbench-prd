# 06: 分期工单关闭拦截（Q24 口径）

**What to build:** 后端关闭校验按 Q24 收敛口径：分期工单请求「关闭」（status=4，单个 `PUT /task/approved/{taskId}` 与批量 `/task/approved/batch`）时——①所有期次均待付款（未付分文）→ 放行（方案填错可作废重提）；②任一期已实付且未全部付清 → 拦截，提示「分期款未付清，不能关闭」；③全部付清 → 放行。存量非分期工单（无分期表记录）不经过本校验，行为不变。现状代码事实：`validateOfflinePaymentComplete` 目前只拦「完成/通过」（status=2），**关闭（status=4）不拦**——本工单在此扩展分期关闭分支。前端在关闭按钮点击时同步提示（后端拦截为最终防线）。

**Blocked by:** 01（分期表存在才能判断付清状态）

**Status:** ready-for-agent

> 依赖与波次视图见 [map.md](../map.md)（工单/依赖变化时须同步更新该图）。

**锚点（已核对代码）：**

- 校验扩展点：`ApprovalTaskApprovedServiceImpl.validateOfflinePaymentComplete`（:150）——现仅对 `APPROVAL_TASK_RECORD_STATUS_PROCESSED` 生效，需增加 status=4（关闭）分支查分期表
- 单个入口：`ApprovalController.approved`（:307，`validateOfflinePaymentComplete` 调用 :311）
- 批量入口：`ApprovalController.batchApproved`（:320，先逐个校验再执行 :324）
- 前端关闭按钮：`ehub-web/src/views/app/approval/form.vue:417/:426`（`approved(4)`，拦截提示走后端错误回显）

**验收清单：**

- [ ] 分期工单未付分文 + 审批流中关闭：放行，工单关闭可重提新方案
- [ ] 分期工单第 1 期已实付、其余未付（在关闭窗口内）+ 关闭：后端拦截，提示「分期款未付清」
- [ ] 分期工单全部付清 + 关闭（若有窗口）：放行
- [ ] 批量关闭含未付清分期工单：整批拦截，提示定位到具体任务
- [ ] 存量非分期工单关闭：行为不变（回归）
- [ ] 普通非分期线下付款工单的「完成/通过」拦截（既有 validateOfflinePaymentComplete 逻辑）：不回退

## Comments

- 2026-10-09 发布（to-tickets 拆分轮）。Q24 口径：未付分文放行，已实付须付清。注意第 1 期 v1 完成后主工单即「已处理」，实际关闭窗口主要在审批流中；「已实付未付清」拦截主要覆盖部分期次补款完成但工单尚未结束的场景。
