# 02: 执行日志复用与工单 Markdown 组装

**What to build:** 两件事。**复用执行日志表**：托管任务**不新建表**、**不扩列**，直接复用 `ai_agent_invoke_log`（一次调用一行、`trace_id` 唯一、终态回填、token 计量——托管会话本质上就是一次 Agent 调用，只是生命周期从秒级变为分钟级）。**Markdown 组装**

**Blocked by:** 01 审批任务只读实体与工单取数

**Status:** ready-for-agent → 已完成（2026-12-21，全量编译通过，单测 15/15 通过）

> **收缩定稿（2026-12-23）**：原「复用 `ai_agent_invoke_log` + 扩 `payload` 列」已回退为**复用但不扩列**——实体字段与 DDL 列均已删除，域内入参不落库。

## 实现记录（2026-12-21）

- **DDL / 实体已在工单 01 落地**，本工单核对：`ai_agent_invoke_log` 保持原结构（**未扩 `payload` 列**，见下「收缩定稿」）；`ai_managed_task_log.sql` 不存在 ✓。
- 新增 `analysis/workorder/service/WorkOrderMarkdownAssembler`（`final` + 静态方法，纯函数，`StringBuilder` 拼装）：
  - 常量 `APP_CODE = WORK_ORDER_ANALYSIS`、`APP_KIND = BAILIAN`
  - `render(WorkOrderInput)`：一级标题 + 基本信息列表 + 七个二级板块，`## 物流信息` 下含 `### 国内物流` / `### 国际物流`
  - **实现修订 1**：整单留言与商品项留言拆为 `## 订单留言` / `## 订单商品项留言` 两个板块（原设计用「范围」列合并），`WorkOrderInput.remarks` 相应拆为 `orderRemarks` / `goodsRemarks`，取数侧按 `og_id` 分流
  - **实现修订 2**：发起人只输出 `user_id`，不输出姓名
  - **实现修订 3**：所有列表板块统一为横表（一条记录一行）：采购订单六列、订单商品七列、物流九列；轨迹并入物流表最后一列，节点按时间升序以 `<br>` 拼接
  - **实现修订 4**：订单类型 / 订单状态 / 商品状态 / 物流状态四列经 `external.tenant.enums` 转展示文案，未命中回退原值（便于排查）
  - `fileName(taskId)` → `work_order_{task_id}.md`
  - 空表格写「无」（`TextFormat.ABSENT`）并保留段落空行；`null` / 空串写「-」；单元格 `\|` 与 `<br>` 转义；时间 `yyyy-MM-dd HH:mm:ss`
- **码值枚举以 ehub 源工程为准**（非 DDL 注释）：
  - 新增 `OrdersTypeEnum`（`orders.type`：1 商品订单 / 6 备货订单，源 `ehub-tenant/Orders`）
  - 新增 `OrderGoodsStatusEnum`（`order_goods_status`：1 / 2 / 3 / 4 / 5 / 21，源 `ehub-tenant/OrdersGoods`）。**workbench 实体注释原多出 `6 初始预报 / 11 退款中 / 12 已退款`，全工程无使用，已修正**
  - 新增 `OrdersLogisticsStatusEnum`（`logistics_status`，源 `ehub-common/OrdersLogisticsStateEnum` 全部 18 个值，含 `12 运输太久 / 13 到达待取 / 14 投递失败 / -2 异常 / -22 / -33 / -88`）
  - 既有 `OrdersStatusEnum` 补 `descOf()`；字段 `nameCn` → `desc`，**删除 `i18nKey`**（无调用方），调用方 `RepurchaseAnalysisService` / `OrdersStatusEnumTest` 同步
  - 本轮新建的 `ApprovalTaskOptTypeEnum` / `ApprovalTaskStatusEnum` / `OrdersLogisticsTypeEnum` 一并统一为 `desc` + `descOf()`
- ~~新增 `analysis/workorder/vo/WorkOrderInvokePayload`（record）~~ **已删除**：审计表不引入域内入参列（见下「收缩定稿」）。
- `package-info.java`：补 Markdown 口径（含码值转换）、执行日志口径、`analysis.aiinfra` 依赖
- **单测**：`WorkOrderMarkdownAssemblerTest` 15 个用例（含 `previewFullWorkOrder` 预览，渲染结果写 `target/work_order_preview.md`），逐条覆盖验收项

## 决策溯源

- Q8：Markdown 格式，每板块一个二级标题
- Q9：不建明细表（**实现修订**：不建任何新表，复用 `ai_agent_invoke_log`）
- 评审修订（2026-12-21 第五次）：从「新建通用执行日志表」改为「复用 `ai_agent_invoke_log`」；**2026-12-23 收缩定稿：连扩列一并回退，审计表保持原结构**。
- spec D3：文件结构骨架；D6：字段映射与状态机

## 范围

**DDL**（`docs/sql/ai_agent_invoke_log.sql`，**已落地**，本工单核对即可）：在 `user_name` 之后、`request_json` 之前加一列

```sql
```


**字段映射**（工单域怎么用这张表，实现时照此填）：

| 工单域语义 | 列 | 填法 |
|---|---|---|
| 任务 ID | `id` | 主键，即 `taskId` |
| 调用链路标识 | `trace_id` | **保持原语义**：工作台生成的 traceId；回收按它回填 |
| 任务类型 | `app_code` | 常量 `WORK_ORDER_ANALYSIS` |
| 应用类别 | `app_kind` | `BAILIAN` |
| 流式 | `is_stream` | `0` |
| 终态 | `outcome` | 提交 `RUNNING`；`end_turn` → `SUCCESS`；其余终态 → `ERROR`。**枚举不扩** |
| 停止原因 | `finish_reason` | 会话 `stop_reason.type` |
| 失败原因 | `error_msg` | |
| 耗时 / token | `cost_ms` / `input_token` / `output_token` | 回收时回填 |
| 回复文本 | `response_json` | `{"text": "..."}` |

