# 契约（前后端 / 跨工单并行声明）

**Status:** 生效中（与 spec、工单同源；本文件是并行开发的**声明桥梁**）
**关联 spec:** `.scratch/customer-profile-stuck-locator/spec.md`
**适用范围:** 01–09 全部工单，尤其供 02–09 并行开发时对齐
**冻结原则:** 字段名、类型、枚举值、路径一经确认**不再变更**；确需变更由维护者先改本文件、再同步工单，各工单不得自行改名。

> 本文件**不写实现细节**（不写 SQL 全文、不写方法体），只钉死「并行方必须一致的声明」。实现口径以 spec 为准。

---

## 1. 全局响应包装

沿用工程既有 web 统一约定（`core/web`）：

| 形态 | 结构 | 适用 |
|---|---|---|
| 分页 | `TablePageResponse<T>` = `{ code:int(0=成功), total:long, data:List<T> }` | 卡点列表 |
| 详情/单对象 | `ApiResponse.success(data)` / `SuccessResponse<T>` = `{ code:int(0=成功), data:T }` | 卡点详情、分析触发回执 |
| 失败 | `FailedResponse`（`code != 0` + `message`） | 参数错误、不存在等 |

前端 `src/api/agent/stuckPoint.js` 直接 `import fetch from 'utils/fetch'`，**不做二次拆包**（工程 interceptor 已返回 `response.data`，即拿到的就是 `{code,total,data}` / `{code,data}`）。

## 2. HTTP 接口清单（三个）

| # | 方法 | 路径 | 入参 | 出参（`data`） | 工单 |
|---|---|---|---|---|---|
| A | `GET` | `/api/ai/customer/stuck-point/page` | query: `page`,`size`,`stuckType`,`riskLevel`,`customerId`,`timeBegin`,`timeEnd` | `TablePageResponse<StuckPointPageVo>` | 08 |
| B | `GET` | `/api/ai/customer/stuck-point/{customerId}` | path: `customerId` | `StuckPointDetailVo` | 08 |
| C | `POST` | `/api/ai/customer/stuck-point/analyze` | body: `{ "customerIds": [1,2] }`（空/缺省 = 最近一天业务日窗口全量） | `AnalyzeAcceptedVo` 或复用既有 `BatchAnalysisResultVo`（同构） | 07 |

> 接口 C **无异步回执、无消息 ID**：MQ 消息体只承载 `customerId`（见 §1 约定）。前端触发后**只显示「分析中」**，由用户**手动刷新**拉取最新结论（对齐 spec「重新分析刷新：手动刷新按钮，不轮询」）。因此接口 C 回执**不含** messageId，也不返回任何分析结论。

**约定**

- 三个路径同前缀 `/api/ai/customer/stuck-point`，Controller `@RequestMapping("/customer/stuck-point")`，网关前缀 `/api/ai`（与既有 `customerProfile.js` 的 `/api/ai/customer/profile/*` 对齐）；前端调用带 `/api/ai/customer/stuck-point/...`。
- **HTTP 方法为 POST 的 A/B/C 之外**，列表为 GET、详情为 GET（与画像域 `customerProfile.js` 一致）。
- 入参校验失败 → `FailedResponse`（`PARAM_ERROR`），不抛裸异常。
- **权限**：三个接口均限内部运营/管理，沿用工程既有权限注解形态。
- 排序：列表默认 `upd_time DESC`（最近分析在前）。
- 分页：`page` 默认 1、`size` 默认 20、上限 50（沿用工程 `PageQuery.SIZE_MAX`）。
- **参数命名映射**：接口 A 的 `timeBegin`/`timeEnd` 即 spec「接口」节所述 `timeRange` 的具体化（各为可选 `yyyy-MM-dd`，按 `upd_time` 判定）；工程既有画像分页参数即采用 `xxxBegin/xxxEnd` 成对形态，故在此固定。
- 接口 C 的 `customerIds` 语义 = spec 的「默认取最近一天业务日窗口」；**空列表/缺省**按该窗口取候选，**非空**按给定 ID 逐个发 MQ。

## 3. Java VO / Param 声明（后端并行锚点，类名与字段**冻结**）

> 放在 `analysis.stuckpoint.vo`。08 负责 A/B 两个 VO 与 `StuckOverviewVo`/`StuckTimelineVo`；07 负责 `AnalyzeParam` + 回执（优先复用既有 `BatchAnalysisResultVo`，必要时才新增 `AnalyzeAcceptedVo`）。

### 3.1 `StuckPointPageParam`（列表查询参数，接口 A）

