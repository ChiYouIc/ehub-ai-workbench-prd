# 工单取数口径（记忆抽取输入侧）

Status: draft
关联：[spec.md](./spec.md) 的 M1-3「事件接入与抽取任务落库」。本文档只记录**取数口径与 SQL**，供后续拆解工单时使用；不含实现方案。

## 1. 用途

以**工单（审批任务）维度**圈定已办结的售后审批，取其表单项、消息，以及对应采购订单的商品项、留言、包裹拦截，拼成文本供后续记忆抽取使用。

## 2. 口径

| 项 | 口径 |
|---|---|
| 工单主表 | `tenant_100.approval_task_info`（别名 `ati`） |
| 工单类型 | `approval_id IN (46 物流赔偿, 47 物流查询, 48 商品补发, 49 退款申请)` |
| 关联对象 | `opt_type = 1`，`opt_id` = 采购订单 ID（`orders.id`） |
| 工单状态 | `status IN (3 完成, 4 已拒绝)`；全量状态：1 待处理 / 2 处理中 / 3 完成 / 4 已拒绝 / 5 关闭 |
| 时间窗 | 按 `ati.upd_time`（办结时间），左闭右开 |
| 库 | `tenant_100` 为采购系统库 schema；`customer_100` 为另一库（包裹拦截） |

## 3. 查询拆分原则

- **工单维度、尽量不关联表**：先查工单拿到 `opt_id`，再按 ID 列表单表批量查。
- 每张表只查一次，按 `IN` 批量取，固定 8 次查询，与工单数量无关。
- 窗口内工单多时，`IN` 列表按 500~1000 分批。
- 审批类型名称不关联 `approval_base_info`，在代码里按 `approval_id` 映射。

## 4. SQL

### 4.1 第一步：查工单

```sql
SELECT ati.id     AS task_id,
       ati.approval_id,
       ati.opt_id AS purchase_order_id,
       ati.user_id,
       ati.user_name,
       ati.status,
       ati.crt_time,
       ati.upd_time
FROM tenant_100.approval_task_info ati
WHERE ati.opt_type = 1
  AND ati.approval_id IN (46, 47, 48, 49)
  AND ati.status IN (3, 4)
  AND ati.upd_time >= '2026-11-01 00:00:00'
  AND ati.upd_time <  '2026-11-08 00:00:00';
```

### 4.2 第二步：工单子表（按 `task_id IN`）

```sql
-- 表单项填写值
SELECT task_id, item_id, item_value
FROM tenant_100.approval_task_form_item
WHERE task_id IN (:task_ids);

-- 表单项定义（field_name / type）
SELECT id, field_name, type
FROM tenant_100.approval_form_item
WHERE id IN (:item_ids);

-- 工单消息
SELECT task_id, content, crt_time
FROM tenant_100.approval_task_message
WHERE task_id IN (:task_ids)
ORDER BY task_id, crt_time;
```

### 4.3 第三步：订单侧（按 `purchase_order_id IN`）

```sql
-- 订单（同时取 customer_order_id，供包裹拦截使用）
SELECT id, crt_time, type, status, customer_order_id
FROM tenant_100.orders
WHERE id IN (:purchase_order_ids);

-- 订单商品项
SELECT id AS og_id, order_id, goods_id, goods_attr, category_name, category_en_name,
       third_order_id, goods_name, num, order_goods_status, type
FROM tenant_100.orders_goods
WHERE order_id IN (:purchase_order_ids)
ORDER BY order_id, id;

-- 订单留言（整单 og_id = 0 与商品项留言一起取，代码里按 og_id 拆分）
SELECT order_id, og_id, remark, crt_time
FROM tenant_100.orders_remark
WHERE order_id IN (:purchase_order_ids)
ORDER BY order_id, crt_time;

-- 包裹拦截（关联键是 customer_order_id，需先由 orders 取得）
SELECT customer_order_id, remark, instorage_created_on, remark_update_time,
       create_on, order_code_name
FROM customer_100.return_order
WHERE customer_order_id IN (:customer_order_ids);
```

## 5. 查询次数

