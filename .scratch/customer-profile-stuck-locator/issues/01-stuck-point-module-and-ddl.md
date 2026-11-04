# 01: 卡点定位独立子模块骨架 + 卡点表 DDL + 只读实体补齐与常量

**What to build:** 为「客户卡点定位」建立一条与用户画像域**平级、独立**的后端子模块（**不并入画像包 `customerprofile`**，不改动画像表与画像池逻辑），让后续工单有一个不冲突的落点；同时把整套口径所需的「表结构 / 只读数据源 / 常量与枚举 / 术语」一次性定死，避免各实现工单各自发明命名。

- **模块分层**：沿用工程既有 `analysis/<module>` 分层（controller / service / schedule / mq / external 只读实体与 Mapper），新模块为**独立包**，与画像域同层。
- **卡点表**：按 spec「卡点表结构（最终，粒度 = 每客户一条）」建表，口径逐条对齐：表名 `ai_customer_stuck_point`；`uk_customer(customer_id)` 覆盖式 upsert 键；`stuck_types` varchar 逗号分隔多值；`risk_level` 单列 + `summary` json 整包；失败面 `run_failed`/`run_error`/`fail_count`；控制面 `run_state`；计量审计 `input_text`(text) + `model`/`input_token`/`output_token`；四个索引；**不含 `is_del`、不含 `risk_status`/`timeline_json`/`evidence_json`/`biz_date`**。
- **DDL 留痕**：落 `doc/sql/ai_customer_stuck_point.sql`（工程既有建表脚本均在此目录，DDL 不在源码内自动执行，需人工/发布环节执行）。
- **只读实体补齐**：复用现有 tenant 只读 `orders`/`orders_goods`/`orders_remark`/`purchase_after_sales_trade` 实体与 Mapper；**新增** `purchase_order_batch` / `purchase_order_batch_goods` 只读实体与 Mapper（只读、不写 tenant 库）。
- **常量收口**：`third_order_id` 有效阈值 `10000000000000`、两段 `30min` 阈值、`input_text` 字节预算 `60000`、消费重试 `3` 次、候选 SQL 分批大小（实现期定，先留常量位）——全部 v1 硬编码，集中定义一处。
- **枚举与投影契约（并行开发的硬约束）**：
  - `StuckTypeEnum`：`PAYMENT_STUCK`（付款异常）、`FULFILLMENT_STUCK`（履约异常），`stuck_types` 库内**逗号分隔字符串**（如 `PAYMENT_STUCK,FULFILLMENT_STUCK`），同时命中时两值都写、顺序固定为 PAYMENT 在前。
  - `RiskLevelEnum`：库内 `HIGH`/`MEDIUM`/`LOW`/`NONE`；LLM 侧中文「高/中/低/无」；**投影归一放在本工单产出的枚举里**（`fromChinese(String)` + `toChinese()`），04 的解析与 08 的展示都只能用它，禁止各工单各自映射。
  - `RunStateEnum`：`IDLE` / `RUNNING`。
- **术语补录**：把 GLOSSARY「客户卡点定位域」五条（卡点记录 / 付款异常 / 履约异常 / 履约风险等级 / 履约异常概览）与新包名对齐后固化为代码与文档统一用词（spec 评审结论要求「本次一并补录」）。
- **包名声明（并行开发的硬约束）**：独立包名 `com.etailerhub.ehub.ai.workbench.analysis.stuckpoint`，其下分层 `controller` / `service` / `schedule` / `mq` / `entity` / `mapper` / `vo` / `enums`；**不改** `analysis.customerprofile` 任何文件。新增 VO 统一放 `analysis.stuckpoint.vo`（本工单只建包与常量/枚举/实体/DDL，具体 VO 由 07/08 落地，避免并行冲突）。

### 共享契约（供 02–07 与前后端并行引用）

**MQ 常量与消息体（06 按此实现）**

