# 01: 分期表 DDL + 分期录入表单 + 草稿随 Redis 保存

**What to build:** 三步交付：

**① 分期表 DDL（先行交付，直接可执行）**——`tenant_100` 新表 `bill_payment_installment`，每期一行；另 `bill_payment` 主表增列承载「是否分期/期数」：

```sql
-- 20261009 线下付款分期付款：bill_payment 增加分期标识/期数两列
ALTER TABLE `tenant_100`.`bill_payment`
    ADD COLUMN `is_installment` tinyint(1) NOT NULL DEFAULT 0 COMMENT '是否分期 0=否 1=是' AFTER `pay_from`,
    ADD COLUMN `installment_count` int(11) DEFAULT NULL COMMENT '分期期数(2-12,非分期为空)' AFTER `is_installment`;

-- 2026-10-09 线下付款分期：分期方案表（每期一行）
-- 幂等：CREATE TABLE IF NOT EXISTS，可重复执行
CREATE TABLE IF NOT EXISTS `tenant_100`.`bill_payment_installment` (
    `id`                 bigint(20)    NOT NULL AUTO_INCREMENT COMMENT '主键ID',
    `task_id`            bigint(20)    DEFAULT NULL COMMENT '工单ID(approval_task.id)',
    `installment_no`     int(11)       NOT NULL COMMENT '期次号(1..N)',
    `receivable_amount`  decimal(18,2) NOT NULL COMMENT '该期应收金额(前N-1期四舍五入到分,末期补尾差)',
    `due_date`           datetime      DEFAULT NULL COMMENT '该期截止日期(第1期=预计付款时间,此后每期+30天)',
    `status`             tinyint(4)    NOT NULL DEFAULT 0 COMMENT '期次状态 0=待付款 1=已付款',
    `pay_time`           datetime      DEFAULT NULL COMMENT '实付时间(该期完成时回写)',
    `voucher_images`     text          COMMENT '该期支付凭证(JSON数组,URL列表,增量追加)',
    `related_order_no`   varchar(64)   DEFAULT NULL COMMENT '关联付款/补款单标识(交易号)',
    `crt_time`           datetime      DEFAULT NULL COMMENT '创建时间',
    `crt_user`           varchar(255)  DEFAULT NULL COMMENT '创建人ID',
    `crt_name`           varchar(255)  DEFAULT NULL COMMENT '创建人姓名',
    `crt_host`           varchar(255)  DEFAULT NULL COMMENT '创建来源主机',
    `upd_time`           datetime      DEFAULT NULL COMMENT '更新时间',
    `upd_user`           varchar(255)  DEFAULT NULL COMMENT '更新人ID',
    `upd_name`           varchar(255)  DEFAULT NULL COMMENT '更新人姓名',
    `upd_host`           varchar(255)  DEFAULT NULL COMMENT '更新来源主机',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uq_task_installment` (`task_id`, `installment_no`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='线下付款分期表(每期一行)';
```

> 落盘口径：DDL 同步追加到 `ehub/sql/updateSQL.sql`（沿用既有上线脚本管理方式，如 20260910 问卷段先例）+ 单独交付本工单执行版。表名/字段名以 `updateSQL.sql` 实际落盘为准。
>
> 实体侧对齐（2026-10-09 定稿）：`BillPayment` 新增持久化列 `is_installment` / `installment_count` + `@Transient List<BillPaymentInstallment> installments`（分期方案随表单提交、经 Redis 草稿流转，落库到分期表，不持久化到主表）；分期表实体三件套（`BillPaymentInstallment` / `Mapper` / `Biz`）已就位于 `ehub-tenant`。

**② 入口分期表单**——线下付款表单第一步（`offlineTransfer.vue`）：付款类型（`form.payWay`）选「分期」（value=2）时，在【付款】区（预计付款时间下方）展示分期栏，唯一填写项 = 分期期数（2–12）；每期金额按【收款】金额合计（`paymentAmount`）自动均分（前 N−1 期四舍五入到分、末期补尾差）；第 1 期截止 = 预计付款时间、此后每期 +30 天；分期表单只读，随期数/收款金额/预计付款时间联动刷新。付款类型非分期：不展示分期栏，行为与现状完全一致。

**③ 草稿随 Redis 保存**——勾选分期后，期数与自动生成的分期方案（每期金额/截止日期）随既有草稿链路进 Redis：`PurchaseAfterRedisComponent.saveToRedis`（5 分钟草稿）保存/恢复分期字段，刷新/断线后表单分期状态不丢；正式落库仍等工单创建回调（`saveBillPayment(optId, taskId)` 处追加分期方案落库，见下方锚点）。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

> 依赖与波次视图见 [map.md](../map.md)（工单/依赖变化时须同步更新该图）。

**锚点（已核对代码）：**

- 表单组件：`ehub-web/src/views/customer/aftersales/offlineTransfer.vue`——付款类型下拉 :200–206（`form.payWay`，选项来自 `initData.paymentWays`），预计付款时间 :220–232（`form.estimatedPayTime`）；分期栏加在预计付款时间所在 `el-row` 之后、【付款】divider 区块内
- 付款类型枚举：`ehub/ehub-common/.../util/SwitchUtil.getPaymentWayList`（:153）——number=2 = `WAY_INSTALLMENT`「分期」，复用既有字段无需新增
- 收款金额合计：同组件 `paymentAmount`（订单行 `row.paymentAmount` 汇总，均分基数）
- 草稿/防重链路：`PurchaseAfterRedisComponent.saveToRedis`（5 分钟草稿）+ `saveBillPayment(optId, taskId)`（工单创建回调落 bill_payment，分期方案落库在同链路追加）
- 回调分发：`ApprovalTaskServiceImpl:300`（`saveBillPayment` 调用点，分期落库挂同处）
- **分期落库点（2026-10-09 已核对 `/approval/task/add` 全链路）**：`ApprovalController.addApprovalTask:383` → `ApprovalServiceImpl.addApprovalTask:1337` → `ApprovalTaskServiceImpl.addApprovalTask:204`（此处 `approvalTaskInfoBiz.insert` 生成 taskId）→ `:300` OFFLINE 分支调 `saveBillPayment(optId, taskId)`。**分期方案落库挂在 `PurchaseAfterRedisComponent.saveBillPayment:328` 的 `billPaymentBiz.modify(entity)` 之后**：taskId 原生在作用域、entity 上 `isInstallment/installmentCount/installments` 齐备、同一 try 块失败即整体回滚。此时只落 `task_id`（多订单付款主表为 N 行，期次与订单无一一对应，不落 bill_payment_id；instance_id 与 task_id 同值冗余，已撤）。
- **入口复核点**：`saveToRedis:72`（即 `POST /billpayment/sava/from/redis` 落点）在 `validateBillPayment` 追加分期复核——期数 2-12、每期金额合计=收款金额、第 1 期=预计付款时间此后每期 +30 天。工单创建前拦截，优于落库时才报错。
- 提交接口：`BillPaymentController` `POST /billpayment/sava/from/redis`（期数随 BillPayment 实体扩展或另开字段提交，后端重算均分并复核）
- DDL 先例：`ehub/sql/fashion_client_survey_ddl_20260910.sql`（头部注释含目标库/幂等/回滚约定）+ `ehub/sql/updateSQL.sql`（上线增量脚本）

**验收清单：**

- [ ] DDL 在 tenant_100 可重复执行（IF NOT EXISTS），`uq_task_installment` 唯一约束生效（同工单同期次插入被拒）
- [ ] 付款类型选「分期」：分期栏出现在【付款】区预计付款时间下方；选其他类型：不出现
- [ ] 分期栏唯一可编辑项为期数（2–12）；选 1 期或 13 期被拦截
- [ ] 均分口径：收款合计 1000.00 分 3 期 → 333.33/333.33/333.34（末期补尾差）；合计严格=收款金额
- [ ] 日期口径：第 1 期 = 预计付款时间，第 2 期 = +30 天，第 3 期 = +60 天
- [ ] 分期表单只读：期数/收款金额/预计付款时间任一变动，分期预览联动刷新，无任何金额/日期可编辑入口
- [ ] 填写分期后刷新页面：草稿恢复，分期类型、期数与自动生成的分期预览不丢
- [ ] 收款金额为 0 或预计付款时间未填时提交：拦截
- [ ] 提交成功：分期表生成 N 行，状态均=待付款，凭证字段为空，金额/日期与预览一致
- [ ] 后端复核（绕过前端直接调接口）：期数越界、金额合计≠收款金额（篡改）被拒，返回具体原因
- [ ] 方案落库后重查：期数/金额/截止日与提交一致（锁定，无任何修改入口）
- [ ] 付款类型非分期：不生成分期表记录，既有链路回归无影响
- [ ] 存量非分期工单：无分期表记录，行为不变

## Comments

- 2026-10-09 发布（to-tickets 拆分轮）；同日按 Q25（表单交互简化轮）重写；同日再按用户指示拆细交付顺序：① DDL 先行（本工单内给出可执行脚本）→ ② 入口分期表单 → ③ 分期字段随既有 Redis 草稿链路保存恢复。DDL 同步追加 `ehub/sql/updateSQL.sql``。
- 2026-10-09 DDL 定稿：`bill_payment` 主表增列 `is_installment` / `installment_count`（对应实体新增字段）；分期表审计列宽对齐 `BaseEntity` 反射填充（varchar(255)），`receivable_amount` 定为 decimal(18,2)，去掉未使用的索引；同日撤 `bill_payment_id` 列（多订单付款期次与订单无一一对应）；再撤 `instance_id` 列（与 task_id 同值冗余，唯一键只留 `uq_task_installment`）。