**域内入参不落库**：会话 ID 存 `response_json.extra.sessionId`；工单 ID 列表 / 时间窗由提交入口即时解析，不单独存储。

**Markdown 组装器**（工单域内），输出骨架：
- 一级标题 `# 工单 {task_id}`
- 基本信息列表：审批类型（含 `approval_id`）、采购订单 ID、发起人 ID（**只输出 `user_id`，不输出姓名**）、状态（3 → 完成 / 4 → 已拒绝）、创建时间、办结时间
- `## 表单项`：两列表格 `| 字段 | 值 |`
- `## 处理消息`：两列表格 `| 时间 | 内容 |`，按时间升序
- `## 采购订单`：六列表格 `| 订单 ID | 创建时间 | 类型 | 状态 | 客户订单 ID | 仓库 |`，一条订单一行；类型 / 状态转展示文案
- `## 订单商品`：七列表格 `| 商品 ID | 名称 | 类目 | 属性 | 数量 | 状态 | 1688 订单 ID |`，状态转展示文案
- `## 订单留言`：两列表格 `| 时间 | 内容 |`，仅整单留言（`og_id = 0`），按时间升序
- `## 订单商品项留言`：两列表格 `| 时间 | 内容 |`，仅商品项留言（`og_id != 0`），按时间升序。**（实现修订）** 整单与商品项留言是两条独立查询，分两个板块而非用「范围」列合并
- `## 物流信息`：两个三级标题 `### 国内物流` / `### 国际物流`，各一张九列表格 `| 快递单号 | 初始单号 | 快递 | 仓库 | 包裹单号 | 到货天数 | 物流状态 | 创建时间 | 轨迹 |`，一条物流记录一行；轨迹节点按时间升序以 `<br>` 拼入最后一列，物流状态转展示文案
- 文件名 `work_order_{task_id}.md`

## 约束

- 组装器是纯函数：输入一个工单，输出字符串，不碰数据库、不调平台
- 八个板块无论有无数据都输出；表格无数据时表头下一行写「无」
- **物流信息板块**：~~只输出两个三级标题，内容先留空~~ **（实现修订）** 工单 01 已实现物流取数，本工单直接渲染：国内 / 国际各一张九列横表，轨迹并入最后一列，无记录写「无」
- **码值转换**：订单类型 / 订单状态 / 商品状态 / 物流状态转展示文案，枚举口径以 ehub 源工程为准；未命中回退原值而非「-」，便于排查
- 空值（`null` / 空串）统一写「-」
- 时间格式 `yyyy-MM-dd HH:mm:ss`
- Markdown 表格单元格内的 `|` 与换行需转义
- 表中不出现 `JSON` 类型列（`request_json` / `response_json` 除外）
- 工单域对 `ai_agent_invoke_log` 的写入**不经 `AgentInvokeHook`**：Hook 的 `onStart` 是同步调用语义，且托管任务终态由回收接口触发而非回调
- 现有 `AgentInvokeLogHook` 行为不变，同步调用不写任何扩展列
- **`trace_id` 不存会话 ID**：`trace_id` 保持调用链路标识的原语义；会话 ID 存 `response_json.extra.sessionId`

## Acceptance criteria

- [x] `docs/sql/ai_agent_invoke_log.sql` 保持原结构，无 `payload` 列（2026-12-23 收缩定稿）
- [x] `AiAgentInvokeLog` 实体无域内入参字段（2026-12-23 收缩定稿）
- [x] 工单域常量 `app_code = WORK_ORDER_ANALYSIS` 已定义
- [x] ~~工单域 `payload` 结构有明确的序列化 / 反序列化入口~~ **已取消**：改为不落库（2026-12-23 收缩定稿）
- [x] `ai_managed_task_log.sql` **不存在**（确认未新建表）
- [x] 完整工单 → 输出的 Markdown 含八个二级标题，顺序为表单项 / 处理消息 / 采购订单 / 订单商品 / 订单留言 / 订单商品项留言 / 物流信息（单测 `rendersSectionsInOrder`）
- [x] 「物流信息」板块含「国内物流」「国际物流」两个三级标题
- [x] 基本信息行含审批类型名与 `approval_id`，状态 3 → 「完成」、4 → 「已拒绝」
- [x] 表单项为空 → 「表单项」板块存在且表格内为「无」
- [x] 整单留言（`og_id = 0`）与商品项留言（`og_id != 0`）分两个板块渲染，各自为两列表格（单测 `rendersRemarksInSeparateSections`、取数侧 `partitionsRemarksByOgId`）
- [x] 留言内容含 `|` 时被转义，表格列数不变
- [x] 字段值为 `null` 或空串 → 渲染为「-」
- [x] 文件名格式 `work_order_{task_id}.md`
- [x] 订单类型 / 订单状态 / 商品状态 / 物流状态渲染为展示文案，未命中回退原值（单测 `rendersCodeValuesAsText`）
- [x] 采购订单 / 物流为横表，一条记录一行；物流轨迹并入最后一列，无轨迹时写「无」（单测 `rendersOrderAsRow`、`rendersLogistics`、`rendersLogisticsWithoutTrack`）
- [x] 发起人不输出姓名，只输出 `user_id`（单测 `rendersBasicInfo`）
