# 01: 审批任务只读实体与工单取数

**What to build:** 工作台能按时间窗从 tenant 库取出已办结的售后审批工单及其关联数据：工单本身的表单项与处理消息，以及对应采购订单的商品项与留言。取数按「工单维度、单表 `IN` 批量查」组织——先查工单拿到采购订单 ID，再按 ID 列表分别查各子表，不做多表 JOIN。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent → 已完成（2026-12-21，编译通过，单测 7/7 通过）

## 实现记录（2026-12-21）

- **实体与 Mapper 全部已存在**（调研遗漏，无需新建）：`TenantApprovalTaskInfo` / `TenantApprovalTaskMessage` / `TenantApprovalTaskFormItem` / `TenantApprovalFormItem` 及对应 Mapper 均在 `external.tenant`，`@DS("tenant")`。
- **`opt_type = 1` 假设已被实体注释印证**：`TenantApprovalTaskInfo.optType` 注释为「1-采购订单, 2-充值」，`work-order-query.md` 待确认 Q1 可关闭。
- 新增 `analysis.workorder`：
  - `service/WorkOrderInputQueryService`：8 次单表查询 + 按 ID 分组拼装，`@DS("tenant")`；售后审批类型枚举 `ApprovalType` 作为其**内部类**（46 / 47 / 48 / 49 → 类型名，`approvalIds()` 供 `IN` 查询）
  - `vo/WorkOrderInput`：工单输入模型，子列表默认空列表；国内 / 国际物流为 `List<LogisticsWithTrack>`（物流记录 + 轨迹节点）
  - `package-info.java`：登记「SDK 直接调用」已知边界例外，取数口径
- 新增 `external.tenant`：
  - `enums/ApprovalTaskOptTypeEnum`、`ApprovalTaskStatusEnum`、`OrdersLogisticsTypeEnum`（收口取数 SQL 中的魔法值）
  - `entity/TenantOrdersLogistics` + `mapper/TenantOrdersLogisticsMapper`（`orders_logistics` 全字段镜像）
- **物流信息已实现**：按 `orders_logistics.type` 拆国内（1）/ 国际（2），每条记录用 `tracking_number`（空则回退 `initial_tracking_number`）调 `WaresHouseServiceApi.getLogisticsInformation` 查轨迹，只取 `final_track_list` 的 `eventTime + eventThing` 按时间升序；单号为空、调用失败、无轨迹均返回空轨迹不阻断取数。
- **单测**：`WorkOrderInputQueryServiceTest`（mock 8 个 Mapper + 轨迹接口，手动注册 `TableInfo`），覆盖空窗、参数校验、正常组装、未关联订单、物流拆分与轨迹排序、轨迹降级、类型名映射。

## 决策溯源

- Q7：取数砍掉跨库包裹拦截（`customer_100.return_order`）与处理人维度，收敛为 tenant 单库 7 张表 + 物流
- Q20：`IN` 列表不分批（工单数受 7 单上限约束）
- Q27：物流信息纳入取数范围，口径由用户实现时确定
- spec D2：8 表查询顺序、条件、产出
- 取数口径：[work-order-query.md](../work-order-query.md)

## 范围

**只读实体与 Mapper**（`external.tenant` 补充，`@DS("tenant")`，`BaseMapper`）：
- 审批任务主表 `approval_task_info`：`id`、`approval_id`、`opt_type`、`opt_id`、`user_id`、`user_name`、`status`、`crt_time`、`upd_time`
- 审批表单项值 `approval_task_form_item`：`task_id`、`item_id`、`item_value`
- 审批表单项定义 `approval_form_item`：`id`、`field_name`、`type`
- 审批任务消息 `approval_task_message`：`task_id`、`content`、`crt_time`

订单、订单商品、订单留言三张表已有实体与 Mapper，直接复用。

