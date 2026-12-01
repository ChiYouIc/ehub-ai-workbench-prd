# 供应商线下协议价 AI 录入（offline-agreement-price-ai-import）

Status: ready-for-agent

PRD: `plans/offline-agreement-price-ai-import-prd.md`（v0.7）
实现工单: `issues/01`–`issues/07`（依赖序：01/02 可并行 → 03 → 04 → 05 → 06 → 07）
决策溯源: `plans/offline-agreement-price-ai-import-interview.md`（Q1–Q50 + r2–r6 修订表）
需求来源: TAPD [1136062570001009838](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009838)
涉及仓库: ehub（Java 后端，主实现）、ehub-web（Vue2 前端）、**ehub-ai-workbench**（新建 `agent` 模块）

## Problem Statement

供应商线下协议价依赖人工逐条录入。采购/销售拿到线下谈价的报价截图（微信截图、纸质拍照），需要对照 1688 货源或自有商品逐条手工敲「哪个商品、多少钱」。SKU 多、家数多时一次几十上百条，效率低且极易错漏；一旦价格录错会直接影响采购付款校验与毛利口径。同时缺少可信的录入痕迹，换人维护后无从追溯。

本特性要解决的是「录入」这一段：让用户把截图丢进系统，由 AI 先摘出「SKU 线索 + 单价」，用户核对并绑定到具体供应商与我方商品后保存。**不解决**下游如何消费这批价格（读取侧另立需求）。

## Solution

在既有「商品价格」页的协议价区新增「AI 导入」入口，五步闭环：

**上传图片 → LLM 解析（接口直出前端，不落库）→ 页面展示候选并允许编辑校验 → 用户勾选绑定供应商 + 我方商品 → 选择保存方式（新增 / 覆盖）逐条写库**。

结果落到一张全新的独立表 `supplier_offline_agreement_price`，粒度 `(goods_id, supplier_id)`，单值价。不写旧的 `third_ali_product_info.price_info`，不影响复购合约。

## User Stories

**解析入口与上传**

1. As a 采购员，我希望在商品价格页点「AI 导入」直接打开导入弹窗，so that 不用离开当前工作上下文。
2. As a 采购员，我希望一次能上传多张报价截图（≤20 张），so that 一个供应商的多页报价能一次处理完。
3. As a 采购员，我希望只能上传 jpg/png/webp，非图片文件被前端拦住并提示，so that 不会因为传错文件浪费一次解析。
4. As a 采购员，我希望能看到已上传图片的缩略图并能删除某一张后重新解析，so that 传错图时不用关掉整个弹窗重来。
5. As a 采购员，我希望上传后立刻看到「解析中」的加载态，so that 我知道系统在工作而不是卡死。

**LLM 解析结果**

6. As a 采购员，我希望一张图里若有多个 SKU，AI 能把它们拆成多条候选，so that 不用为每个 SKU 单独截一张图。
7. As a 采购员，我希望每条候选只包含「SKU 线索 + 单价」，so that 结果简洁、我要补的只有绑定关系。
8. As a 采购员，我希望 SKU 线索可以是 1688 商品 ID、商品链接或 skuId 中任意一种，so that 无论截图里写了什么都能被识别。
9. As a 采购员，我希望明显错误的数据（缺价格或价格非正数）不要出现在候选列表里，so that 我拿到的候选都是可直接核对的。

10. As a 采购员，当 AI 输出被 markdown 代码块或解释性文字包裹时，我希望系统仍能正确解析出候选，so that 不会因为模型话多就整批失败。
11. As a 采购员，解析失败时我希望看到可读的错误说明并能一键重试，so that 偶发模型抖动不会让我重走上传流程。

**候选表格编辑与校验**

12. As a 采购员，我希望候选以表格呈现，列出 SKU 线索与识别单价，so that 我能一眼扫完。
13. As a 采购员，我希望直接修改某条候选的单价，so that AI 识别错一位数时我改掉即可。
14. As a 采购员，我希望直接修改某条候选的 SKU 线索（粘贴 1688 链接或 ID），so that 模型识别错商品时我能手工纠正。
15. As a 采购员，我希望删除不想纳入的候选行，so that 只提交我确认过的部分。
16. As a 采购员，我希望线索无法自动命中本地商品的行被标黄，so that 我知道优先核对哪几行。
17. As a 采购员，我希望标黄的行可以勾选「待确认」以记录我已人工核对，so that 团队协作时能看出哪些行是人工把关过的（标黄不阻断提交）。
18. As a 采购员，我希望候选表格里的结果在我关闭弹窗或刷新页面前一直保留，so that 我可以慢慢核对而不担心丢数据。
19. As a 采购员，我希望一旦关闭弹窗未提交，这些候选就彻底丢弃，so that 系统里不会留下半成品脏数据。

