# Spec: 用户画像增加付款异常与履约异常（卡点定位）

Status: ready-for-agent
Source PRD: `plans/customer-profile-stuck-locator-prd.md`（v1.6，2026-11-04）
决策溯源: `plans/customer-profile-stuck-locator-interview.md`（D1–D27）
Created: 2026-11-04
Reviewed: 2026-11-04（全量交互式评审，结论见「评审结论」节）
工单与契约: `issues/01–09-*.md`、并行声明桥梁 `contract.md`（前后端/跨工单冻结字段与路径）
Workspace: 后端 `C:\Users\22595\etailerhub-workspace\ehub-dev\ehub-ai-workbench`（独立子模块包名 `com.etailerhub.ehub.ai.workbench.analysis.stuckpoint`）/ 前端 `C:\Users\22595\etailerhub-workspace\ehub-web`（画像页 `src/views/ai/expert/customerProfile/`，`fulfillment.vue` 已存在）/ `C:\Users\22595\etailerhub-workspace\ehub-ai-workbench-prd`（本 spec）

## Problem Statement
业务/采购侧需要在**用户画像页**直接看到客户的**采购端履约风险**（付款后采购是否响应下单、下单后是否完成付款），快速定位卡点。目前这类判断靠运营手工翻 `orders` / `orders_goods` / `purchase_order_batch` / `purchase_order_batch_goods` 拼出候选客户，效率低、口径不统一、无法按客户维度聚合。核心目标：两段履约时效均 100% 在 30 分钟内完成——客户付款后 30 分钟内采购响应接单并完成采购下单；采购下单后 30 分钟内完成采购付款、与供应商达成交易。

> 范围锚点：本 spec 基于 TAPD 评论区两条评论（范围）+ 用户 2026-11-04 提供的两条候选取数 SQL（口径），核心目的为**分析客户在采购端的履约风险**。链路不是「照 SQL 硬算异常清单」，而是：**① 用候选 SQL 筛出候选客户 ID → ② 按客户聚合最近一天订单信息 → ③ 喂 LLM 做履约风险分析 → ④ 结构化落库 + 列表/详情展示**。需求正文的 AI 驱动/卡点定位/售前售中售后/抽样试跑不在范围内（见 PRD Out of Scope）；会议纪要中「新客户未下单分析模块」「转化分析+颜色标识」亦不在范围内。

## Solution

在 `ehub-ai-workbench` 新增「客户卡点定位」子模块，核心链路为**筛客户 → 聚合最近一天订单 → LLM 履约风险分析 → 落库**：
1. **筛候选客户**：执行用户提供的两条 SQL（SQL-A/SQL-B），取 `distinct customer_id` 的并集作为候选客户集合；30 分钟两段阈值仅在 SQL-B 中作为命中条件之一，**超时≠异常结论**。
2. **聚合 LLM 输入**：按候选客户逐个拉取**该客户最近一天（业务日自然日）**的订单信息，组装为**纯文本 Markdown 上下文**（不是 JSON）。
3. **LLM 分析**：对每个客户输出**履约风险等级 + 最相关的「履约异常概览」因子（1–5 条）+ 简短线索速读**，并记录 model/token 审计；失败走降级。客户信息（转化阶段/DS经验/预算/月订单量/细分市场/最近登录等）**不喂 LLM**，由 DB 直查。
4. **落库与展示**：写入独立表 `ai_customer_stuck_point`（**粒度 = 每客户一条**，覆盖式 upsert by `customer_id`；命中付款/履约任一即入表），提供「按客户查卡点详情」「分页列表」两个查询接口，以及「指定客户分析」按客户重算（单次调用也走 MQ，v1 唯一人工入口）。`ehub-web` 现有用户画像页（`src/views/ai/expert/customerProfile/`）用**已有 `fulfillment.vue`** 把付款异常与履约异常合并在同一列表展示（不做多 tab 页签），以「风险等级」列区分并支持筛选，明细可下钻 LLM 风险结论。**v1 不做时间节点轨迹**（2026-11-05 需求方决策删除 timeline）。

**异常建模**：统一抽象为「**客户**卡点记录」——付款异常（客户已付款，且无采购记录或采购时效 >30min）与履约异常（采购已下单，但未付款或付款超时 >30min）两种类型；**表粒度 = 每客户一条**，命中任一即入表，按 `customer_id` 覆盖式 upsert；**是否确认为异常由 LLM 结合最近一天订单上下文判定**（信号只负责入池）。**候选口径（付款/履约）只在服务端区分与日志留痕，不落库、不出接口、不做列表筛选**（2026-11-05 需求方决策删除 `stuck_types`）。

## User Stories

1. As a 采购运营, I want 在用户画像页看到指定客户的付款异常与履约异常记录, so that 我能判断该客户是否付款后采购未下单、或下单后采购未付款
2. As a 采购运营, I want 看到 LLM 给出的该客户**履约风险等级 + 最相关的 1-5 条「履约异常概览」因子 + 简短线索速读**, so that 我能直接判断而非自行翻表
3. As a 采购运营, I want 看到异常涉及的交易号/订单号/客户 ID, so that 我能跳转下游系统核实
4. As a 采购运营, I want 按风险等级（高/中/低/无）筛选客户, so that 我能批量定位异常客户
5. As a 采购运营, I want 看到异常是否涉及 POD 商品（特殊定制款）/协议价等工单类型及要密等状态, so that 我能判断异常性质
6. As a 系统管理者, I want 卡点计算有明确候选取数口径与两段 30 分钟阈值（付款→下单、下单→付款）并可追溯, so that 跨团队口径一致
7. As a 系统管理者, I want 卡点数据与画像数据隔离存储, so that 互不干扰、独立演进
8. As a 系统管理者, I want 同一客户的卡点重复计算只保留最新态, so that 不会出现重复/过期异常
9. As a 系统管理者, I want 并发触发计算时不会重复计算同一客户, so that 算力不被浪费