**取数服务**（工单域内，`@DS("tenant")`），按顺序 8 次查询：
1. 审批任务主表：`opt_type = 1 AND approval_id IN (46,47,48,49) AND status IN (3,4) AND upd_time >= start AND upd_time < end`
2. 表单项值：`task_id IN (...)`
3. 表单项定义：`id IN (去重后的 item_id)`
4. 任务消息：`task_id IN (...)`，按 `crt_time, id` 升序
5. 采购订单：`id IN (去重后的 opt_id)`
6. 订单商品：`order_id IN (...)`，按 `order_id, id` 升序
7. 订单留言：`order_id IN (...)`，按 `order_id, crt_time, id` 升序
8. 订单物流：`order_id IN (...)`，按 `order_id, type, id` 升序；国内（`type = 1`）/ 国际（`type = 2`）同表一次查出，组装时拆分

**返回形态**：工单列表，每个工单挂好自己的表单项（已关联字段定义）、消息、订单、商品、留言，以及**物流信息（国内 + 国际）**。工单数 = 0 时返回空列表，不抛异常。

**物流信息（国内 + 国际）——已定口径（Q27）**：
- 表 `tenant_100.orders_logistics`，关联键 `order_id = orders.id`，按 `type` 拆国内（1）/ 国际（2）
- 每条物流记录用 `tracking_number`（空则回退 `initial_tracking_number`）调 `WaresHouseServiceApi.getLogisticsInformation(trackingNumber, sysPackageId, type=0)` 查轨迹
- 只取 `final_track_list` 的 `eventTime`（`yyyy-MM-dd HH:mm:ss`）+ `eventThing`，按时间升序；解析口径对齐 `intllogistics` 域（外层 `code=0`，内层 `data.data`）
- 单号为空、调用失败、无轨迹均返回空轨迹，不阻断取数

**类型名映射**：`approval_id` → 46 物流赔偿 / 47 物流查询 / 48 商品补发 / 49 退款申请，代码内枚举（`WorkOrderInputQueryService.ApprovalType` 内部类），不关联 `approval_base_info`。

## 约束

- 只读：新 Mapper 不出现写方法
- 新实体放 `external.tenant.entity`，命名对齐现有（`Tenant` 前缀），`@TableName` 不带库前缀
- 状态枚举值（`status` 1 待处理 / 2 处理中 / 3 完成 / 4 已拒绝 / 5 关闭）在实体注释中标明
- 取数服务一个方法搞定 8 次查询，内部按工单 ID 分组拼装
- 时间窗左闭右开，入参 `LocalDateTime`
- 已知假设：`opt_type = 1` 等于「采购订单」，在服务 Javadoc 中标注为假设
- 不使用三目运算；`LambdaQueryWrapper` 先赋局部变量再传 `select`；魔法值收枚举

## Acceptance criteria

- [x] 四个实体与 Mapper 存在，`@DS("tenant")`（**已存在，无需新建**）
- [x] 时间窗内 N 个工单 → 返回 N 个工单，每个工单的 `opt_id`、`approval_id`、发起人、状态、时间正确（单测 `assemblesWorkOrderWithChildren`）
- [x] 表单项值与定义正确关联：返回的每个表单项含 `field_name` 与 `item_value`（单测 `assemblesWorkOrderWithChildren`）
- [x] 消息按 `crt_time` 升序挂在对应工单下（单测 `assemblesWorkOrderWithChildren`）
- [x] 商品与留言按 `order_id` 挂在对应工单下（单测 `assemblesWorkOrderWithChildren`）
- [x] 时间窗内无工单 → 返回空列表，不抛异常，且不查任何子表（单测 `emptyWindowReturnsEmptyWithoutTouchingSubTables`）
- [x] 类型名映射：46 → 物流赔偿、47 → 物流查询、48 → 商品补发、49 → 退款申请（单测 `approvalTypeMapping`）
- [x] 国内 / 国际物流按 `type` 拆分，轨迹按时间升序；轨迹查询失败不阻断取数（单测 `splitsDomesticAndIntlLogisticsWithSortedTrack`、`trackFailureDegradesToEmptyTrack`）
- [x] 工单未关联订单时订单侧全部为空，不查订单表（单测 `taskWithoutOrderLeavesOrderSideEmpty`）
