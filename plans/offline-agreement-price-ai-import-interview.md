# Grilling 决策记录 — 供应商线下协议价 AI 录入

> 日期：2026-11-30
> 模块：offline-agreement-price-ai-import（ehub + ehub-web）
> 需求来源：TAPD [1136062570001009838【新功能】供应商协议价新增线下协议价录入（LLM 解析图片/表格）](https://www.tapd.cn/36062570/prong/stories/view/1136062570001009838)
> 状态：已确认（v0.2）。生效决策 = r2 表 + Q21–Q30；Q1–Q5 的原推荐已被 r2 推翻，保留编号仅为溯源。标注「假设」的条目为评审时可否决的默认值。
> 相关工程：ehub（Java 后端）+ ehub-web（Vue2 前端）+ **ehub-ai-workbench**（r2 新增解析深模块）

## 一、探索得到的事实前提

| # | 事实 | 出处 |
|---|---|---|
| F1 | 人工协议价元素结构：`third_ali_product_info.price_info` JSON 数组元素 `{num(起批量), price, freight, remark, orderRemark}`，与复购合约快照元素（`repurchase:true`）共存 | ehub `ThirdAliProductInfo.java` `price_info` 字段；ehub-web `utils/priceInfo.js` |
| F2 | 现有录入页面：商品价格 Tab `views/goods/goodsBaseInfo/contractPrice.vue`（`thirdAliProductInfoList` + `updateThirdAliProductInfo`）；采购订单编辑 `editProductInfo*.vue` | ehub-web |
| F3 | 保存接口：`POST /third/ali/product/info/update`（`ThirdAliProductInfoController`） | ehub |
| F4 | ehub 已有百炼非流式 Agent 调用封装 `AiAnalysisService#analysis(List<MessageParam>)`（配置项 `bailian.analysisAppId`+apiKey），已用于「合作供应商分析」等批量文本解析。**r2 后该路径不再作为本特性落点，仅作对照背景** | ehub-tenant `service/ai/AiAnalysisService.java`、`agent/app/BailianAppClient.java` |
| F5 | **（r2 关键锚点）** workbench 已有 LLM 端口：`analysis/aiinfra/llm/LlmClient` + `BailianLlmClient`/`BailianJsonLlmClient`；`pom.xml` 已引入 `com.alibaba:dashscope-sdk-java`；`/chat/sse` 只做流式对话 | ehub-dev/ehub-ai-workbench `analysis/aiinfra/llm/`、`pom.xml:179`、`chat/controller/AiChatController.java` |
| F5a | **（r2 关键锚点）** ehub→workbench 既有通道：`ehub-tenant/feign/AiWorkbenchFeign` (`@FeignClient("ehub-ai-workbench")`) 已有 `/open/intlLogistics/analysis-exists` 一例；网关 application.yml 已注册 `ehub-ai-workbench` 路由；对外接口统一前缀 `/open/**` | `feign/AiWorkbenchFeign.java`、`open/controller/CustomerAnalysisOpenController.java`、`ehub-gate/.../application*.yml` |
| F6 | 前端有成熟上传组件：`components/UploadExcel/index.vue`、`components/Upload/*`；后端有 Excel 工具 `common/util/excel/ExcelUtils.java`、`CsvUtils.java`、`@ExcelFieldMapping` 注解体系 | ehub-web、ehub-common |
| F7 | ehub 已有图片 OSS 上传链路（`ImageInfoController#fileUpload`/`GoodsImageController#upload` 等），图片可直传 OSS 后把 URL/二进制交给模型 | ehub |
| F8 | 前端 ehub-web **无单元测试基建**（package.json scripts 无 test）；后端 JUnit4+Mockito 先例多（如 `RepurchaseContractSyncComponentApTierTest`） | package.json、ehub 测试目录 |

## 二、第一轮问题（Q1–Q11）

| # | 决策点 | 选项 | 推荐 | 结论 |
|---|---|---|---|---|
| Q1 | LLM 调用落点 | A) ehub-tenant 新增多模态调用 B) 复用 workbench 对话 C) 其它 | A | **A（采用）** |
| Q2 | 输入形态范围 | A) 仅图片 B) 图片 + Excel/CSV C) 图片 + Excel/CSV + 纯文本粘贴 | B | **B（采用）；纯文本单条手录不进 LLM，作为独立基础能力保留** |
| Q3 | 输出契约 | A) SKU×档位 `{1688商品/链接、skuId可选、num、price、freight、remark}` B) 仅 SKU 固定单价 | A | **A（采用）**；严格 JSON schema 校验 |
| Q4 | 供应商关联 | A) 页面上先选供应商 B) LLM 识别供应商名模糊匹配 C) 两者都要 | A | **A（采用）**；表头自带供应商名只做一致性提示 |
| Q5 | 解析→保存流程 | A) 候选列表人工确认后保存 + 导入结果页 B) 自动全量入库事后纠错 | A | **A（采用）** |
| Q6 | 候选与本地货源匹配 | A) 按 offerId/skuId/链接自动匹配，未匹配允许手工挂或标记待关联 B) 仅精确 specId 才候选项 | A | **A（采用）**；未关联时**可保存**（价格先生效，货源关联后续补齐），见 Q12 |
| Q7 | 幂等与覆盖 | A) 同档覆盖并留版本痕迹 B) 追加由用户选择 C) 拒绝重复 | A | **A（采用）** |
| Q8 | 事务范围 | A) 整批原子 B) 逐条事务 + 逐条状态可重试 | B | **B（采用）** |
| Q9 | 权限与入口 | A) 沿用商品价格页权限，页内入口 B) 新菜单 + 新权限码 | A | **A（采用）** |
| Q10 | 低置信处理 | A) 报错重传 B) 候选标黄进入列表 C) 永远产出 | B | **B（采用）** |
| Q11 | 独立 OCR 前置 | A) 不需要 B) 需要 | A | **A（采用）**，质量不足再评估 |