**绑定供应商与我方商品**

20. As a 采购员，我希望为每条候选单独选择供应商，so that 一张图里不同 SKU 属于不同供应商时也能正确处理。
21. As a 采购员，我希望选定供应商后，系统按 LLM 给的 1688 线索推荐该供应商名下的我方商品，so that 多数情况下我只需确认默认项。
22. As a 采购员，我希望推荐的商品下拉允许我手工改成别的商品，so that AI 线索模糊时我仍能正确绑定。
23. As a 采购员，我希望多选若干候选后一次性绑定同一个供应商，so that 同一供应商的多条候选不必逐条点。
24. As a 采购员，我希望未同时绑定供应商和我方商品的候选不会被保存，so that 不会产生无主的协议价记录。
25. As a 财务，我希望系统在提交时校验「所选商品确实属于所选供应商名下的供货范围」，不满足时该条失败并说明原因，so that 不会出现张冠李戴的价格。

**保存方式与提交**

26. As a 采购员，我希望提交时选择「新增」模式，此时若某条 `(商品, 供应商)` 组合已存在协议价，该条被拒绝并提示改用覆盖，so that 不会在不知情的情况下覆盖已有价格。
27. As a 采购员，我希望提交时选择「覆盖」模式，此时已存在的组合更新价格、不存在的组合直接新增，so that 换报价单时能一次刷新整批。
28. As a 采购员，我希望选择「覆盖」后有一个二次确认，明确告出将被覆盖的条数，so that 我不会误操作把一批价格刷掉。
29. As a 采购员，我希望同一批提交只能统一选「新增」或「覆盖」，so that 一批数据的变更语义清晰可解释。
30. As a 采购员，我希望提交后逐条告诉我哪条成功、哪条失败以及失败原因，so that 我能只修失败的那几条再提交一次。
31. As a 采购员，我希望失败的行在表格中保留并标红，so that 不用重新解析一遍。
32. As a 采购员，我希望改写失败行后只重新提交失败行，so that 已成功的行不会被重复处理。

**数据与追溯**

33. As a 运营主管，我希望每次保存都在应用日志里留下操作人、时间、图片数、提交条数与逐条结果，so that 出现价格问题时能通过日志平台检索追责。
34. As a 财务，我希望新表记录每条协议的创建人与更新人及时间，so that 主数据本身自带审计痕迹。
35. As a 采购员，我希望重复提交同一批数据不会产生重复记录或重复更新计数，so that 网络重发不会造成脏数据。

**边界与兼容**

36. As a 开发人员，我希望本特性完全不读写 `third_ali_product_info.price_info`，so that 既有人工协议价与复购合约快照数据零风险。
37. As a 采购员，我希望既有的手工协议价编辑功能保持原样可用，so that AI 导入是个增量能力而非替换。
38. As a 测试人员，我希望 `agent` 模块与现有 AI 分析模块（`analysis`）在包级完全隔离，so that 新模块的改动不会波及既有分析链路。
39. As a 运维人员，我希望 AI 解析的调用量、失败率与耗时都有埋点与告警，so that 异常用量能被及时发现（本期不做限流）。
40. As a 开发人员，我希望解析能力以 `agent` 模块下的独立能力实现且不依赖 `analysis` 包，so that 后续把 `analysis` 的 AI 底层能力迁入 `agent` 时仍有清晰的边界可以扩展。
41. As a 开发人员，我希望 `agent` 模块为未来的其它 Agent 能力留出并列位置，so that 新增能力不必重构现有结构。
42. As a 架构守护者，我希望 `open` 层的 Controller 保持极薄、只调 `agent` 的 named interface，so that 对外契约层不会长成新的业务域。

## Implementation Decisions

### 仓库与模块边界