## Implementation Decisions

> 来源标注见 PRD 决策 1–22 与 interview D1–D27；本节只写**实现约束与口径**。
> 工程路径与落点（后端/前端/本 PRD 仓库）**统一声明在 [contract.md §0](../contract.md)**，不在此重复。

### 模块与分层

- 后端在 `ehub-ai-workbench` 新增独立子模块，包名 **`analysis.stuckpoint`**（与画像域 `analysis.customerprofile`、监控域 `analysis.intllogistics` 同层，**不并入画像包**），沿用现有 `analysis/<module>` 分层：controller / service / schedule / mq / entity / mapper / vo / enums。
- 数据源分两类：
  - **本服务库**（写）：卡点表 `ai_customer_stuck_point`
  - **tenant 库**（只读，`@DS("tenant")`）：`orders`、`orders_goods`、`purchase_order_batch`、`purchase_order_batch_goods`（筛客 + 聚合主表）；`purchase_after_sales_trade`、`orders_remark`（辅助特征，非筛客条件）
- **现有工程已有** `TenantPurchaseAfterSalesTrade`、`TenantOrdersRemark`、`TenantOrders`、`TenantOrdersGoods` 只读实体/mapper（`external/tenant` 装配到采购系统库），**可直接复用**；**缺 `PurchaseOrderBatch`/`PurchaseOrderBatchGoods` 实体与 Mapper**，需新增（只读）。

### 卡点表结构（最终，粒度 = 每客户一条）

- **表粒度 = 每客户一条**（键：`customer_id` UNIQUE），客户命中「付款异常 / 履约异常」两段时任一即入表；**不做** `(customer_id, stuck_type)` 双行。
- 订单/采购/工单等**事实不落本表**——展示与追溯所需事实由查询**直查来源表**组装，不列在本表。**候选口径（付款/履约）不落本表**（2026-11-05 需求方决策删除 `stuck_types`）。
- **不设客户级冗余展示列**（最近付款时间/耗时/订单数/POD·要密数/工单类型集合等）：v1 **不实现**（2026-11-05 需求方决策从 VO 移除；原设计为查询时直查来源表组装，现直接砍掉该组字段）。
- **LLM 结论列**：
  - **查询字段单独建列**：`risk_level`（HIGH / MEDIUM / LOW / NONE，列表筛选/着色）
  - **其余整包入 `summary`（json）**：`overviews`（1-5 条概览因子）、`reading`（简短线索速读）等 LLM 其余输出全部序列化进 `summary`；前端「履约异常概览/线索速读」从 `summary` 解析（解析失败仅告警，不阻断）
  - **结论状态不设独立列**：LLM 降级态由失败面 `run_failed`/`run_error`/`fail_count` 表达（结论列保持上一次成功态，清空即视为本次未产出结论）
- **时间节点轨迹不做**（2026-11-05 需求方决策删除）：v1 详情只给三段（客户信息 + overviews + reading）。原设计为「详情查询直查来源表组装」的 7 类事件轨迹（下单/工单/付款/采购付款/确认/备注）**不实现**，相关 VO/枚举字段一并删除。
- **候选信号所属日不落本表**：候选取数窗的 `bizDate` 仅作候选 SQL 的取数窗口参数（只入 MQ 消息体）；列表时间范围筛选按 `upd_time` 判定。
- **计量审计**（对齐 `ai_monitor_intl_logistics_analysis`：`input_text` + token 三件套）：`input_text`（LLM 输入存档：该客户最近一天订单聚合，**纯文本 Markdown**，`text` 类型）、`model`、`input_token`、`output_token`
- **客户信息不入卡点表/LLM**：转化阶段、DS 经验、周广告预算、月订单量、细分市场、最近登录等**由 DB 直查**，查询详情时按 `customer_id` 关联 `customer`/`customer_extend` 组装（与画像详情同模式），LLM 与 `input_text` 均不含这些字段。
- 控制面：`run_state`（IDLE/RUNNING，行级抢占）、`run_failed`、`run_error`、`fail_count`
- 时间列：`crt_time` / `upd_time`（仅时间戳，数据均由定时任务产出，创建人/更新人无业务意义；2026-11-05 决策）
- 索引：`uk_customer(customer_id)`（覆盖式 upsert 键）、`idx_level_time(risk_level, upd_time)`（风险等级筛选 + 最近分析在前）、`idx_fail(run_failed, fail_count)`
- **不使用逻辑删除**：表内不设 `is_del`，删除语义由物理删除或覆盖式 upsert 承担。