```java
@Getter @Setter
public class StuckPointPageParam {
    private Integer page   = 1;
    private Integer size   = 20;              // 上限 50
    private String  stuckType;                // PAYMENT_STUCK / FULFILLMENT_STUCK；按 "包含" 匹配
    private String  riskLevel;                // HIGH / MEDIUM / LOW / NONE
    private Integer customerId;
    private String  timeBegin;                // yyyy-MM-dd，含当日 00:00（筛 upd_time）
    private String  timeEnd;                  // yyyy-MM-dd，含当日 23:59:59（筛 upd_time）
    private String  sortField  = "updTime";   // 白名单校验
    private String  sortOrder  = "desc";      // asc/desc
}
```

### 3.2 `StuckPointPageVo`（接口 A 行）

```java
@Getter @Setter
public class StuckPointPageVo {
    private Integer customerId;
    private String  stuckTypes;      // 锁定的展示串 "PAYMENT_STUCK,FULFILLMENT_STUCK"（多值）
    private String  riskLevel;       // HIGH / MEDIUM / LOW / NONE
    // —— 展示字段（直查来源表组装，不冗余入库）——
    private String  username;
    private String  lastPaymentTime;    // 最近付款时间 yyyy-MM-dd HH:mm:ss
    private String  lastPurchaseTime;   // 最近采购下单时间
    private String  orderCostMinutes;   // 下单耗时（分钟数文本；未下单为 "-"）
    private String  payCostMinutes;     // 付款耗时
    private Integer orderCount;
    private Integer podOrderCount;      // 含 POD（特殊定制款）订单数
    private Integer secretOrderCount;   // 要密订单数
    private String  workOrderTypes;     // 工单类型集合（如 "50,51"）
    private LocalDateTime updTime;      // 本次计算时间（列表时间筛选依据）
    private Integer runFailed;
    private String  runError;
}
```

### 3.3 `StuckPointDetailVo`（接口 B）

```java
@Getter @Setter
public class StuckPointDetailVo {
    private Integer customerId;
    private String  stuckTypes;
    private String  riskLevel;
    // —— ① 客户信息（DB 直查，非 LLM 产出）——
    private String username;
    private String name;
    private String level;
    private String stores;
    private String engagedTime;      // Dropshipping 经验（枚举文案）
    private String weeklyAdBudget;   // 周广告预算（枚举文案）
    private String orderVolume;      // 月订单量（枚举文案）
    private String niche;            // 细分市场
    private LocalDateTime lastLoginTime;
    private LocalDateTime regTime;
    private String regRegion;
    // —— ② 履约异常概览（LLM summary）——
    private List<StuckOverviewVo> overviews;
    // —— ③ 线索速读（LLM summary）——
    private String reading;
    // —— 时间节点轨迹（直查来源表组装）——
    private List<StuckTimelineVo> timeline;
    // —— 审计 / 控制面 ——
    private Integer runFailed;
    private String  runError;
    private String  runState;        // IDLE / RUNNING
    private LocalDateTime analyzeTime;
    private String  model;
    private Long    inputToken;
    private Long    outputToken;
}
```

### 3.4 `StuckOverviewVo`（`summary.overviews` 元素，接口 B）

```java
@Getter @Setter
public class StuckOverviewVo {
    private String factor;   // 因子名（简短中文，非空）
    private String detail;   // 量化/关键事实
    private String reason;   // 成因（可选，可空）
}
```

### 3.5 `StuckTimelineVo`（接口 B 时间节点轨迹元素，可冻结字段集）

```java
@Getter @Setter
public class StuckTimelineVo {
    private Long    orderId;
    private String  thirdOrderId;    // 交易号
    private String  purchaseBatchNo; // 采购批次号（无则 null）
    private String  eventType;       // 见 §4 枚举
    private String  eventName;       // 中文事件名（展示用）
    private LocalDateTime occurTime; // 事件时间
    private String  operator;        // 操作人/采购员/处理人
    private String  remark;          // 备注/原因（可空）
    private Integer costMinutes;     // 该环节耗时（分钟；无则 null）
}
```

### 3.6 `AnalyzeParam` + `AnalyzeAcceptedVo`（接口 C）

```java
@Getter @Setter
public class AnalyzeParam {
    private List<Integer> customerIds = new ArrayList<>(); // 空 = 最近一天业务日窗口全量
}

/**
 * 回执：仅表示「已受理 / 被拒」，不含 messageId、不含任何分析结论。
 * 前端语义 = 提示分析中，等用户手动刷新后读详情/列表最新结论。
 */
@Getter @Setter
public class AnalyzeAcceptedVo {
    private int accepted;                 // 已受理（已发 MQ）客户数
    private int rejected;                 // 被拒绝（超限/参数非法/客户不存在）客户数
    private String  message;              // 人读说明（如「已受理 3 个客户，分析中；2 个超出单批上限未受理」）
}
```