- **three repos**：ehub（后端主体）、ehub-web（前端）、ehub-ai-workbench（新建 **Agent 模块**）。
- **workbench 新建顶层 `agent` 模块（Q47）**：`agent` 的定位是**以 Agent 角色对 tenant 提供服务**，与 `analysis`/`chat`/`conversation` 平级；内部**扁平**放置能力目录。文档中称 `agent/agreement-price`（人类可读名），**Java 包名为 `agent.agreementprice`**（连字符去重，与文档名一一对应，Q50）。不设 `capability`/`skill` 中间层。
- **与 `analysis` 完全隔离**：`agent` 与 `analysis` **互不 import**；`analysis` 的 `AnalysisArchTest` 三条守护规则（只有 `AbstractAiAnalysis` 子类可依赖 `LlmClient`、dashscope SDK 仅限 `aiinfra.llm`、analysis 各业务域不得互相依赖）扫描范围仅 `analysis` 包，本模块不受其约束、也不修改它。
- **禁止复用 `analysis.aiinfra.llm` 的任何类型**（`LlmClient`/`LlmResult`/`LlmException`/`BailianLlmClient`/`BailianJsonLlmClient`）。`agent.agreementprice` 自建多模态端口与自有 DTO。LLM 编排逻辑存在两份实现（`analysis` 一份、`agent` 一份）是**有意接受的成本**，换取模块边界清晰与后续迁移的决策空间。
- **AI 公共层的时机（Q48）**：本期**不**在 `agent` 下预设 `aiinfra`/`infra` 目录。待未来把 `analysis` 的底层 AI 能力真正迁入时，再抽出 `agent` 下的公共子包（命名届时再定）。避免现在留下空壳结构。
- **HTTP 出口归 `open`（Q49）**：遵循 `open` 模块 package-info 的既有纪律（**不放业务实现**），新增**薄适配 Controller**，只做参数校验 + 调用 `agent` 发布的 named interface + 响应包装。
- **Spring Modulith 约束**：`agent` 为顶层模块，对外能力经 named interface（如 `ParseApi`）暴露；`agent` 只可依赖 `core`/`config`，不依赖 `analysis`、`chat`、`conversation`、`open`；`modulith.verify()` 必须通过。

### ehub-ai-workbench 侧（`agent` 模块）

- **对外接口（`open` 层薄适配）**：`POST /open/agreement-price/parse`，Controller 放 `open` 模块（`AgreementPriceOpenController`），只做参数校验 + 调 `agent` named interface + 响应包装；业务实现在 `agent.agreementprice`。
- **入参**：图片 URL 列表（图片已由 ehub 上传至 OSS，URL 带时效签名 ≤1h；workbench 不拉取 ehub 存储、不接收 base64）。
- **出参**：候选数组，元素形状 `{ sku: string, price: decimal }`；模型输出由百炼 `response_format.json_schema` 强制为 `{"candidates": [{"sku": string, "price": number}]}`（`strict=true`，根为 object），未识别到报价行时 `candidates` 为空数组，解析层负责解包。
- **多模态调用**：`agent.agreementprice` 内 `BailianVisionClient` 直接调用百炼多模态接口（**不复用** `analysis.aiinfra.llm`），
  输入（图片 URL + 固定提示词），输出原始文本；解析层负责从文本中提取 JSON 数组（容错 markdown fence / 前后解释文字）。
- **schema 校验失败策略**：单条不合法（缺 `price` / price 非数字 / price ≤ 0 / `sku` 空白）→ 直接丢弃并记 warn 日志，不进响应；整体不可解析 → 返回可读错误码，前端可原样重试。
- **不做跨图合并/去重**：一张图可输出多条候选，多图结果直接拼接返回，交由用户在页面决策（Q40）。
- **无状态**：不落库、不加 Redis 锁、不做服务端会话；超时由调用方 Feign 侧控制（建议 60s）。
- **提示词管理**：提示词与模型名/采样温度均为 `agent` 模块内常量（不设配置项），不接入 `analysis` 的 `AiAnalysisPrompt` 体系（复用会引入跨模块依赖）；后续随 AI 公共层下沉一并统一。
- **审计埋点**：操作人取自请求 token 解析后的 `UserContext`（`AuthUserFilter` 写入，不在请求体中传递，避免调用方伪造）；记录调用量、失败率、耗时与 token 用量到应用日志，不做租户限流（Q44）。
- **未来演进**：`agent` 定位为后续所有 Agent 能力的落点；`analysis` 的 AI 底层能力（`aiinfra` 的 llm / run / text / 提示词服务）迁入时，在 `agent` 下新建公共子包并逐步让 `analysis` 反向依赖，届时再定包名与迁移节奏。

### ehub 侧

- **新增表** `supplier_offline_agreement_price`（tenant_100 schema）：

  | 字段 | 类型 | 说明 |
  |---|---|---|
  | id | BIGINT PK AUTO_INCREMENT | 主键 |
  | goods_id | BIGINT | 我方 `goods_base_info.id` |
  | supplier_id | INT | 供应商 ID |
  | price | DECIMAL(12,2) | 协议价（元，不含税） |
  | crt_time / crt_user / crt_name / crt_host | DATETIME / VARCHAR(255) | 创建审计 |
  | upd_time / upd_user / upd_name / upd_host | DATETIME / VARCHAR(255) | 更新审计 |

  唯一键 `uk_goods_supplier (goods_id, supplier_id)`。**不建任何日志表/批次表/明细表**（r6）。
