# PRD: 供应商线下协议价 AI 录入

> 状态：**v0.7 草案待评审** — 2026-11-30
> 版本演进：v0.1（写旧 `price_info` 元素）→ v0.2（r2：LLM 落 workbench、仅图片、只输出 SKU+价、解析后绑定、覆盖/新增）→ v0.3（r3：独立新表 `supplier_offline_agreement_price`）→ v0.4（r4+r5：解析结果不落库、接口直出前端；轻量操作日志；放弃批次撤销；单值价；下游读取不在本范围）→ v0.5（Q40–Q44：一图多 SKU、低置信不拦截、goods 提交强校验、日志沿用审计惯例、成本仅告警）→ v0.6（r6：取消操作日志表，只打应用日志；幂等改为依赖主表唯一键）→ **v0.7（Q46–Q49：workbench 侧以 `agent` 顶层模块承载，定位为「以 Agent 角色对 tenant 提供服务」；`agent/agreement-price` 扁平组织；AI 公共层待 analysis 能力迁入时再抽；HTTP 出口归 `open` 薄适配层）**
> 决策记录：`plans/offline-agreement-price-ai-import-interview.md`。生效决策 = r2 表 + Q21–Q37 + r4/r5 表 + Q40–Q44 + Q46–Q49；被覆盖的旧条目保留编号仅为溯源。
> 需求来源：TAPD [1136062570001009838【新功能】供应商协议价新增线下协议价录入（LLM 解析图片/表格）](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009838)

## Problem Statement

供应商线下协议价目前完全依赖人工逐条录入：采购/销售拿到与供应商谈价的报价截图，需要对照 1688 货源或自有商品逐条手工敲价。SKU 多、家数多时一次维护几十上百条，效率低、易错漏；价格录错会直接污染后续的采购付款校验与毛利计算。

用户真正想要的是：把报价截图丢进系统，AI 帮我把「哪个 SKU、什么价」先摘出来，我核对、绑定到具体供应商和我方商品，一键保存。

## Solution

新建一张**独立的供应商线下协议价表**承载结果，并在既有「商品价格」（协议价）页面内新增 **AI 导入入口**。核心形态是**「解析结果不落库、直出前端」**，闭环如下：

1. **上传**：点击「AI 导入」，拖入一张或多张报价截图（≤20）。图片经 ehub 既有上传链路落 OSS，URL 交给解析服务。
2. **解析（workbench 内）**：调用 workbench `/open/agreement-price/parse`，百炼多模态模型按固定结构返回 JSON 数组，每条 `{sku, price}`。**接口结果直接显示在页面上，不写入任何持久化层**（用户可同时看到多张图的解析结果）。
3. **编辑校验**：用户在候选表中逐条核对——修改金额/线索、删除；线索无法命中本地商品的候选始终有可见的视觉提示。
4. **勾选绑定**：用户对每条候选选定**供应商**与**我方商品（goods）**；选中供应商后可基于 LLM 的 1688 线索从该供应商对应货源行推荐 goods 下拉项，允许改写。支持批量勾选共用同一绑定动作。
5. **保存方式二选一 → 提交入库**：全局唯一模式开关「新增 / 覆盖」。提交时后端对每条执行 `(goods_id, supplier_id)` 唯一键 upsert：**新增模式**下若已存在则拒绝并返回可读错误；**覆盖模式**下若不存在则插入、存在则更新 `price` 与 `upd_*`。逐条事务，返回逐条成败。

**只做"写"通道**：本特性不切换任何下单/付款读取逻辑，也不触碰复购合约与旧 `price_info` 通道（见 Out of Scope）。

## User Stories

1. As a 采购员，我希望在商品价格页把报价截图直接拖进系统，so that 不需要逐条对着货源/商品手敲价格。
2. As a 采购员，我希望 AI 先把「SKU + 单价」摘成候选表格，so that 我只需核对而不用从零录。
3. As a 销售，我希望看不清/拿不准的条目被标黄提醒我核对，so that 低质量识别不会静默污染价格数据。
4. As a 采购员，我希望候选能按 1688 线索自动筛选出该供应商下我方商品，so that 省去逐条查找商品。
5. As a 运营主管，我希望逐条勾选时才决定每条候选归属哪个供应商和哪个我方商品，so that 不同候选可以归到不同对象而不必提前分组。
6. As a 采购员，我希望用「新增」补一条尚未维护过的 `(goods, supplier)` 协议价，so that 互不影响其他条目。
7. As a 采购员，我希望用「覆盖」刷新一条已有的协议价，并在覆盖前看到当前值的二次确认，so that 换报价单时不会误改历史值而不自知。
8. As a 财务，我希望只有真正绑定完成的候选才会落到生效表，so that 无主数据不会进入结算口径。
9. As a 采购员，我希望解析结果暂时保留在页面上供我慢慢核对，关闭前不会丢，so that 我可以分次完成绑定与保存。
10. As a 运营主管，我希望系统在应用日志里留下「谁在何时用哪几张图提交了哪几条」的痕迹，so that 出问题时可通过日志平台检索追责（不占独立表）。