**最终建表结构（粒度 = 每客户一条，对齐画像域/监控域 DDL 约定）**：
```sql
CREATE TABLE `ai_customer_stuck_point` (
    `id`                bigint       NOT NULL AUTO_INCREMENT COMMENT '主键id',
    `customer_id`       int          NOT NULL COMMENT '平台客户ID（卡点归属键，PII 不入链路）',
    -- LLM 数据面：查询字段单独建列，其余整包入 summary
    `risk_level`        varchar(8)   DEFAULT NULL COMMENT '履约风险等级（查询字段）：HIGH / MEDIUM / LOW / NONE',
    `summary`           json         DEFAULT NULL COMMENT 'LLM 其余输出整包：overviews(1-5条概览因子)/reading(简短线索速读)等',
    -- 失败面（失败仅回写此区；降级态由失败面表达，结论列保持上一次成功态）
    `run_failed`        tinyint      NOT NULL DEFAULT 0 COMMENT '最近一次失败：0成功 1失败',
    `run_error`         varchar(500) DEFAULT NULL COMMENT '失败原因摘要',
    `fail_count`        int          NOT NULL DEFAULT 0 COMMENT '连续失败计数（成功清零，超阈值熔断）',
    -- 控制面（行级抢占）
    `run_state`         varchar(16)  NOT NULL DEFAULT 'IDLE' COMMENT 'IDLE / RUNNING：单语句原子 UPDATE 抢占',
    -- 计量审计（对齐 ai_monitor_intl_logistics_analysis：input_text + token 三件套）
    `input_text`        text         DEFAULT NULL COMMENT 'LLM 输入存档：该客户最近一天订单聚合（纯文本 Markdown）',
    `model`             varchar(64)  DEFAULT NULL COMMENT '分析所用模型',
    `input_token`       bigint       DEFAULT NULL COMMENT '输入 token',
    `output_token`      bigint       DEFAULT NULL COMMENT '输出 token',
    -- 时间戳（仅 crt_time / upd_time：数据均由定时任务产出，创建人/更新人无业务意义）
    `crt_time`          datetime     NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
    `upd_time`          datetime     NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
    PRIMARY KEY (`id`),
    UNIQUE KEY `uk_customer` (`customer_id`) COMMENT '覆盖式 upsert 键：每客户只留最新',
    KEY `idx_level_time` (`risk_level`, `upd_time`) COMMENT '列表筛选（风险等级 + 最近分析在前）',
    KEY `idx_fail` (`run_failed`, `fail_count`) COMMENT '失败面观测与对账'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='AI 客户卡点记录（每客户最新一条，含付款/履约异常与 LLM 风险结论）';
```

### 候选客户筛选（第一步：只产出候选客户 ID）

**目标**：用用户 2026-11-04 提供的两条 SQL 筛出候选客户 ID 集合；**只取 `customer_id`、按客户去重**，不预判异常；命中候选后由第三步 LLM 结合订单上下文判定风险。

**SQL-A（信号 A：客户付款，采购未下单或采购异常）**（`orders` INNER JOIN `orders_goods`）：
```sql
select distinct o.customer_id
from tenant_100.orders o
         inner join tenant_100.orders_goods og on og.order_id = o.id
where o.crt_time between :dayStart and :dayEnd
  and (og.third_order_id is null or og.third_order_id < 10000000000000);
```
- 命中条件：交易号 `og.third_order_id` 为 `null` 或 `< 10000000000000`（未生成正式采购单/虚拟号）——即**无有效采购记录**。阈值 `10000000000000` 为 **v1 硬编码常量**（评审确认），不设配置项。
- 扫描对象：`o.crt_time`（订单创建时间）落在当天窗口。
- **窗口 = 前一自然日 00:00:00 ~ 23:59:59，左闭右开 `[dayStart, dayEnd)`**（评审确认：候选窗口只有 24 小时；原「近 60 天」作废）。

**SQL-B（信号 B：采购下单未付款或超时付款）**（`purchase_order_batch` INNER JOIN `purchase_order_batch_goods` INNER JOIN `orders`）：
```sql
select distinct o.customer_id
from tenant_100.purchase_order_batch pob
         inner join tenant_100.purchase_order_batch_goods pobg ON pobg.batch_id = pob.id
         inner join tenant_100.orders o ON pobg.order_id = o.id
where pob.crt_time between :dayStart and :dayEnd
  and (TIMESTAMPDIFF(MINUTE, o.crt_time, pob.crt_time) > 30
       or pob.payment_time is null
       or TIMESTAMPDIFF(MINUTE, pob.crt_time, pob.payment_time) > 30);
```
- 命中条件（任一）：① 订单创建 → 采购下单 > 30min（超时下单）；② 采购下单后未付款（`payment_time is null`）；③ 采购下单 → 采购付款 > 30min（超时付款）。
- 语义对齐：**履约异常 = 采购已下单，但未付款或付款超时 >30min**（②③），辅以①超时下单；不再表述为「未进入付款成功/取消终态」。
- 扫描对象：`pob.crt_time`（采购下单时间）落在当天窗口。

**候选集合并（会用）**：
- 候选客户 = `SQL-A ∪ SQL-B` 的 `customer_id` 去重集合；记录该客户命中的信号（A/B/AB），供聚合与 LLM 输入（Markdown 文本）使用。
- 信号语义对齐业务：**「无采购记录，或采购时效 > 30min」任一即入候选**——SQL-A 覆盖「无采购记录」，SQL-B 覆盖「采购时效 > 30min（超时下单/超时付款）」与「下单后未付款」。
- 两条 SQL 均自然 `distinct customer_id`，不依赖应用层去重。
- 工程实现：直接读取**采购系统数据库**（SQL 中的 `tenant_100` 即该库的 schema 名称，与租户无关）；按现有 `external/<source>` 只读直连模式落地。
- 参数化：`dayStart`/`dayEnd` 由调度传入，左闭右开 `[dayStart, dayEnd)`，禁止硬编码日期；两段 `30min` 阈值与 `third_order_id` 阈值同为 v1 硬编码常量（评审确认）。

### 最近一天订单聚合（第二步：构造 LLM 输入）