- **`goods_id` 语义已核实**：`third_ali_product_info.goods_id` 与 `goods_base_info.id` 直接相等（Mapper 多处 `gbi.id = tapi.goods_id`），因此新表 `goods_id` 落 `goods_base_info.id`，与现有货源 CRUD 口径一致。
- **新增 Feign 客户端**：ehub 侧新增指向 workbench 的解析调用方法（延续既有 `AiWorkbenchFeign` 模式与 `ObjectRestResponse` 包装），超时 60s；DTO 放 ehub-common 共享包，避免两仓库各写一份。
- **新增服务**：`SupplierOfflineAgreementPriceService`
  - `parse(imageUrls)` → 透传 workbench 结果（thin proxy，仅做参数校验与异常翻译）
  - `save(cmd)` → 逐条校验 + upsert，返回逐条结果
  - `suggestGoods(supplierId, sku)` → 该供应商名下候选商品列表
- **保存语义**（唯一键驱动）：
  - 模式 `INSERT_ONLY`：`(goods,supplier)` 已存在 → 该条失败，原因「已存在协议价，请改用覆盖」；不存在 → 插入。
  - 模式 `UPSERT`：存在 → 更新 `price` 与 `upd_*`；不存在 → 插入。
  - 逐条独立事务，单条失败不影响其他条。
- **提交期归属强校验（Q42）**：`(supplierId, goodsId)` 必须落在「该 supplier 名下 1688 货源行映射出的 goods 集合」内，否则该条失败并返回可读原因。该校验在保存路径执行，不在前端信任。
- **不做智能合并**：同一 `(goods,supplier)` 在一次提交中出现多条时按顺序处理，后者覆盖前者（实现期也可直接判重失败，需在接口文档写明）。
- **幂等**：依赖唯一键自然幂等；新增模式重复提交被拒、覆盖模式重复提交价格不变（r6）。不引入客户端 UUID 或去重存储。
- **日志**：`log.info` 结构化输出操作人、时间、图片数、提交条数、逐条成败、总耗时；不落表（r6）。

### ehub-web 侧

- 入口：既有商品价格页的协议价区新增「AI 导入」按钮，打开向导弹窗。
- 三步向导：① 上传（多图、缩略图、可删）→ ② 解析中（加载态 / 失败可读 / 一键重试，纯前端重发）→ ③ 候选确认表。
- 候选表列：选择框、SKU 线索（可编辑）、单价（可编辑）、待确认勾选、供应商（下拉）、我方商品（下拉，按供应商联动）、删除。
- 顶部工具条：全局保存模式单选（新增 / 覆盖）、批量绑定供应商、提交。
- 覆盖模式提交前二次确认，明示覆盖条数。
- 提交后逐条结果回显（成功/失败分色），失败行保留并支持「仅重提失败行」。
- 候选状态只在组件内保存，关闭弹窗即清空，不落 localStorage/sessionStorage。

### 交互契约（前端 ↔ ehub）

- `POST /supplier/offline/agreement/price/parse`（图片 URL 列表 → 候选数组）
- `GET  /supplier/offline/agreement/price/suggest-goods`（supplierId + sku → 候选商品列表）
- `POST /supplier/offline/agreement/price/save`（模式 + 逐条候选 → 逐条结果）
- 保存响应需包含每条的下标、成败、失败原因，便于前端精确回填。

## Testing Decisions

**好测试的标准**：只断言外部行为——给定输入断言输出（候选数组形状、失败码、主表最终行与 `price` 值、逐条结果）。不 mock 被测对象内部协作细节，不断言私有方法，不依赖真实大模型网络。

**Seam A — ehub-ai-workbench `agent.agreementprice` 能力**

- 被测：解析编排服务（mock `BailianVisionClient`，不触发真实网络）
- 用例：
  1. 正常 JSON 数组 → 候选全量返回
  2. 输出被 markdown fence 包裹 / 前后有解释文字 → 仍能提取
  3. 缺 `price` / `price ≤ 0` / `sku` 空白 / 条目非对象 → 该条丢弃并记日志，其余照常返回
  4. 完全无法解析 → 抛出可读异常（前端可用）
  5. 空图片列表 / 图片数超上限 / 非 http(s) 来源 → 参数错误
  6. 一图多 SKU：返回多条，不合并
  7. 模型返回空数组（图片不符合结构）→ 空候选，不报错
- 先例：`MonitorIntlLogisticsAnalysisServiceTest`（mock 依赖 + service 直测，JUnit5 + Mockito）。

