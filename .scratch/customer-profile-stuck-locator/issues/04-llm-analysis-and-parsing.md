# 04: LLM 履约风险分析、结构化输出解析与失败降级

**What to build:** 给定 03 产出的客户 Markdown 上下文，调用 LLM 得到该客户**采购端履约风险**的结构化结论，并能被下游稳定落库或在失败时安全降级。schema 与口径见 spec「LLM 履约风险分析」节。

- **调用形态**：沿用工程现有 LLM 客户端与**默认模型**（不为本模块单独选型）；system 只给角色/输出格式约束，user 消息**仅放 `input_text` 原文**（不再 JSON 包装）。
- **提示词归属（实现范围声明）**：**system prompt 与 user prompt 的具体文案由需求方（用户）本人编写**，实现方**不产出、不代写、不生成提示词内容**。实现方仅负责：① 预留提示词读取/拼装入口（方法签名 + 常量/占位位 + `TODO`，标注「提示词待需求方提供」）；② 落库 `input_text`（即 user prompt 原文）与审计字段；③ 解析 LLM 返回。若提示词暂缺，走失败面降级（`run_failed`/`run_error`），不阻塞编译与联调。
- **输出 schema**：`riskLevel`（中文「高/中/低/无」）+ `overviews`（1–5 条，每条 `factor`/`detail`/`reason`（可选））+ `reading`（≤300 字，采购端视角线索速读）。**不输出候选口径**（候选口径不落库、不出接口，2026-11-05 决策）。
- **投影规则**：`riskLevel` → `risk_level` 单列（映射 `HIGH/MEDIUM/LOW/NONE`）；`overviews` + `reading` + 其余字段**整包序列化进 `summary`(json)**，`summary` 为唯一事实源。
- **解析**：字段名与单位固定，保证可解析；`overviews` 条数越界（<3 或 >5）**v1 不补足、不裁剪**，如实写入并仅在解析告警中记录条数（概览因子枚举映射表为「实现期」未定项，解析侧只做非空与长度校验）。
- **降级**：LLM 超时/失败/输出不可解析 → 只回写失败面 `run_failed=1` + `run_error` + `fail_count` 累加，**不覆盖上一次成功结论**（`risk_level`/`summary` 保持原值，清空即视为本次未产出结论），不阻断任务、列表仍可展示。
- **审计**：记录 `model` / `input_token` / `output_token`；v1 不扩展 `cost` / `trace_id`。

**契约引用:** [contract.md §4（`riskLevel` 中英映射）§5（`summary` json 结构）](../contract.md)。**映射唯一来源 = 01 的 `RiskLevelEnum`**（本工单引用，不得自写映射）；`summary` 结构按 §5 原样序列化（含 `overviews`/`reading`，字段名冻结）。

**Blocked by:** 01（独立子模块与常量/枚举）。

**Status:** ready-for-agent

- [ ] 解析产物形态冻结：`risk_level`（英文枚举）+ `summary`（§5 结构），二者是 05 的唯一入参形态
- [ ] LLM 契约为纯文本 Markdown 请求体；对 mock 返回的固定 schema 解析得到正确的 `risk_level` 与 `summary`（overviews 1–5 条完整、reading ≤300 字）
- [ ] `riskLevel` 中文枚举 → `HIGH/MEDIUM/LOW/NONE` 映射正确；`summary` 可被序列化/反序列化且字段不丢
- [ ] `overviews` 越界（>5 或 <3）：如实写入 + 告警，不裁剪不补足
- [ ] 非法 JSON / 超时 / 空结论 → 走降级：仅回写失败面，`risk_level`/`summary` 保留上一次成功态
- [ ] 失败计数累加、成功清零语义正确（下游熔断/跳过依赖）
- [ ] 审计三件套（model/input_token/output_token）有值；请求体并断言**不含**客户信息字段
- [ ] 对真实模型的调用版本测试以 `@Disabled` 提供供手工运行，不依赖模型波动