## 二·补、用户 r2 修订（2026-11-30 用户直接下达的口径变更）

> 本轮不是问答，是用户对 v0.1 草案的显式修订。**原 Q1–Q5 的推荐答案被推翻**，下游派生问题重新编号进第三轮；引用时被 r2 覆盖的条目以本表为准。

| # | 议题 | v0.1 推荐 | **r2 决策（用户原话）** |
|---|---|---|---|
| R-Q1 | LLM 调用落点 | ehub-tenant 内新增多模态调用 | **放到 `ehub-ai-workbench`** |
| R-Q2 | 输入形态 | 图片 + Excel/CSV | **当前只做图片输入**（Excel/CSV 暂不做） |
| R-Q3 | 输出契约 | SKU×档位 `{num,price,freight,...}` | **LLM 侧只输出「SKU + 协议价」**（不含起批量/运费/备注等结构化字段） |
| R-Q4 | 供应商关联 | 上传前先在页面选定供应商 | **解析出结果后，用户在页面勾选绑定供应商（保存时落库）** |
| R-Q5 | 解析→保存流程 | 候选列表确认后保存 + 导入结果页 | **上传图片 → LLM 解析 → 页面展示 → 勾选绑定供应商 → 选择保存方式（覆盖 / 新增）** |

## 三、第二轮（在第一轮答案上展开的新前沿，Q12–Q20）

❓ **Q12** - **未关联本地货源时的保存口径**（Q6 的落地细节）：候选若始终未挂到 `third_ali_product_info` 行，是否允许保存？
➡️ 推荐：**允许保存「协议价草稿」（不落价格生效库）**，但须在导入结果页持续显示「未关联货源」，并禁止在付款校验/毛利计算中作为 AP 价使用；一旦后续关联到具体货源行，价格即刻生效（一次性写入 `price_info`）。
✅ 结论：**采用**（价格生效以「已关联」为前提，不留无主生效价）。避免脏数据进采购校验链路。

❓ **Q13** - **批次模型的归属**：一次上传产生一个「导入批次」。批次记录放哪？
➡️ 推荐：新建轻量表 `*_offline_price_import_batch`（tenant_100 schema）+ `*_offline_price_import_item`，与业务解耦、便于追溯与重跑；不塞进 `price_info`。
✅ 结论：**采用**。

❓ **Q14** - **协议价版本留痕的范围**：本次导入是否必须同时交付「变更前后快照」的版本历史？
➡️ 推荐：**是**——每次通过本功能保存，都写一条变更记录（操作人、时间、来源=AI 导入、变更前后档位快照），与 repurchase-contract-price 中承诺的「协议价版本留痕」对齐。
✅ 结论：**采用**（合入既有 ai 或 common 审计惯例，不落新表亦可接受，但生效口径要明确）。后经复核：为控制本特性范围，**版本留痕列为 v1.1 增强**，v1 只在导入记录里留存原始提交快照。