```java
// RabbitMqConfig 新增（命名严格对齐既有形态）
public static final String STUCK_POINT_ROUTING_KEY = "analysis.customer.stuck-point";
public static final String STUCK_POINT_QUEUE        = STUCK_POINT_ROUTING_KEY + QUEUE_SUFFIX;  // .queue
public static final String STUCK_POINT_DLQ          = STUCK_POINT_ROUTING_KEY + DLQ_SUFFIX;   // .dlq

// 消息体 record —— 只承载 customerId（与工程既有 CustomerProfileAnalysisMessage 同构）
public record StuckPointMessage(Integer customerId, long submittedAt) {}
```

> **消息体只有 `customerId`**（用户确认，2026-11-04）。`source`/`bizDate`/`signals` **不进消息体**：
> - 分析窗口：消费端按当前日期推导「前一自然日」自然日窗口（对齐 spec「喂 LLM 的订单固定取候选客户最近一天」）；
> - 命中信号（A/B/AB → `stuck_types`）与 `input_text` 中的信号文本：由消费端在聚合阶段（03）**按来源表重算**，不依赖消息传递。
>
> 注：spec 表述的队列名 `ehub.ai.stuckpoint` 与工程既有「路由键即队列名」命名规则（`RabbitMqConfig` 全部按 `analysis.<对象>.<任务>`）不一致；**以本工单契约的对齐命名落库**，并在 06 的实现说明里记录该偏差，不再二次讨论。

**卡点表 DDL 主键列（05 upsert、08 查询复用同一份 DDL）**

| 列 | 类型 | 语义 |
|---|---|---|
| `id` | bigint PK auto | 主键 |
| `customer_id` | int, UNIQUE `uk_customer` | 卡点归属键（覆盖式 upsert 键） |
| `stuck_types` | varchar(16) not null | 命中类型集合（逗号分隔） |
| `risk_level` | varchar(8) null | `HIGH`/`MEDIUM`/`LOW`/`NONE` |
| `summary` | json null | `overviews` + `reading` 整包 |
| `run_failed` / `run_error` / `fail_count` | tinyint / varchar(500) / int | 失败面（降级态唯一表达） |
| `run_state` | varchar(16) not null default `IDLE` | 行级抢占 |
| `input_text` / `model` / `input_token` / `output_token` | text / varchar(64) / bigint / bigint | 计量审计 |
| `crt_time`/`crt_user`/`crt_name`/`crt_host`/`upd_time`/`upd_user`/`upd_name`/`upd_host` | datetime/varchar | 审计（沿用画像域命名） |

索引：`uk_customer`、`idx_types(stuck_types, upd_time)`、`idx_level_time(risk_level, upd_time)`、`idx_fail(run_failed, fail_count)`。

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] 新模块包独立于画像域，编译通过且不破坏既有 modulith 分层/架构约束测试
- [ ] DDL 可直接执行：表粒度 = 每客户一条，`uk_customer` 唯一；`stuck_types`/`risk_level`/`summary`/失败面/控制面/审计列齐全；四个索引到位；无逻辑删除列
- [ ] `purchase_order_batch` / `purchase_order_batch_goods` 只读实体与 Mapper 落地，且通过「external Mapper 只读」架构校验（XML/注解无写语句）
- [ ] 既有 tenant 只读实体复用到位，未新增重复实体
- [ ] 常量集中于单一来源，枚举中文/英文映射清晰且贯穿库侧写入与 LLM 投影两侧
- [ ] GLOSSARY 五条术语补录完成，与既有画像域术语不冲突
- [ ] 独立包名 `analysis.stuckpoint` 已声明；`RabbitMqConfig` 的 `STUCK_POINT_*` 常量与 `StuckPointMessage` record 签名已定稿（**仅 `customerId`**，06/07 不再改字段）
- [ ] `RiskLevelEnum` 提供中文↔英文双向投影且是唯一映射来源；`StuckTypeEnum` 与 `RunStateEnum` 语义与库内取值一致
- [ ] 卡点表 DDL 与 05 的 upsert、08 的查询共用同一份定义，无第二处 DDL