对候选客户集合，逐个拉取**该客户最近一天（业务日自然日 00:00:00 ~ 23:59:59，评审确认）**的订单信息并聚合。即每个候选客户产出一个独立的 LLM 输入上下文（**纯文本 Markdown**，不跨客户合并）。

**输入内容（会用）**：
- 客户标识：`customer_id`（及平台标识，不含 PII）
- 命中的候选信号：`signalA`（订单付款但 `third_order_id` 为 null 或 < 10000000000000）、`signalB`（超时下单 / 未付款 / 超时付款），及对应命中订单
- 该客户最近一天订单头：`order_id`、`third_order_id`、订单创建时间 `o.crt_time`、付款时间、订单金额、当前状态、**商品形态（是否含 POD —— 订单商品类型，特殊定制款）**
- 采购动作：`purchase_order_batch` 的下单时间 `pob.crt_time`、付款时间 `pob.payment_time`、批次状态（`pob.status`）、采购员 `pob.orderer_id`；**要密等业务状态**与 POD 商品形态一并纳入分析物料
- 异常工单（辅助字段，非筛客条件）：`purchase_after_sales_trade` 的 `abnormal_type`（50/51/52）、`crt_time`、`handler_id`
- 备注轨迹（辅助字段，非筛客条件）：`orders_remark` 中「付款成功 / 可以正常付款 / 取消交易成功」及原因、`crt_time`、`crt_user`
- 候选信号摘要：命中信号 A/B、对应时间差

**组装约束**：
- 时间窗固定「最近一天」= **业务日自然日 00:00:00 ~ 23:59:59**（评审确认），只取落在窗口内的订单；窗口外订单不喂 LLM、不参与本次结论。
- 按客户聚合、按订单/事件排序；单客户输入须按**字节预算 60000 字节**裁剪（评审确认，`text` 上限 65,535 字节留余量），超出时按「最近优先」截断并在 `input_text` 顶部记录裁剪标记；截断须落在字符边界（utf8mb4 中文 3 字节/字），不得截出半个字符。
- **上下文格式 = 纯文本 Markdown（会用）**：直接以 Markdown 文本（标题 + 列表/表格）提交给 LLM，**不使用 JSON**；字段名与单位在文本中固定书写（分钟、ISO 时间），保证可读与可复现。
- **LLM 输出结构需稳定可解析**（字段名与单位固定），便于后端解析入库。

**上下文 Markdown 骨架（字段为建议，最终以实现评审为准）**：
```markdown
# 客户采购端履约风险分析

- 客户ID: 123456
- 分析窗口: 2026-11-03 00:00:00 ~ 2026-11-03 23:59:59（业务日自然日）
- 命中候选信号: A（付款后无有效采购记录）、B（采购下单未付款/超时）

## 订单 1

- 交易号: 101000000001
- 订单号: 202611040001
- 下单时间: 2026-11-04 09:12:00
- 付款时间: 2026-11-04 09:15:00
- 订单状态: 已付款
- 含 POD 商品（特殊定制款）: 是
- 要密状态: 要密

### 采购批次

- 采购员: 10023；下单时间: 2026-11-04 09:40:00；付款时间: -；批次状态: 2
- 下单耗时: 25 分钟（未超 30 分钟）；付款耗时: 未付款

### 异常工单

- 类型: 50；时间: 2026-11-04 10:05:00；处理人: 10088

### 备注轨迹

- 2026-11-04 09:15:00 | 付款成功 | 操作人: system
- 2026-11-04 09:30:00 | 可以正常付款 | 操作人: 张三
```

### LLM 履约风险分析（第三步）