❓ **Q15** - **阶梯档位的边界规则**：LLM 输出的 `num` 允许重叠/非递增吗？
➡️ 推荐：提交前**强校验**——`num` 严格递增且 >0、相邻档位区间连续（前一档起点即下一档终点）、`price`>0；不满足直接判该条失败并给出可读原因。
✅ 结论：**采用**。

❓ **Q16** - **运费缺失的处理**：LLM 从图中常见「运费面议/含运费/不包邮」等模糊表述。
➡️ 推荐：解析契约要求每条必带 `freightType`（固定/包邮/到付/面议）+ `freight` 数值（面议可为 0 并标记需人工核对）；缺字段视为低置信（Q10 标黄）。
✅ 结论：**采用**。

❓ **Q17** - **重新解析 / 失败重试**：允许对同一文件重新发起解析吗？
➡️ 推荐：同一导入批次允许一键「重新解析」最多 3 次（含 LLM 调用次数上限），超出转人工；批次维度，不产生新批次。
✅ 结论：**采用**。

❓ **Q18** - **性能与并发预算**：单次上传规模上限？
➡️ 推荐：v1 限 20 张图 或 1 个表格文件（≤200 行）；单批次 LLM 调用总时长 ≤ 90s，超时逐条降级为失败。
✅ 结论：**采用**。

❓ **Q19** - **对外查询/purchase 流程的兼容性**：本次只新增协议价写入通道，不改动查询与下单/付款读取逻辑？
➡️ 推荐：**是**，v1 只新增「录入」通道并复用既有 `price_info` 结构与下游消费；任何旧逻辑零改造（除读取侧能展示本轮新增的低置信标记属未来增强）。
✅ 结论：**采用**。

❓ **Q20** - **灰度与回滚**：是否需要按租户/用户灰度？
➡️ 推荐：v1 直接全量发布（能力入口天然收敛在既有权限页内），异常通过批次撤回（按批次号批量撤销已落库条目 + 还原上一版 `price_info`）兜底。
✅ 结论：**采用**；实现期补一条「批次撤销」接口。

## 三·补、第三轮（r2 前提下的新前沿，Q21–Q30）

❓ **Q21** - **workbench 侧接口形态**（r2 R-Q1 落地）：ehub 调 workbench 走哪条通道？
➡️ 推荐：**沿用现有 `AiWorkbenchFeign` + `/open/**` 风格**，在 workbench 新增 `/open/agreement-price/parse`（同步、结构化返回）。解析幂等由 ehub 侧批次号保证；同步调用设独立超时（默认 60s，可配）。
✅ 结论：**采用**（不新开网关路由，与 `/open/customer/{id}/analysis-exists` 同前缀规范）。

❓ **Q22** - **多模态能力落点**：workbench 的 LlmClient 当前只接文本（`call(prompt)`），图片怎么进？
➡️ 推荐：**在 `aiinfra/llm` 端口旁新增「多模态解析端口」**（吃 image url/base64 + prompt，返回 JSON 文本），实现类直连百炼 dashscope vision 模型（复用已有 SDK 依赖与 apiKey 体系）；ehub 不接触任何 LLM SDK。同步返回，复用 `LlmException`/`LlmResult` 语义。
✅ 结论：**采用**。

❓ **Q23** - **图片存储**：workbench 如何拿到图片？
➡️ 推荐：** ehup 既有的上传链路先把图片落到 OSS，把 URL/可访问地址随请求交给 workbench**（workbench 不反向拉取 ehub 存储，避免跨库耦合）；URL 需带时效签名（≤1h）。
✅ 结论：**采用**（若后续要解耦，再改传 base64，不在 v1 范围）。

❓ **Q24** - **「SKU + 协议价」的语义**（R-Q3 关键细化）：LLM 说的 SKU 指什么，协议价的粒度？
➡️ 推荐：SKU = **1688 商品标识线索**（优先 offerId / 链接 / skuId，至少有其一）；**协议价 = 单价 + 起批量档位**，即 `{sku线索, num(起批量下限), price}`——这是协议价的最小可用单元，运费/备注仍由用户在前端手工补全。理由：现有人工协议价元素就是 `{num, price, freight, remark}`，LLM 给前两维即可入库。
✅ 结论：**采用**（若产品坚持只回一个「单一价」不进阶梯，则按扩展决策降级：以固定价单档保存，见 Q26）。

