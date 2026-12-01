# 01: agent 模块骨架 + 协议价解析能力（workbench）

**What to build:** workbench 新建顶层 `agent` 模块（Java 包 `agent.agreementprice`），以 Agent 角色对 tenant 提供协议价解析服务。给它一张或多张报价截图 URL，它能返回候选数组 `{sku, price}`（模型输出结构 `{"candidates": [{"sku": "", "price": 0}]}`）。该能力经 `open` 层薄 Controller 暴露为 `POST /open/agreement-price/parse`。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] 新建顶层 `agent` 模块，与 `analysis` / `chat` / `conversation` 平级；不设 `capability` / `skill` 中间层
- [ ] `agent` 只依赖 `core` / `config`，不依赖 `analysis` / `chat` / `conversation` / `open`；`modulith.verify()` 通过
- [ ] `agent.agreementprice` 内自建 `BailianVisionClient` 直接调百炼多模态接口，**不 import `analysis.aiinfra.llm` 任何类型**
- [ ] 输出结构通过百炼 `response_format.json_schema` 强制为 `{"candidates": [{"sku": string, "price": number}]}`（`strict=true`，根为 object）；未识别到报价行时 `candidates` 为空数组；模型名与采样温度在代码内固定为常量，不设配置项
- [ ] 提示词只约束取值口径（sku 原文、price 为不带货币符号的数字、一行一条、不编造）
- [ ] 解析层能从 LLM 原始文本中提取 JSON 数组，容错 markdown fence 与前后解释文字
- [ ] 单条 schema 校验：缺 `price` / price 非数字 / `price ≤ 0` / `sku` 空白 → 该条丢弃并记 warn 日志，不进响应；其余照常返回
- [ ] 整体不可解析 → 返回可读错误码，调用方可用
- [ ] 空图片列表 / 图片数超上限（20）/ 非 http(s) 来源 → 参数错误
- [ ] 一图可产出多条候选；多图结果直接拼接，不跨图合并去重
- [ ] 入参为图片 URL 列表（带时效签名），不接受 base64、不反向拉取 ehub 存储；操作人由用户 token 解析（`UserContext`），不随请求体传递
- [ ] 无状态：不落库、不加分布式锁、不做服务端会话
- [ ] 调用量 / 失败率 / 耗时 / token 用量写应用日志，不做租户限流
- [ ] Seam A 单测（mock `BailianVisionClient`）：上述 7 类用例全部覆盖
- [ ] 架构守护：`modulith.verify()` 通过并将其纳入 CI