- 调用形态：**「定时任务 → MQ → 消费者」三段式**（会用）——定时任务每天只负责跑候选客户 ID 并发 MQ；**异步消费者**逐客户：聚合最近一天订单 → 组 `input_text` → 调 LLM → upsert 落库；单客户一次调用，**请求体为该客户的纯文本 Markdown 上下文**，返回结构化结论（JSON）。不再由定时任务在进程内串行调 LLM。
- **消费者复用**：以下两种触发**共用同一消费者**（计算链路一致，仅入口不同）——① 每日定时任务扫出的候选客户；② 指定客户分析接口（「按客户调用」，单次调用也走 MQ，不进程内直调 LLM，评审确认）。**v1 不做按日期补跑入口**（评审确认：只留按客户调用能力）。
- 提示目标（会用）：评估该客户**在采购端的履约风险**——采购是否及时响应并下单、是否及时完成采购付款、是否可能影响供应商发货；输出**履约风险等级 + 最相关的概览因子 + 简短线索速读**。
- **提示词形态**：system 只给角色/输出格式约束，user 消息**仅放纯文本 Markdown 客户上下文**（上下文即输入本体，落库为 `input_text`，不再做 JSON 包装）；**不喂客户档案/问卷类信息**（那些由 DB 直查展示）。**提示词模板由需求方提供**；定稿文本见 [prompt-customer_stuck_point.md](./prompt-customer_stuck_point.md)（归档 2026-11-06：输出拆为 `paymentOverviews`/`fulfillmentOverviews` 两段；**风险判定不写显式口径**，riskLevel 与因子由 LLM 自行判断）。
- **模型**：沿用工程现有默认模型，不为本模块单独选型（评审确认）。
- **结构化输出 schema（会用，2026-11-06 需求方决策：概览拆为付款/履约两段分开输出）**：
```json
{
  "riskLevel": "高 | 中 | 低 | 无",
  "paymentOverviews": [
    { "factor": "付款超时主因", "detail": "超30min未下单: 5 单", "reason": "换采多·业务付款慢" }
  ],
  "fulfillmentOverviews": [
    { "factor": "POD定制·业务购缓", "detail": "超30min未付款占比: 86%, 样本 43 单", "reason": "换采多·业务付款慢" }
  ],
  "reading": "简短线索速读（≤300字，采购端视角：卡点判断 + 1-2 个最相关信号 + 建议关注点）"
}
```
> **概览拆段背景（2026-11-06 需求方决策）**：原单 `overviews` 笼统混合付款异常与履约异常，无法区分卡点段。现拆为两段：
> - `paymentOverviews`（付款异常概览）：客户已付款但采购端无有效采购记录或响应超时（>30min），定义见 GLOSSARY「付款异常」；
> - `fulfillmentOverviews`（履约异常概览）：采购已下单但未付款或付款超时（>30min），定义见 GLOSSARY「履约异常」；
> - **两段各自 0–5 条**（0 条即该段无卡点，回空数组）；单段越界 v1 **不裁剪、不补足**，如实写入并在解析告警中记录条数。
> - **不输出 `stuckType`**：表/结论粒度为**每客户一条**，候选口径只在服务端区分（不落库、不出接口），不再让 LLM 逐类型输出。完整示例：
```json
{
  "riskLevel": "高",
  "paymentOverviews": [
    { "factor": "付款超时主因", "detail": "超30min未下单: 5 单", "reason": "换采多·业务付款慢" }
  ],
  "fulfillmentOverviews": [
    { "factor": "POD定制·业务购缓", "detail": "超30min未付款占比: 86%, 样本 43 单", "reason": "换采多·业务付款慢" },
    { "factor": "付款超时主因", "detail": "超30min订单占比: 86%, 样本 43 单" },
    { "factor": "换采频率", "detail": "平均 2.1 次/单", "reason": "主因: 供应商无货（占换采 58%）" }
  ],
  "reading": "客户位于加拿大魁北克省... 主要信息缺口在于 DS 经验未提供。"
}
```
> **落库拆分规则**：`riskLevel` → 单列 `risk_level`（客户级总评，查询字段，映射 `HIGH/MEDIUM/LOW/NONE`）；`paymentOverviews` + `fulfillmentOverviews` + `reading` + 其余字段 → 整包序列化进 **`summary`（json）**（唯一事实源）。
- **字段语义与UI映射（会用）**：
  - `riskLevel`：枚举 **`HIGH` / `MEDIUM` / `LOW` / `NONE`**（2026-11-06 需求方 prompt 定稿：LLM 直接输出英文枚举，与库/接口一致，不再用中文枚举做中转）；落库于单列 `risk_level`
  - `paymentOverviews` / `fulfillmentOverviews`：**各段 0–5 条**（2026-11-06 需求方决策拆段）；按相关度降序；每条 `factor`=因子名（简短中文）、`detail`=量化/关键事实、`reason`=成因（可选）；分别对应详情页「付款异常概览」「履约异常概览」两张卡片（如 `factor=付款超时主因 / detail=超30min未下单: 5 单 / reason=换采多·业务付款慢`）
  - `reading`：**简短**线索速读，≤300 字，采购端视角；对应详情页「线索速读」卡片
  - **落库**：`paymentOverviews`/`fulfillmentOverviews`/`reading` 不单独建列，整包入 **`summary`（json）**；仅 `riskLevel` → 单列 `risk_level`（客户级总评，候选口径不落库、不出接口，2026-11-05 决策删除 `stuck_types`）
  - **不输出**客户信息（转化阶段/DS经验/预算/细分市场/最近登录等）——DB 直查
- **因子来源（会用）**：`factor` 由 LLM 基于输入的订单/采购事实**自行分析归纳**，不预设候选信号枚举、不做因子白名单（2026-11-06 需求方决策；提示词不再列候选信号），不得虚构；解析侧只做非空与长度校验。
- **降级**：LLM 超时/失败/输出不可解析时，回写失败面 `run_failed=1` + `run_error` + `fail_count` 累加，**不覆盖上一次成功结论**（`risk_level`/`summary` 保持原值，清空即视为本次未产出结论），列表仍可展示，不阻断任务（沿用画像域 `success=false` 只回写 run_* 状态模式）。
- **请求体**：`input_text` 原文（纯文本 Markdown，非 JSON）作为 LLM 输入直传；模型侧不再要求额外的结构化包装。
- **审计**：记录 `model` / `input_token` / `output_token`；**v1 不扩展 `cost` / `trace_id`**（评审确认，工程现状未启用）。
- **时区**：统一按库内存放时间（`LocalDateTime`），窗口比较在同一时区下进行；不做跨时区换算（海外备货订单的展示时间沿用库内原值）。
- **候选信号取数窗**：**候选窗口 = 前一自然日 24h**（评审确认，原「近 60 天」作废）；**喂 LLM 的订单固定取候选客户最近一天（业务日自然日）**，窗口外不重复计算、不删除（保留最新态）。

### 触发与调度