❓ **Q25** - **页面保存口径**（R-Q4/R-Q5 的关键歧义）：候选「勾选绑定供应商」时是否需要同时绑定到具体 1688 货源行？
➡️ 推荐：**两件事合一**——用户在候选上通过「选择供应商」触发候选货源行建议（按 LLM 的 offerId/link/skuId 自动匹配 `third_ali_product_info`），确认后写该行的 `price_info`。**未绑定的候选不落库**（不做草稿态，避免无主价格）。原 Q12「草稿可存」被 r2「保存时落库」覆盖。
✅ 结论：**采用**（比 v0.1 更强约束：必须完成 supplier+货源绑定才可生效）。

❓ **Q26** - **保存方式「覆盖 / 新增」的定义**（R-Q5）：
- **新增** = 在同一货源行的 `price_info` 数组中追加候选档位元素（保留原档）
- **覆盖** = 用候选替换该行价格（v1 覆盖**合并后的人工协议价子档**，具体口径两种取一）
➡️ 推荐：**覆盖 = 全量替换该行人工协议价列表**（用户勾选「覆盖」即放弃原协议价，提交前二次确认）；**新增 = 仅追加**。freightType/remark 缺失时按现状默认（freight=0，remark 空），并保留「低置信」视觉标记由用户核对。
✅ 结论：**采用**（不做「按 num 合并同档」这种智能合并，避免与复购合约元素语义打架）。

❓ **Q27** - **批次与留痕的最小集**（受 r2 简化输入影响，是否还需要批次表）：
➡️ 推荐：**保留最小批次表**（一次上传=一行批次：操作人、时间、原图、成功数、失败数），但**拆掉 Q13/Q14 的明细级完整审计**；明细直接在批次下一张轻表落地即可，不做跨批次检索。
✅ 结论：**采用**（一张批次表 + 一张明细表，够用且成本可控）。

❓ **Q28** - **成败口径**（r2 简化后的简化）：解析失败如何呈现？
➡️ 推荐：LLM 返回严格 JSON schema，非法条目整条失败；解析失败可重试 ≤3 次（重发同一批图），仍失败则该批次置失败并允许下载/复制失败原因。**「逐条事务」仍保留**（保存阶段一条失败不影响其他条）。
✅ 结论：**采用**（Q8 保留，不受 r2 影响）。

❓ **Q29** - **低置信标黄**是否在 r2 下仍有意义？
➡️ 推荐：**保留**，但触发条件收紧：仅在 LLM 自述 `confidence < 0.8` 或识别的 SKU 线索无法自动匹配本地货源行时标黄。
✅ 结论：**采用**（Q10 保留）。

❓ **Q30** - **权限/入口**是否随 r2 调整？
➡️ 推荐：**维持 Q9**——入口挂在既有「商品价格」页的协议价区，页面权限沿用；保存动作额外要求「已绑定供应商+货源行」这一业务前置，非新增权限码。
✅ 结论：**采用**。

## 三·补二、用户 r3 修订（2026-11-30 提供新表 DDL，第三次重构）

> r3 推翻 v0.2 的落库契约：不再写 `third_ali_product_info.price_info`，改为独立新表。连带影响：Q24（num 阶梯）、Q25（绑定三级货源行时生效）、Q26（覆盖/新增语义）全部重排进第四轮。

**R-Q12-B（数据表）**：用户给出的原始 DDL（含明显笔误）：

```sql
CREATE TABLE supplier_offline_agreement_price
(
  id          bigint         PRIMARY auto_increment comment '主键id',
  goods_id    BIGINT                   DEFAULT NULL COMMENT '商品id',
  supplier_id INT                      DEFAULT NULL COMMENT '供应商ID',
  price       DECIMAL(12, 2)         DEFAULT '0.00' COMMENT '价格',
  crt_time    DATETIME                 DEFAULT NULL,
  crt_user    VARCHAR(255)             DEFAULT NULL,
  crt_name    VARCHAR(255)             DEFAULT NULL,
  crt_host    VARCHAR(255)             DEFAULT NULL,
  upd_time    DATETIME                 DEFAULT NULL,
  upd_user    VARCHAR(255)             DEFAULT NULL,
  upd_name    VARCHAR(255)             DEFAULT NULL,
  upd_host    VARCHAR(255)             DEFAULT NULL
) comment '供应商线下协议价';
```

**规范化修正**（PRD/spec 按此为准；明显笔误修掉）：`id BIGINT PRIMARY KEY AUTO_INCREMENT`。另建议建表时补 `UNIQUE KEY uk_goods_supplier (goods_id, supplier_id)`，见 Q34。