| 表 | 条件 | 次数 |
|---|---|---|
| `approval_task_info` | 时间窗 + 类型 + 状态 | 1 |
| `approval_task_form_item` | `task_id IN` | 1 |
| `approval_form_item` | `id IN` | 1 |
| `approval_task_message` | `task_id IN` | 1 |
| `orders` | `id IN` | 1 |
| `orders_goods` | `order_id IN` | 1 |
| `orders_remark` | `order_id IN` | 1 |
| `return_order` | `customer_order_id IN` | 1 |

## 6. 拼装关系

```text
task (approval_task_info)
├── 表单项   approval_task_form_item.task_id → approval_form_item.id = item_id
├── 消息     approval_task_message.task_id
└── 采购订单 orders.id = task.opt_id
    ├── 商品项   orders_goods.order_id
    ├── 留言     orders_remark.order_id（og_id = 0 为整单留言，其余为商品项留言）
    └── 包裹拦截 return_order.customer_order_id = orders.customer_order_id
```

## 7. 已知口径说明

1. **包裹拦截必须两跳**：`return_order` 的关联键是 `customer_order_id`，工单只有采购订单 ID，需先查 `orders`。
2. **包裹拦截未按商品项过滤**：同一客户订单下多个采购订单共享同一批包裹拦截记录（沿用原 SQL 口径）。
3. **留言未按时间截断**：任务办结之后的留言也会被带入。若需还原当时的处理过程，`orders_remark` 加 `crt_time <= 对应工单的 upd_time`（分批时取窗口上界）。
4. **订单留言口径与工作台现有实现一致**：`FollowUpTradeQueryService`、`PurchaseLogisticsInputQueryService` 均按 `order_id IN` 查 `orders_remark`。
5. **物流信息（国内 + 国际）不在本文档定义**：取数范围**包含**订单的国内物流与国际物流信息，但表、关联键、字段均**由用户在实现时确定**，本文档不给口径。实现时补入本节。

## 7.1 本版本范围调整（2026-12-21，spec 评审）

- **砍掉包裹拦截**：`customer_100.return_order` 为跨库查询，工作台无此数据源，本版本不取（Q7）。
- **增加物流信息**：国内 + 国际物流属本版本范围，口径由用户实现时定（见第 7 节第 5 条）。
- 本版本实际取数：审批四表 + 订单三表 + **物流信息（口径待定）**，共 7 张定口径表 + 物流部分。

## 8. 待确认

| 编号 | 问题 | 影响 |
|---|---|---|
| Q1 | `opt_type = 1` 是否确为「采购订单」 | **已确认**：`TenantApprovalTaskInfo.optType` 注释为「1-采购订单, 2-充值」（2026-12-21） |
| Q2 | `return_order` 的业务含义是否就是「包裹拦截」 | 决定第 4.3 节包裹拦截查询是否成立 |
| Q3 | 是否需要处理人维度（`approval_task_record.user_id`） | 目前只有发起人 `user_id / user_name`；若记忆归属处理人需补取 |
| Q4 | 是否需要按处理人 / 客户截断留言与包裹拦截 | 见第 7 节第 2、3 条 |
| Q5 | `customer_100` 的数据源权限 | 工作台目前 tenant 库走 `@DS("tenant")` 只读，`customer_100` 需确认 |

## 9. 原始 SQL（用户 2026-11 提供，8 条多表 JOIN 版本）

原始版本为 8 条各自重复骨架 `WHERE` 的多表 JOIN 查询，已按第 3 节原则拆为单表查询。原始骨架条件：

```sql
WHERE ati.opt_type = 1
  AND ati.approval_id IN (46, 47, 48, 49)
  AND ati.status IN (3, 4)
  AND ati.upd_time BETWEEN '2026-11-01 00:00:00' AND '2026-11-08 00:00:00'
```

与拆分版的差异：

- 原版时间窗 `BETWEEN` 两端都含，拆分版改为左闭右开。
- 原版主查询未取 `approval_id`、`status`，拆分版已补上。
- 原版表单项为 `approval_task_form_item ⋈ approval_form_item`，拆分为两条单表查询。
- 原版留言分「整单（`og_id = 0`）」「商品项（JOIN `orders_goods`）」两条，拆分版合并为一条，代码里按 `og_id` 拆分。