## Implementation Decisions

### 数据模型（最小集）

- **`supplier_offline_agreement_price`（线下协议价主表，tenant_100 schema）**：粒度 = `(goods_id, supplier_id)`，单值价 `DECIMAL(12,2)`。字段：
  ```sql
  id          BIGINT PRIMARY KEY AUTO_INCREMENT COMMENT '主键id',
  goods_id    BIGINT        DEFAULT NULL COMMENT '商品id（我方 tenant_goods_base_info.id）',
  supplier_id INT           DEFAULT NULL COMMENT '供应商ID',
  price       DECIMAL(12,2) DEFAULT 0.00 COMMENT '价格',
  crt_time/crt_user/crt_name/crt_host DATETIME/VARCHAR(255) ... ,
  upd_time/upd_user/upd_name/upd_host DATETIME/VARCHAR(255) ...
  ```
  - 建表补 **`UNIQUE KEY uk_goods_supplier (goods_id, supplier_id)`**（Q34/Q38）。
  - `goods_id` 指向已核实为 `tenant_goods_base_info.id`（Mapper `gbi.id = tapi.goods_id`）。
  - 不含起批量/阶梯/运费/备注/1688 offerId/specId；`price` 为单值（Q35，用户原话"就只有一个"）。
- **不建操作日志表（r6）**：整条链路只写应用日志（`log.info` 记录操作人/时间/图片数/提交条数/逐条成败/耗时），不落任何独立存储表。追责依据 = 主表 `crt_*`/`upd_*` + 日志平台检索（Q39 已放弃批次撤销，与此自洽）。Q43「日志保留期」随之作废。
- **不改** `third_ali_product_info`、不动 supplyer 主表；与 repurchase 通道彻底解耦。

### 架构与调用方向

- **LLM 落点：`ehub-ai-workbench` 的 `agent` 模块（Q47–Q49）**。`agent` 定位为**以 Agent 角色对 tenant 提供服务**的顶层模块，与 `analysis`/`chat`/`conversation` 平级；本期在其下**扁平**放置能力目录 `agent/agreement-price`（不设 `capability`/`skill` 中间层）。
- **ehub ↔ workbench 契约**：`open` 层新增薄适配 Controller（`POST /open/agreement-price/parse`），只做参数校验 + 调 `agent` 发布的 named interface + 响应包装；业务实现在 `agent/agreement-price`。沿用 `AiWorkbenchFeign` + `ObjectRestResponse` 风格；请求带用户上下文供审计（Q21）。
- **与 `analysis` 完全解耦**：`agent` 不得 import `analysis` 任何类型（含 `aiinfra.llm` 的 `LlmClient`/`LlmResult`/`LlmException`/`Bailian*`）；`agent/agreement-price` 自建 `BailianVisionClient` 直接调百炼多模态接口，配自有 DTO。两份 LLM 编排实现是**有意接受的成本**。
- **AI 公共层的时机（Q48）**：本期**不**在 `agent` 下预设 `aiinfra`/`infra` 目录；待 `analysis` 的 AI 底层能力真正迁入时再抽公共子包，届时 `analysis` 反向依赖 `agent`。
- **图片流**：ehub 既有上传链路把图落 OSS → 有时效签名 URL（≤1h）→ 随请求交 workbench；workbench 不反向拉 ehub 存储（Q23）。
- **输出契约**：`{sku: string, price: decimal}`。模型输出结构由 `response_format.json_schema` 强制为 `{"candidates": [{"sku": "", "price": 0}]}`（根为 object），未识别到报价行时 `candidates` 为空数组；单条不合法（缺 price / price 非数字 / price ≤ 0 / `sku` 空白）由解析层丢弃并记日志。**接口结果直出前端，不落库**（R-Q6-C）。

### 交互与接口契约