**读出的关键语义**：
- 粒度 = `goods_id × supplier_id`，**单值 `price DECIMAL(12,2)`**——**不含起批量、不含阶梯、不含 1688 offerId/specId**。
- `goods_id` 需澄清指向（Q33）。从表名与需求语境推断为「我方 `tenant_goods_base_info.goods_id`」，即挂在我方商品+供应商维度，而非 1688 货源行维度。
- 审计字段沿用现有 `BaseEntity`/`crt_*`/`upd_*` 惯例。

## 三·补三、第四轮（r3 前提下的新前沿，Q31–Q37）

❓ **Q31** - **新表与现有人工协议价元素的关系**（r3 直接后果）：独立表是**替代**还是**并存**现有人工维护路径？
➡️ 推荐：**v1 通过 AI 入口只写新表，不再写 `price_info` 中的人工协议价元素**；既有「商品价格」页的手工编辑/导入先维持原状，待读取侧切换完成后（Q32）再评估停写下线。
✅ 结论：采用（AI 通道 = 新表唯一写入口；旧通道暂共存）。

❓ **Q32** - **下游读取切换范围**（本特性是否需要带下游改造）：
A) 全量切换：下单预览价格校验、付款/毛利校验、待下单清单标签、协议价管理页都改读新表
B) **写入先行**：本特性只交付新表 + AI 写入通道；下游读取切换另立需求/PRD
C) 双读合并（新表 OR `price_info` 任一有值即用）
➡️ 推荐：**B**。理由：DDL 只描述了新表本身，读取侧契约涉及采购/付款多点改造，与 AI 入口耦合进本 PRD 会让一个本来清晰的特性背面附带巨大回归面。但要在定版前由需求方确认；若需求方坚持"本迭代必须能用于采购"，则升级到 A 并显著扩大范围。
✅ 结论：**采用 B**（本 PRD 收敛为"AI 录入写新表 + 批次/明细留痕"；下游切换在 Further Notes 记为后续工作）。**r5 revision**: 用户拒答该项并直接下达 R-Q6-C/D，明确本 PRD 只做「解析直出前端 + 保存入新表」，不涉下游读取。**有效口径以 r5 为准**。

❓ **Q33** - **`goods_id` 指向与绑定方式**：前端"绑定供应商"时是否同时绑定我方商品？
A) **绑定 supplier_id + goods_id 二元组**（新表 PK/UK）；选定供应商后，从该供应商对应的 `third_ali_product_info` 货源行取候选 goods，或直接从全部 goods 中检索
B) 仅绑 supplier_id，goods_id 从 LLM 识别直接得到
➡️ 推荐：A。LLM 只回 SKU 线索（模糊文本或 1688 链接），不可能稳定映射到我方 goods_id，必须由用户在页面上明确选定。
✅ 结论：采用（绑定动作 = 「供应商 + 我方商品」两必填；1688 线索只用于快速筛选候选 goods）。

❓ **Q34** - **扁平单值价下的「新增 / 覆盖」语义**：
➡️ 推荐：建表加 `UNIQUE KEY uk_goods_supplier (goods_id, supplier_id)`；
- **新增** = 插入一条 `(goods, supplier, price)`，若已存在则拒绝并提示"已存在，请改用覆盖"；
- **覆盖** = 按 `(goods, supplier)` upsert，更新 `price` 与 `upd_*` 审计。
"新增/覆盖"在 UI 上的呈现收敛为：提交时**逐条**判定——候选 (goods, supplier) 在主表中不存在时自动走新增；存在时按用户选定的模式强制拒绝或强制覆盖（不提供智能合并）。
✅ 结论：采用。

❓ **Q35** - **起批量/阶梯在新模型中的处置**：DDL 无 num 字段。
➡️ 推荐：**v1 不再支持阶梯**；`price` 为单值。若截图/业务确有阶梯报价，用户在 v1 只能挑其中一档录为该 SKU 的协议价（或留入 `remark` 由用户手填），阶梯能力留作 v1.1。LLM 输出相应精简为 `{skuHint, price}`，`num` 从 schema 中移除。
✅ 结论：采用（原 Q24 撤销）。

❓ **Q36** - **与复购合约（`third_ali_product_info.price_info.repurchase`）的关系**：
➡️ 推荐：**完全解耦**。本特性既不读也不写 `price_info`，repurchase 元素零受影响；原 PRD 中「剥离—还�A repurchase 元素」的契约一并作废。
✅ 结论：采用。

