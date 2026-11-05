# 08: 卡点查询接口（分页列表 + 客户详情，直查来源表组装）

**What to build:** 让运营能「批量找异常客户」和「下钻单个客户卡点」：列表按类型/风险/客户/时间筛选，详情给出时间节点轨迹、LLM 风险结论与 DB 直查的客户信息。接口形态见 spec「接口」节。

- **卡点详情**：按 `customerId` 返回该客户当前卡点记录——**直查来源表组装**的时间节点轨迹（付款/下单/生成工单/采购付款/业务确认/备注）；**LLM 结论**（`risk_level` + `summary` 的 `overviews`/`reading`）；**DB 直查**的客户信息（关联 `customer`/`customer_extend`，与画像详情同模式）。
- **卡点分页列表**：参数含 `riskLevel`/`customerId`/`timeRange`（按 `upd_time` 判定）/`page`/`size`；每行 = 一个客户；展示字段 v1 仅 username（直查 customer 组装），**「最近付款时间/耗时/订单数/POD·要密数/工单类型」v1 不实现**（2026-11-05 需求方决策从 VO 移除）。**候选口径（付款/履约）不落库、不做筛选**（2026-11-05 决策删除 `stuck_types`）。
- **容错**：`summary` 解析失败仅告警、不阻断；未分析/失败行有空态标识（不误读为「无风险」）。
- **边界**：v1 **不支持按单号检索**；响应沿用工程统一包装。
- **隔离**：卡点查询不写入卡点表、不改画像表。

**契约引用:** [contract.md §1（响应包装）§2（接口 A/B 路径）§3.1–§3.5（`StuckPointPageParam`/`StuckPointPageVo`/`StuckPointDetailVo`/`StuckOverviewVo`/`StuckTimelineVo`）§4（枚举）§5（`summary`）](../contract.md)。

> **本工单是前后端的声明落点**：§3 的 VO 类名与字段由本工单**按契约原文落地**，09 前端按同名同字段绑定；实现期不得改动 §3/§4/§5 任何名称。

**Blocked by:** 01（卡点表/独立模块）、05（upsert 落库后才有可查数据）。

**Status:** ready-for-agent

- [ ] 列表接口：按 `riskLevel`/`customerId`/`timeRange`（`upd_time`）筛选准确，分页与排序稳定，响应符合统一包装（`TablePageResponse`）
- [ ] `StuckPointPageVo`/`StuckPointDetailVo`/`StuckOverviewVo`/`StuckTimelineVo` 与 contract §3 字段**逐字段一致**（名称/类型/注释语义；无 `stuckTypes`/`stuck_types`，2026-11-05 决策）
- [ ] 列表展示字段 v1 仅 username（直查 customer 组装）；其余展示字段不实现（2026-11-05 需求方决策从 VO 移除）
- [ ] 详情接口：时间节点轨迹完整（付款/下单/工单/采购付款/业务确认/备注），与来源表一致
- [ ] 详情三段齐全：客户信息（DB 直查，非 LLM 产出）、履约异常概览（`overviews`）、线索速读（`reading`）
- [ ] `summary` 缺失或解析失败时仅告警不阻断；未分析/失败行呈现空态标识
- [ ] 多条件组合筛选不丢行、不误命中；接口对前端可直接对拍