- **入口**：既有「商品价格」Tab 协议价区新增「AI 导入」按钮，向导弹窗：① 上传图片（≤20）② 解析中（同步等待或轮询，超时/异常可读）③ 候选确认表（编辑金额、标黄、绑定 supplier+goods、选新增/覆盖、提交）。权限沿用页面权限（Q30）。
- **前后端契约**：
  - ehup→workbench：`POST /open/agreement-price/parse`（图片 URL → 候选数组，同步；DTO 放 ehub-common 共享包）。
  - 前端→ehup：提交保存（候选明细每条含 `sku`、绑定的 `supplierId` + `goodsId`、变更模式=全局）→ ehub 逐条校验/写主表。
  - 辅助查询：货源行匹配建议（按 supplier+1688 线索返回候选 goods 列表）。
- **多 SKU 拆分（Q40）**：一张图可产出多条 `{sku, price}` 候选；**LLM 只做"识别+拆条"**，不做跨图合并或智能去重——并列呈现给用户勾选。用户只提交他决定纳入的那些行（其余行即使保留在弹窗内也不会落库，关闭即弃）。
- **候选页面态**：解析结果保存在前端组件状态中直到用户主动清空或提交成功；刷新页面即清空，无服务端会话态。
- **低置信展示（Q41）**：线索无法自动命中本地 goods 的行**黄色标记**；不拦截硬提交，但行内提供「待确认」复选框由用户自行决断。该标记**不构成后端拦截条件**。
- **绑定校验（Q42）**：供应链+goods 双绑定在**提交保存时**由后端强校验：候选 `(supplierId, goodsId)` 必须在「该 supplier 名下的 1688 货源行映射集合」内，否则该条判失败并给出可读原因（如"商品 X 不属于供应商 Y"）；保存层不承担任何张冠李戴的兜底猜测。
- **保存方式（全局二选一）**：UI 上在提交区提供单选：「新增」「覆盖」。**同一批只能二选一**（Q34）；不做行级混选。提交前对「覆盖」模式弹二次确认，明示影响行数。
- **成功/失败回显**：提交后逐条展示结果（成功数、失败条及原因）；失败条保留在页面上允许修正后重试提交（再次走保存接口；解析重试为纯前端行为，直接重发 parse 即可）。

### 关键运行时约束（v1，spec 阶段复核）

- 单次上传上限 ≤20 张图片；格式限 jpg/png/webb（实现期对齐现有 OSS 配置）。
- 解析总时长预算 ≤60~90s；超时批次置「超时失败」，可原样重试（纯前端重发）。
- **成本保护（Q44）**：只对调用次数/失败率/异常耗时做埋点与告警，不做租户级限流；用量收敛靠入口权限。
- **日志（r6）**：不建日志表；用应用日志（`log.info`/`log.warn`）记录操作人、时间、图片数、提交条数、逐条成败与耗时，留存由现有日志平台策略决定。
- **幂等（r6）**：完全依赖主表唯一键 `uk_goods_supplier`——新增模式重复提交被唯一键拒绝即为幂等；覆盖模式重复提交价格不变、仅 `upd_*` 刷新。不需要客户端 UUID 或额外去重存储。
- 用户上下文：ehub 捕获 `UserContext` 传给 workbench（用于审计日志），并在应用日志中落一份。
- **保存阶段逐条事务**：单条校验或写库失败不影响其余；返回逐条结果。

## Testing Decisions

**测试 seam（后端 JUnit4 + Mockito；前端无测试基建，沿用人工验收）**

1. **Seam A — `agent/agreement-price` 解析能力**（mock `BailianVisionClient`，不触真实网络）
   - Schema 正/反例：缺 `price`、`price<=0`、`sku` 空白、条目非对象 → 丢弃并记日志；数组被 markdown/解释语包裹时仍能容错解析
   - 多张图 / 单图多 SKU：一图可产出多条候选；跨图同 sku 不做合并（Q40），并列返回
   - 超时/异常：抛出可读错误码，前端可原样重试