❓ **Q37** - **批次/明细审计与撤销**（新表之外是否需要辅助表）：
➡️ 推荐：批次表 + 明细表保留（结构同 Q27），用于解析失败重试与**批次撤销**（撤销 = 用明细表中保存的上一次 `price` 快照对已覆盖条目做还原，新增条目做物理/软删）。生效口径仍是主表；主表仅承载当前态。
✅ 结论：采用；「撤销」实现细节在 spec 与 DDL 评审阶段固化。

## 三·补四、用户 r4 修订（2026-11-30：解析结果不落库，接口直出前端）

> 直接推翻 v0.3 的「批次明细表保存候选快照」设定；q7/Q27/Q28 的重试语义随之重排。

| # | r4 决策 |
|---|---|
| R-Q6-C | **LLM 解析结果不入库**：`POST /open/agreement-price/parse` 的返回直接给前端展示；不存在解析中间态存储。 |
| R-Q6-D | 用户在页面上对每条候选做**校验与编辑**（价、SKU 线索、绑定对象），保存动作才写业务表；未绑定完整的候选不产生任何持久化数据。 |
| R-Q27r | 「导入明细表」降级——候选级持久化取消；是否需要**仅含元信息的最轻批次表**由用户随后拍板（见 Q38）。 |
| R-Q28r | 「解析重试」由"重发同一批图"退化为纯前端行为（再次调用 parse 接口即可），不再依赖服务端批次状态机。 |

**连带影响**：aesthetic "批次撤销" 在 v1 层面存疑（因为生效表的数据本身有 `upd_*` 痕迹，但批量还原需要知道"本次批改了哪些行"——若批次完全不落库则需换设计）。冲突解决进 Q39。

## 三·补五、用户 r4 交互轮（2026-11-30 澄清 Q38/Q35/Q34/Q39）

> 由 r4 直接引出的四问，与用户交互确定。

| # | 问题 | 推荐 | **用户答案** |
|---|---|---|---|
| Q38 | 批次/明细表形态（r4 后无候选持久化需求） | A) 轻量操作日志 B) 完整批次+明细 C) 完全无痕 | **A 轻量操作日志**：只记谁、何时、用了几张图、提交了哪几条；不存候选明细 |
| Q39 | 是否保留"批次撤销" | A) 放弃，靠主表审计 B) 保存时记差异快照 C) 降级单条撤销 | **放弃**：靠主表 upd_* 审计追责即可 |
| Q35 | 阶梯处理（新表单值价） | A) 单档 LLM 只取一个价 B) 多档并列需扩表 C) 提示用户分次 | **用户原话："这个版本的协议价就只有一个"——即 A 单档**；多档另议 |
| Q34 | 保存模式 | A) 全局二选一 B) 行级可选 C) 自动分流 | **A 全局二选一**：同一批只能选覆盖或新增 |

## 三·补六、用户 r5 交互轮（2026-11-30 澄清 Q40–Q44）

| # | 问题 | 推荐 | **用户答案** |
|---|---|---|---|
| Q40 | 一张图含多个 SKU 的解析策略 | A) LLM 拆多条 B) 一图一条 C) 不限制但去重 | **A**：LLM 拆多条；用户自行挑选纳入的行 |
| Q41 | 低置信展示方式 | A) 标黄+待确认复选，不拦截硬提交 B) 必须手工确认才可提交 C) 仅显数字 | **A** |
| Q42 | 绑定 goods 来源边界 | A) 限本 supplier 名下货源映射 B) 任意 C) 允许但警告 | **自定义**："goods 在提交保存时做验证"——理解为后端在提交时强制校验「候选 goods 属于该 supplier 名下的 1688 货源行集合」，不符合即拒（等同 A，详见 PRD） |
| Q43 | 操作日志保留期 | A) 现有审计惯例 B) 永久 C) N 天 | **A** |
| Q44 | 成本保护 | A) 日限额+并发上限 B) 不限 C) 只监控告警 | **C**：只做监控告警，不限流 |

## 三·补七、用户 r6 修订（2026-11-30：不建操作日志表，只打应用日志）

> 推翻 Q38 的「轻量操作日志表」。