> 实现取向：**对齐工程既有 `BatchAnalysisResultVo`**（`record BatchAnalysisResultVo(int success, Map<Integer,String> failures)` + `total()`）——直接用它的同构形态，不另造 `rejectedIds` 字段。真正的「超单批上限」由入参校验在受理前拒绝（`PARAM_ERROR`），不进入这个回执结构。因此本工单把 `AnalyzeAcceptedVo` **降级为可选**：优先复用既有 `BatchAnalysisResultVo`，仅在其表达力不足时新增（字段再以本节为准）。

## 4. 枚举锁定表（跨前后端）

| 枚举 | 取值（库/接口） | 中文（LLM/UI） | 语义 |
|---|---|---|---|
| `stuckType` | `PAYMENT_STUCK` | 付款异常 | 已付款、无有效采购记录或采购超时 |
| `stuckType` | `FULFILLMENT_STUCK` | 履约异常 | 采购已下单、未付款或付款超时 >30min |
| `riskLevel` | `HIGH` / `MEDIUM` / `LOW` / `NONE` | 高 / 中 / 低 / 无 | LLM 履约风险等级 |
| `runState` | `IDLE` / `RUNNING` | — | 行级抢占 |
| 触发来源 | `SCHEDULE` / `MANUAL` | — | **仅记录在服务端日志/执行记录**（不进 MQ 消息体，见 §1） |
| 命中信号 | `A` / `B` / `AB` | — | **消费端按来源表重算**（不进 MQ 消息体）；映射 `A→PAYMENT_STUCK`、`B→FULFILLMENT_STUCK` |
| `timeline.eventType` | `ORDER` / `PAYMENT` / `WORK_ORDER` / `PURCHASE_ORDER` / `PURCHASE_PAYMENT` / `BUSINESS_CONFIRM` / `REMARK` | 下单 / 付款 / 生成工单 / 采购下单 / 采购付款 / 业务确认 / 备注 | 时间节点轨迹环节 |

**前后端 UI 约定**：列表「异常类型」列用 **tag 数组**渲染，前端须自行把 `stuckTypes` 逗号串拆为数组；`riskLevel` 用中文着色（高=红 / 中=橙 / 低=黄 / 无=灰），后端**只回英文枚举**，不做中文化（与画像域 `leadQuality` 的 UI 映射方式一致）。

## 5. `summary`(json) 结构契约

后端存储与对外输出**同构**，禁止在查询侧重组：

```json
{
  "overviews": [ { "factor": "POD定制·业务购缓", "detail": "超30min订单占比: 86%, 样本 43 单", "reason": "换采多·业务付款慢" } ],
  "reading": "简短线索速读（≤300 字，采购端视角）"
}
```

- 条数：1–5 条；越界（<3 或 >5）v1 **不裁剪、不补足**，如实回传并在解析告警中记录条数。
- `summary` 为 `null` / 解析失败 → 详情的 `overviews` 回 `[]`、`reading` 回 `null`，**不阻断接口**（仅告警）。

## 6. 对并行开发的强制约束

1. **不得新增第二处字段命名**：VO 字段、枚举值、接口路径一律以本文件为准；`02`–`07` 工单中若出现与本文件不一致的表述，以本文件为准。
2. **`riskLevel` 映射唯一来源**：`analysis.stuckpoint.enums.RiskLevelEnum`（01 提供），04 解析与 08 查询展示都引用它，禁止各自 `switch`。
3. **`signals → stuck_types` 映射唯一来源**：01 的 `StuckTypeEnum` 提供 `fromSignal(String)`（A/B/AB）。
4. **DDL 唯一来源**：`doc/sql/ai_customer_stuck_point.sql`；05/08 复用同表定义，不另建表、不改列名。
5. **MQ 消息体唯一来源**：01 的 `StuckPointMessage` record（**仅 `customerId`**）；06 消费、07 投递共用。`source`/`bizDate`/`signals` 一律**不进消息体**（由消费端推导/重算）。
6. **接口 A/B 出参唯一来源**：08 的 VO；09 前端按本文件 §3 绑定，**不新增后端未声明的字段**。
7. **09 前端不得自行推理业务口径**：列表展示字段由接口直出，前端不做后端口径计算（如耗时、是否超时），只按 §4 做枚举→UI 映射。