- **定时任务按天跑（会用）**：每天 **02:00** 跑一次，扫**前一天**的候选客户。窗口 = 前一自然日 `00:00:00 ~ 23:59:59`，左闭右开 `[dayStart, dayEnd)`（评审确认）。
  - 定时任务**只做两件事**：① 用候选 SQL-A/B 扫前一天的 `o.crt_time` / `pob.crt_time` 产候选客户；② 逐客户发 MQ 消息（消息体**仅含 `customerId`**，触发来源 / 候选窗口 / 命中信号一律不进消息体，**仅服务端日志留痕**），**不做 LLM 调用与落库**。
  - 调度时刻 **02:00**（评审确认），确保前一天数据已稳定；**v1 不做手动补跑入口**——「按用户重算」由指定客户分析接口承载。
  - **MQ 异步消费（会用）**：消费者按 `customerId` 逐条消费，**prefetch = 1**（评审确认「单次调用也走 MQ」，串行消费即可满足；并发度如需调整再议）；消费逻辑 = 聚合最近一天订单 → 组 `input_text`（纯文本 Markdown）→ 调 LLM → upsert 落库。
  - **幂等**：同一「业务日期」重复执行以覆盖式 upsert 覆盖上一次结果，不产生重复记录；同一轮内同一客户只处理一次。
  - **MQ 可靠性**：消息发送失败需重试/记录待补发（可结合任务侧对账）；消费失败**重试 3 次后进 DLQ**（评审确认，沿用工程 RabbitMQ + 手动 ack + DLQ）；消费幂等由 upsert 保证。**消息体只承载 `customerId`**（2026-11-04 用户确认，不含 `source`/`bizDate`/`signals`）。
- **不做按需刷新**：画像页查询只读已落库结果（每客户最新态，按 `upd_time` 判新）；v1 仅「指定客户分析」一个手动入口，经 MQ 消费，不在查询链路上同步调 LLM。
- **队列命名**：`ehub.ai.stuckpoint`（评审确认，含 DLQ 同名后缀），沿用工程现有 RabbitMQ 命名风格。
- **候选规模**：**不设上限，全量发 MQ**（评审确认）；候选 SQL 分批拉取，避免单次大结果集。
- **并发控制**：沿用现有行级抢占——计算前 `UPDATE ... SET run_state='RUNNING' WHERE run_state='IDLE'`，影响行数 0 则跳过；LLM 调用失败计入 `fail_count`，达阈值标记 `run_failed`，不无限重试，留待下次任务或「指定客户分析」重算。
- **执行记录**：记录每轮业务日期、候选客户数、发消息数、消费成功/失败数、LLM 调用与 token 汇总，便于观测与对账。

### 接口

- **卡点详情**：`GET /customer/stuck-point/{customerId}` → 该客户当前卡点记录（**每客户一条**，含**LLM 结论**（`risk_level` + `summary`（overviews/reading））+ **DB 直查的客户信息**（关联 `customer`/`customer_extend`，与画像详情同模式））
- **卡点分页列表**：`GET /customer/stuck-point/page` → 参数含 `riskLevel`/`customerName`/`customerId`/`timeRange`（按 `upd_time` 判定）/`page`/`size`；返回分页结果（每行 = 一个客户）。**客户搜索改用「客户名前缀模糊」**（2026-11-06 需求方决策：入参 `customerName`，`like 'xxx%'` 命中 `customer_name`/`idx_name`，源头 `customer.username`；`customerId` 保留为可选精确筛选）。**v1 不支持按单号检索**（评审确认），仅按客户/风险/时间范围筛选（候选口径不落库、不做筛选，2026-11-05 决策）。**列表展示字段 = `username` + `nickname` + `tag`**（2026-11-06 需求方决策：列表「客户」列改为「用户名 + 用户 tag」形态，对齐转化列表；`username`/`nickname` 直查 customer，`tag` 直查 customer_extend，均为 0默认/1老用户/2新用户/3潜在用户/4流失用户），详情与轨迹在接口 B。原「v1 仅 username」口径以本条为准，2026-11-05 移除的其余展示字段不受影响。
- **指定客户分析接口（会用）**：`POST /customer/stuck-point/analyze` → 入参 `customerIds`（默认取最近一天业务日窗口）；**不直接调 LLM，只把 `customerId` 投递到 MQ**，由异步消费者重算并 upsert；**MQ 消息体仅 `customerId`**（后续 02/03 的候选与信号由消费端按来源表重算，不随消息传递），回执只表示已受理/被拒、**无异步回执、无消息 ID**（2026-11-04 用户确认）；**单次调用也走 MQ**（评审确认）。
  - 用途：前端「重新分析」——提示词调整后按客户调试重跑，无需等定时任务；也是 v1 唯一的人工重算入口。
  - 权限与限流：限内部运营/管理入口；**单批 50 个客户，触发频率不限**（评审确认）。
- **补跑入口**：v1 **不提供**（评审确认）；如需按日期重算，由「指定客户分析」按客户逐个触发，或后续版本再加。
- 响应沿用工程现有统一包装；前端 API 文件**新增 `src/api/agent/stuckPoint.js`**（评审确认）。

### 前端

- 位置：`ehub-web/src/views/ai/expert/customerProfile/` 下的 `fulfillment.vue`（用户已为本需求准备）作为**合并板块**组件，挂在现有画像页 `index.vue`；不在该目录另建组件。
- 形态：**单列表格**，每行=一个客户（命中付款/履约任一即入表）；列含客户/风险等级（`risk_level`）；展示字段 v1 仅 username（直查 customer 组装）；明细可展开**「履约异常概览」卡片**（`summary.overviews`：1-5 条因子）与**「线索速读」卡片**（`summary.reading`）。**原始需求里的「异常类型/最近付款时间/耗时/订单数/POD·要密数/工单类型」列从 VO 移除**（2026-11-05 需求方决策）。**时间节点轨迹不做**（2026-11-05 决策）。
- **详情页三段（对齐用户 UI 稿）**：①客户信息（DB 直查）②付款异常概览 + 履约异常概览（LLM `risk_level` 总评 + `summary.paymentOverviews`/`summary.fulfillmentOverviews` 两段分开）③线索速读（LLM `summary.reading`）；**客户信息段不做 LLM 产出**。
- **「重新分析」操作（会用）**：明细/行内提供重新分析按钮 → 调 **指定客户分析接口**（只发 MQ，异步重算），**前端用手动刷新按钮拉取最新结论**（评审确认，不做轮询）；用于提示词调整后的按客户调试验证。
  - **提交后自动重查一次（2026-11-06 需求方决策）**：接口回执只表示 MQ 已受理，此刻 `runState` 尚未翻转，故提交成功后**延迟重查一次当前列表/详情**（`setTimeout` 单发，≈2s），把「分析中」状态自动刷出来；**仍是单次重查，不做轮询、不做异步回执轮询**，用户仍可随时手动刷新覆盖。