| # | r6 决策 |
|---|---|
| R-Q38-C | **不建任何操作日志/批次表**：解析与保存过程只写应用日志（log.info/log.warn），不落独立存储表。 |
| R-Q43r | Q43「日志保留期」**作废**（无表可留）；应用日志的留存由现有日志平台策略决定，不属本特性范围。 |
| R-Q44r | Q44 成本保护不变：只做埋点与告警（走应用日志），不限流。 |
| R-Q45 | **幂等方案改写**：原先"客户端 UUID 写入操作日志做一次性去重"作废；改为**完全依赖主表唯一键 `(goods_id, supplier_id)`** 的自然幂等——新增模式下重复提交被唯一键拒绝；覆盖模式下重复提交结果相同、`upd_*` 刷新但价格不变（天然幂等）。 |

**遗留影响**：无埋点数据可做"谁改了什么"的查询能力，追责只能靠主表 `crt_*`/`upd_*` 字段 + 应用日志检索（与 Q39 放弃批次撤销一致）。

## 三·补八、/to-spec 阶段架构澄清（2026-11-30，Q46）

❓ **Q46** - **workbench 侧模块归属**：解析能力是复用 `analysis` 模块（含 `aiinfra.llm` 的 `LlmClient`/`Bailian*`）还是独立建模块？
➡️ 建议（原）：在 `analysis/aiinfra/llm` 旁新增 `VisionLlmClient` 端口，紧贴现有 LLM 端口。
✅ **用户裁定（否决建议）：该功能不属于 AI 分析模块，不得使用 `analysis` 下任何模块内容；新建一个全新模块承载解析能力。`analysis` 中与 AI 相关的底层能力是否需要再提炼（下沉为公共基础设施），仍有待商榷，本期不做。**

**落地口径**：
- workbench 新建 `agreementprice`（协议价解析）模块，包级与 `analysis` 完全平级、互不 import。
- 该模块自建多模态调用端口（如 `VisionLlmClient`）与 DTO，**不依赖 `analysis.aiinfra.llm` 的任何类型**（`LlmClient`/`LlmResult`/`LlmException`/`Bailian*` 一律不复用）。
- `analysis` 模块的 `AnalysisArchTest` 三条守护规则不受影响（扫描范围仅 `analysis` 包）；新模块的架构约束由 spec 明文规定，不修改既有守护测试。
- 这意味着 LLM 调用编排逻辑存在**两份（analysis 一份、agreementprice 一份）**，是有意的成本，换取模块边界清晰与后续「是否下沉公共 AI 基建」的决策空间。

## 三·补九、Agent 化定位与模块规划（2026-11-30，Q47–Q49）

> 用户提出：workbench 应以**Agent 角色对 tenant 提供服务**；且**未来 `analysis` 中的底层 AI 能力都会迁入独立的 Agent 模块**，需提前规划。原「新建 agreementprice 模块」的命名与定位作废。

**已探明的现有结构**（事实前提）：
- workbench 顶层模块：`analysis`、`chat`、`conversation`、`core`(OPEN)、`config`(OPEN)、`api`(OPEN)、`external`(OPEN)、`open`(CLOSED)
- `open` 模块 package-info 明文：「**不放业务实现**，跨模块复用能力一律走对应已发布 API（named interface），本包仅保留参数校验 + 组合查询这类薄服务」
- `analysis/aiinfra` 是 analysis 内部共享 AI 层（`llm` 端口、`run` 流水线模板、`text`、提示词服务），即未来要迁出的那部分

| # | 问题 | **用户裁定** |
|---|---|---|
| Q47 | 模块命名与能力组织 | **C**：顶层新建 `agent` 模块，其下**扁平**放 `agent/agreement-price`（不设 `capability`/`skill` 中间层） |
| Q48 | AI 底层能力位置 | **C**：暂放能力目录内（`agent/agreement-price` 自带 LLM 端口），**真迁移 analysis 能力时再抽公共层**；本期不预设 `agent/aiinfra` |
| Q49 | HTTP 出口归属 | **A**：`open` 层新增薄适配 Controller，调用 `agent` 模块对外发布的 named interface |

**由此确定的规划约束**：
1. `agent` 是顶层 Spring Modulith 模块，**与 `analysis` 完全平级、互不 import**；`agent` 为 CLOSED 或默认模块，对外只经 named interface 暴露能力。
2. **禁止依赖 `analysis` 任何类型**（含 `aiinfra.llm` 的 `LlmClient`/`LlmResult`/`LlmException`/`Bailian*`）；`agent/agreement-price` 自建端口与 DTO。
3. `open` 模块保持"不放业务实现"的既有纪律：Controller 极薄，只做参数校验 + 调用 `agent` 的 named interface + 响应包装。
4. 未来 analysis 的 AI 底层能力迁入时，才在 `agent` 下抽公共子包（如 `agent/infra` 或 `agent/aiinfra`）——本期**不预留**该目录，避免空壳结构。
5. `modulith.verify()` 必须通过；`agent` 只可依赖 `core`/`config`。