**Seam B — ehub `SupplierOfflineAgreementPriceService`**

- 被测：保存编排服务（mock 主表 mapper + 货源查询 mapper）
- 用例：
  1. `INSERT_ONLY` + 已存在 → 该条失败，原因可读
  2. `INSERT_ONLY` + 不存在 → 插入成功
  3. `UPSERT` + 存在 → `price` 更新、`upd_*` 刷新
  4. `UPSERT` + 不存在 → 插入成功
  5. 归属校验：`(supplier, goods)` 不在该供应商供货范围 → 该条失败，说明原因
  6. 逐条事务：N 条中 1 条失败，其余仍落库
  7. 未绑定 supplier 或 goods 的候选 → 不产生任何持久化
  8. 幂等：覆盖模式重放同值 → 价格不变
- 先例：`RepurchaseContractSyncComponentApTierTest`、`GoodsSourceBizTest`（Mockito 直测 biz/service）。

**Seam C — 架构守护（workbench）**

- 断言 `agent` 模块不 import `analysis` 包内任何类型；复用既有 `ModulithTest` 的 `modules.verify()`，并新增一条 `agent` 模块专属的 ArchUnit 规则（或直接在评审中人工把关，实现期取其一）。
- 另需断言 `open` 层的新 Controller 不含业务逻辑（只调 `agent` named interface），维持 `open` 模块「不放业务实现」的纪律。
- 先例：`AnalysisArchTest`、`ModulithTest`。

**前端**：ehub-web 无测试基建（package.json 无 test script），沿用人工验收清单：
入口可达 / 图片类型与数量边界 / 加载中与失败重试 / 标黄与待确认 / 双绑定与批量绑定 / 覆盖二次确认 / 逐条成败回显 / 仅重提失败行 / 关闭弹窗候选清空。

## Out of Scope

- **Excel / CSV 导入**（v1 仅图片）。
- **下游读取切换**：下单预览价格、付款/毛利校验、待下单待付款清单标签、协议价管理页、报表读取新表——全部另立需求。
- **写入旧通道**：不写 `third_ali_product_info.price_info`；既有人工编辑路径保持原样。
- **复购合约（repurchase）** 双侧任何改造。
- 起批量 / 阶梯 / 多档价 / 运费 / 备注维度（新表仅单值 `price`）。
- 解析结果的任何服务端持久化（无候选表、无批次表、无明细表、无日志表）。
- 批次撤销与跨会话续作。
- 协议价历史版本查询/对比 UI。
- **AI 底层能力下沉为公共基础设施**：本期不做（Q48：等 `analysis` 的 AI 能力真正迁入 `agent` 时再抽公共子包）。
- 租户级限流与配额（只有埋点与告警）。
- 存量 `price_info` 中的线下协议价迁移到新表。
- 旧 `price_info` 人工编辑路径的停写下线。

## Further Notes

- **实现顺序建议**：`agent.agreementprice`（含 seam A 测试）→ `open` 薄 Controller → ehub 建表 + 保存服务（含 seam B 测试）→ ehub Feign 接线 → 前端向导。前端可先用 mock 响应并行开发。
- **`agent` 模块的后续演进路线（供 spec 外参考）**：本期 `agent` 只有 `agreementprice` 一个能力目录；下个能力（如客户画像解析）落 `agent.<capability>` 并列即可（命名转换规则同 Q50：连字符去掉、全小写）。待迁入 `analysis` 的 AI 底层能力时，再讨论 `agent` 下公共子包命名（`infra` / `aiinfra` / `foundation` 均可），届时 `analysis` 反向依赖 `agent`，形成「Agent 平台层 ← 各分析域」的依赖方向。
- **两个仓库的 DTO 共享**：解析请求/响应的 DTO 放 ehub-common，workbench 侧依赖该包还是各写一份，实现期定；若各写一份，需在接口文档中锁定字段名与序列化格式，并用契约测试防漂移。
- **提示词与模型**：结构由百炼 `response_format.json_schema` 强制（`{"candidates": [{"sku": string, "price": number}]}`，`strict=true`，根为 object），提示词只约束取值口径；模型名与采样温度在代码内以常量固定（不设配置项），模型未识别到报价行时 `candidates` 返回空数组。
- **`price` 口径**：DECIMAL(12,2)，按元、不含税；与财务口径若有差异需在实现前对齐。
- **`goods_id` 索引**：除唯一键外，建议加 `supplier_id` 单列索引以支撑「按供应商查协议价」的后续读取需求。
- **术语**：GLOSSARY.md 建议增补「线下协议价（独立表）」并与「旧通道协议价（`price_info` 人工元素）」「复购合约价」明确区分。