- **不做多 tab**：不拆「付款异常 / 履约异常」两个页签（用户已确认合并展示）；两类异常同属采购时效性、只是两段分析。
- **组件载体（会用）**：用户已在前端添加的 `fulfillment.vue` **即为本需求准备的组件**，付款异常与履约异常合并展示在该组件内，不另建 `purchaseStuck.vue`、也不再做多 tab 页签。

### 边界与不变量

- 卡点数据**不进画像表**，不改 `ai_customer_profile` 结构与画像池逻辑。
- 卡点链路**含 LLM 调用**（履约风险分析），必须记录 model/token 审计字段，并具备失败降级。
- **LLM 调用必须经 MQ 异步消费**（定时任务 / 指定客户分析两个入口均只发消息，不进程内直调 LLM；v1 无补跑入口），行级抢占防并发重复计算。
- PII 不入链路：只流转 `customerId` 与统计形态字段；LLM 输入为纯文本 Markdown，只含订单/采购事实，不含客户隐私字段。
- **客户信息（转化阶段/DS经验/预算/月订单量/细分市场/最近登录等）不入 LLM**：由 DB 直查，查询详情时按 `customer_id` 关联 `customer`/`customer_extend` 组装（与画像详情同模式）。
- 同一客户卡点**至多一条最新**（表粒度 = 每客户一条，覆盖式 upsert by `customer_id`），冲突以 `upd_time` 最新为准。

## Testing Decisions

- **好测试的标准**：只断言外部可观测行为——候选客户筛取结果、两段 30 分钟阈值候选边界、最近一天订单聚合正确性、**MQ 消息投递与异步消费链路（发消息→消费→落库）**、LLM 结构化输出解析（**`risk_level` 投影正确 / `summary` 整包含 overviews 1-5 条且字段完整 / reading≤300字**，容错解析）、失败降级、覆盖式 upsert 语义、行级抢占幂等；不断言内部实现细节。
- **测试模块**：后端 `ehub-ai-workbench` 新增子模块（包名 `customerprofile`）的 service 层（候选筛取、最近一天聚合、**LLM 输入 Markdown 组装**与输出解析（`risk_level` 投影 + `summary` 整包）、降级、upsert）、**MQ producer/consumer 链路测试**、取数 SQL 结果比对；前端单板块内付款/履约两类异常的合并渲染、类型筛选、LLM 结论展示与「重新分析」入口。
- **先例**：`ehub-ai-workbench` 的 `AiCustomerProfileAnalysisServiceIntegrationTest`（`@SpringBootTest` 集成测试）；候选筛取/聚合/解析等纯逻辑可参照画像域 `InfoCompletenessCalculator` / `FollowPriorityCalculator` 的纯逻辑测试形态。
- **样本数据**：准备固定样本（含 29/30/31 分钟边界、含/不含有效采购批次、含/不含 POD 商品（特殊定制款）、含/不含要密状态、最近一天窗口内外、LLM 超时/非法 JSON），不依赖生产数据。
- **LLM 测试**：对 LLM 调用做契约测试（mock 返回固定 schema，覆盖正常、空结论、无风险 `riskLevel=无`、`overviews` 越界（>5 或 <3）容错、非法 JSON、超时）；校验请求体为纯文本 Markdown 形态、且**不含客户信息字段**；不依赖真实模型可用性与波动。
- **验收**：候选客户清单与人工核对一致；LLM 风险结论可复现（同输入同结论或被降级标记）；列表筛选可用；详情风险结论可下钻。

## Out of Scope

- 卡点展示字段的**客户级冗余回写**（最近付款时间/耗时/订单数/POD·要密数等）——v1 **不实现**（2026-11-05 需求方决策从 VO 移除）
- 需求正文中的「售前/售中/售后」分类与「抽样试跑」
- LLM 提示词模板终稿与概览因子枚举映射表（实现期评审定稿，解析侧 v1 只做非空/长度校验）
- 候选客户规模上限的**精细化限流**（v1 不设上限、全量发 MQ，仅要求 SQL 分批拉取）
- 会议纪要中「新客户未下单分析模块」「转化分析+颜色标识」「数据扫描排除规则」
- 下游 MCP 数据工具的新增/改造
- 两段 30 分钟阈值均可配置化（v1 常量，后续按需）
- 实时触发 LLM（v1 仅 02:00 定时任务 + MQ 异步消费 + 指定客户分析按客户触发；**无按日期补跑入口**）
- 卡点数据的历史版本与复盘（v1 只留最新态；追溯能力仅到「当前态 + `input_text` 存档」）

## Further Notes

- **评审结论（2026-11-04 全量交互式评审，除下列「实现期」项外均已定稿）**：