## 三·补十、包名与 seam 复核（2026-11-30，Q50）

| # | 问题 | **用户裁定** |
|---|---|---|
| Q50 | `agent` 下能力子包的 Java 包名（`agreement-price` 含连字符，Java 不合法） | **`agent.agreementprice`**（连字符去重，与文档展示名 `agent/agreement-price` 一一对应） |
| — | Seam 复核 | 三条 seam（A: agent 解析编排 mock `VisionLlmClient`；B: ehub 保存服务 mock mapper；C: 架构守护）**均确认，不新增** |

**命名约定**：文档/沟通中用 `agent/agreement-price`（人类可读），代码中一律 `agent.agreementprice`。后续新增能力沿用同一转换规则（连字符去掉、全小写）。

## 四、假设声明（r2/r3/r4 + r5 交互轮累积后的最终收敛）

| 项 | 现口径 |
|---|---|
| R-Q1 | LLM 落点 = `ehub-ai-workbench`，经 `AiWorkbenchFeign` `/open/**` 调用 |
| R-Q2 | v1 仅图片输入；Excel/CSV 移出 |
| **R-Q6-C** | **解析结果不落库（关键修订）**：接口直出前端；无候选级持久化、无导入明细表 |
| R-Q6-D | 页面编辑校验双绑定后才保存入库 |
| Q24/Q35（用户原话"就只有一个"） | 单值价，无起批量/阶梯/运费 |
| Q34 | 全局二选一保存模式（覆盖/新增） |
| Q38 | ~~轻量操作日志表~~ → **r6 推翻：无任何日志表，只打应用日志** |
| Q39 | 放弃批次撤销，靠主表 `upd_*` 审计 |
| Q33 | `goods_id` = `tenant_goods_base_info.id`（已由 Mapper `gbi.id = tapi.goods_id` 核实） |
| Q32/r5 | 下游读取切换不在本 PRD 范围 |

无遗留需评审时可否决的假设项；本轮之后 interview 的「硬约束」节即最终口径。

## 五、给实现/下游文档的硬约束（r4 后最终版，以防丢失）

1. **架构**：LLM 调用全部收敛在 `ehub-ai-workbench`；ehub 只通过 `AiWorkbenchFeign` + `/open/**` 触发解析与查询，不出现任何 LLM SDK 依赖。
2. **输入**：v1 仅图片（≤20 张）；先落 OSS 拿带签名 URL，交给 workbench 多模态解析；不支持 Excel/CSV。
3. **输出契约**：`POST /open/agreement-price/parse` 返回严格 JSON schema 数组，每条 = `{skuHint: {offerId?\|link?\|skuId/specId?}, price, confidence?}`；非法整条失败；schema 由 workbench 强校验。
4. **不落库的解析中间态**：解析结果由接口直出前端展示；无任何候选级存储（无导入明细表）。
5. **数据落地**：新建独立主表 `supplier_offline_agreement_price( goods_id, supplier_id, price DECIMAL(12,2), crt_*, upd_* )`，唯一键 `(goods_id, supplier_id)`；`goods_id` = 我方 `tenant_goods_base_info.id`（已由 Mapper `gbi.id = tapi.goods_id` 确认）。
6. **AI 通道不再写 `third_ali_product_info.price_info`**；既有人工元素与 repurchase 快照元素均不受影响。
7. **生效前提**：候选必须完成「供应商 + 我方商品」双绑定才能保存；未绑定不落库。
8. **保存模式**：全局二选一（同一批只能覆盖或新增）；不做智能合并。
9. ~~操作日志：建轻量操作日志表~~ → **r6：不建任何表，只打应用日志**（log.info 记录谁/何时/几张图/提交几条/逐条结果）。
10. **幂等靠主表唯一键**：无日志表可用，新增模式重复提交被 `uk_goods_supplier` 拒绝即天然幂等；覆盖模式重复提交价格不变。
11. 页面入口挂在既有「商品价格」协议价区，权限沿用页面权限；低置信标黄由用户核对。