2. **Seam B — ehub 保存服务**（mock `AiWorkbenchFeign`；真实/内存 DB）
   - 唯一键契约：新增模式下 `(goods,supplier)` 已存在→拒绝并返回可读错误；覆盖模式下更新 `price`+`upd_*`
   - 生效前提：未同时绑定 supplier+goods 的行无效，不产生持久化
   - 逐条事务：N 条中 M 条失败不影响其余
   - 绑定匹配建议：按 supplier + 1688 线索筛 goods 的正确性
   - **提交期强校验**：`(supplierId, goodsId)` 不属于该供应商对应货源行映射集合时拒写并给出可读原因（Q42）
   - 标黄不构成拦截条件：线索无法命中本地 goods 仅做 UI 提示，保存路径仍可正常提交
      - **幂等（r6）**：靠唯一键——新增模式重复提交被拒；覆盖模式重放价格不变仅 `upd_*` 刷新
3. **Seam C — 前端人工验收清单**：入口可达；图片类型/数量边界；同步解析加载态/失败可读/纯前端重试；标黄规则；双绑定交互；全局模式开关与覆盖二次确认；逐条成败回显；候选刷新即弃（不跨页面存活）。

**好测试的标准**：断言外部行为（主表行数/`price` 值、失败行原因文案、接口返回码、关键应用日志是否输出），不针对私有方法。

## Out of Scope

- **Excel/CSV 导入**（v1 仅图片）。
- **下游读取切换到新表**：下单预览价格、付款/毛利校验、待下单清单标签、协议价管理页、报表均**不在本 PRD 范围**（r5 明确。如需本迭代就让采购流程用到新表，须升级范围另立 PRD）。
- **AI 写入旧通道**：不再写 `third_ali_product_info.price_info`；既有人工编辑路径本特性不动。后续是否停写下线由读取侧切换需求一并决定。
- 复购合约（repurchase）双侧任何改造。
- 起批量/阶梯/多档价/运费维度。
- 候选级/解析中间态持久化（解析结果只在接口返回与前端页面态中存在）。
- 批次撤销与跨会话续作（关闭弹窗即弃）。
- 「协议价版本历史」检索 UI（管理页里查历史价格）；主表 `upd_*` 仅作审计痕迹。
- 纯文本单条 AI 录入；OCR 前置引擎（先用多模态直出，识别率不足再评估）。
- 供应商层面的 AI 推断；cross-tenant 隔离细节与 i18n 文案。
- 现网存量 `price_info` 中的线下协议价迁移到新表（涉及冲突合并口径，如需则另议）。
- **AI 底层能力下沉为公共基础设施**（Q48）：本期不做。`analysis` 的 `aiinfra`（llm / run / text / 提示词）迁入 `agent` 的时机与包名，留待后续单独规划。

## Further Notes

- **方向性告知**：本 PRD 只交付「新表 + AI 写入 + 应用日志」，下游读取一套未动；若期望尽快让业务用上，需要在 spec 之前发起"读取侧切换"的独立需求（复制本 PRD 架构部分即可）。
- **已交互收敛的次要项**：一图多 SKU 拆分、候选标黄口径、goods 绑定校验、成本保护策略均已由用户拍板，见 interview 的 Q40–Q44；**日志相关（Q38/Q43）已由 r6 推翻：不建日志表，只打应用日志**；**workbench 侧模块定位由 Q46–Q49 定为 `agent` 顶层模块（Agent 角色对 tenant 提供服务）**。
- **`agent` 模块的后续演进（供规划参考）**：本期 `agent` 下只有 `agreement-price` 一个能力目录；下个能力落 `agent/<capability>` 并列即可。待 `analysis` 的 AI 底层能力迁入时，再讨论 `agent` 下公共子包命名（`infra`/`aiinfra`/`foundation` 均可），届时形成「`agent` 平台层 ← 各分析域」的依赖方向。
- **实现期仍需注意的细节（非决策）**：
  1. 提示词与模型选型（json_schema 强制输出 `{"candidates": [{"sku": "", "price": 0}]}`，未识别到报价行时 `candidates` 为空数组）。
  2. 同一候选 `(supplier, goods)` 被重复提交时的成功/失败语义已在测试清单覆盖。
  3. 日志以结构化字段输出（操作人/图片数/条数/结果/耗时），便于日志平台按字段检索；不落表。
- **集成风险**：跨服务调用（ehub→workbench）增加延迟与故障面；沿用现有 Feign 超时/重试规范（analysis-exists 先例）。同时 vision 模型按图计费，**当前只做用量埋点与告警、不做租户限流**（Q44），如后续出现滥用再补限流。
- **术语**：GLOSSARY.md 增补「线下协议价（独立表）」（=本次新建 `supplier_offline_agreement_price`）与「旧通道协议价（`third_ali_product_info.price_info` 人工元素）」的区分说明，避免新旧并存期混淆。