| 项 | 结论 |
|---|---|
| 后端路径 / 包名 | `E:\Etailerhub-Workspace\ehub-ai-workbench` / 模块包名 `customerprofile` |
| 前端路径 / 组件 | `E:\Etailerhub-Workspace\ehub-web` / `src/views/ai/expert/customerProfile/`，`fulfillment.vue` 已存在直接用 |
| 前端 API 文件 | 新增 `src/api/agent/stuckPoint.js` |
| 阈值常量 | `third_order_id` 阈值与两段 `30min` **全部硬编码 v1** |
| 候选取数窗 | **前一自然日 24h**（左闭右开 `[dayStart, dayEnd)`）；原「近 60 天」作废 |
| 喂 LLM 窗口 | **业务日自然日 00:00:00 ~ 23:59:59** |
| SQL-A 信号语义 | `third_order_id` 为 null 或 `< 10000000000000` **即「无有效采购记录」** |
| LLM 模型 | 沿用工程现有默认模型 |
| 提示词模板 | **实现期评审定稿**，v1 先按 spec 建议编写 |
| 输出 schema | `riskLevel` 中文枚举 + `overviews` **1–5 条** + `reading` ≤300 字 |
| overviews 条数越界 | **v1 不做特殊处理**（不补足、不裁剪，如实写入 + 告警） |
| 概览因子枚举 | **实现期定映射表**；解析侧 v1 只做非空/长度校验 |
| `input_text` 裁剪 | **按字节截断，预算 60000 字节**（`text` 上限 65,535），须落在字符边界 |
| 审计字段 | 保持 `model` / `input_token` / `output_token`，**不扩展 cost/trace_id** |
| 定时任务时刻 | **02:00** |
| 手动补跑入口 | **v1 不提供**，只留「按客户调用」 |
| 指定客户分析 | 单次调用也走 MQ；限内部运营/管理；**单批 50 个**，频率不限 |
| MQ 命名 | `ehub.ai.stuckpoint`（含 DLQ 同名后缀） |
| 消费并发度 | **prefetch = 1（串行）** |
| 失败重试 | **重试 3 次后进 DLQ** |
| 候选规模 | **不设上限，全量发 MQ**；SQL 分批拉取 |
| 列表时间筛选 | 按 `upd_time`（本次计算时间） |
| 列表客户搜索 | **客户名前缀模糊**（`customerName`，`like 'xxx%'`；2026-11-06 决策替代原按 ID 精确） |
| 列表按单号检索 | **v1 不支持** |
| MQ 消息体内容 | **仅 `customerId`**（2026-11-04 用户确认；`source`/`bizDate`/`signals` 由消费端推导或重算，不入消息体） |
| 指定客户分析回执 | **无异步回执、无消息 ID**；只回已受理/被拒（2026-11-04 用户确认；前端提示「分析中」，提交后**延迟自动重查一次**拉取状态[2026-11-06 决策]，用户也可手动刷新） |
| 历史追溯 | **接受 v1 只保证当前态 + `input_text` 存档**（不恢复 `evidence_json`/`timeline_json`，不新增审计表） |
| 重新分析刷新 | **提交后延迟自动重查一次**（≈2s 单发）+ **手动刷新按钮**；**不轮询**（2026-11-06 决策） |
| GLOSSARY 术语 | **本次一并补录**（卡点记录 / 付款异常 / 履约异常 / 履约风险等级 / 履约异常概览） |

- **仅存「实现期」未定项**（不阻塞开工，实现时按 spec 建议直接落地）：① 概览因子枚举映射表；② LLM 提示词模板终稿；③ 候选 SQL 的分批大小。
- **LLM 输入边界**：只喂候选客户最近一天订单事实，不喂全量历史；不喂 PII，也不喂客户档案类字段（那些由 DB 直查）。输入格式为纯文本 Markdown（`input_text`），不是 JSON。
- **SQL 风险**：候选 SQL 为「按天全量扫描 + distinct customer_id」，需确认 `orders_goods.order_id`、`purchase_order_batch_goods.batch_id/order_id` 等索引命中；量大时分批执行。原 TAPD 评论 2 三条 SQL 的 `GROUP BY` / `FORCE INDEX` 风险**不再影响筛客**，仅在其作为聚合输入字段参考时留意。
- **DDL 变更留痕（2026-11-04，与用户确认）**：卡点表删除 `risk_status`、`timeline_json`、`evidence_json`、`biz_date` 四列，`input_text` 由 `longtext` 改为 `text`，并**取消逻辑删除**（移除 `is_del`）。替代口径：降级态由失败面 `run_failed`/`run_error`/`fail_count` 表达（结论列保留上次成功态）；**时间节点轨迹不做**（2026-11-05 决策删除，v1 详情只给三段）；候选取数窗 `bizDate` 仅作入参/MQ 消息体（不落本表），列表时间范围筛选改按 `upd_time`。
- **MQ 消息体与回执（2026-11-04 用户确认）**：MQ 消息体**仅 `customerId`**（不含 `source`/`bizDate`/`signals`）——候选与命中信号由消费端按来源表重算，分析窗口按当前日期推导前一自然日；指定客户分析接口**无异步回执、无消息 ID**，只返回已受理/被拒，前端仅提示「分析中」，用户手动刷新拉取结论。
- **画像域先例复用**：整包 JSON（`profile_json`）+ 查询投影列（`lead_quality`…）、文本域容错解析（`reading`/`strategy` 解析失败仅告警不阻断）、`model`/`input_token`/`output_token` 审计命名、RabbitMQ 手动 ack + DLQ——新模块对齐这些既有模式（`input_text` 命名对齐 `ai_monitor_intl_logistics_analysis`）。
