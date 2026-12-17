# 02: 分析输入全量字段接入（workbench 只读 mapper）

**What to build:** 在 01 核心链路基础上，把分析输入扩展到生产实际全量字段：直连 tenant 库建只读 mapper，查监控表、订单、物流轨迹、审批售后工单、订单备注等分析所需数据并组装进提示词输入；「物流公司反馈」例外经 `ehub-logistics` 既有接口 `/warehouse/queryAfterSalesLogistics` 获取（Q41，复用 workbench `RestClient + LoadBalancerInterceptor` 先例，请求组装所需表均 tenant 库只读直查）。完成后单条监控记录的分析结果与生产 ehub 旧链路的分析输入口径一致（数据面全量），供 06 查询迁移与 08 存量重分析消费。

**Blocked by:** 01（workbench 分析核心链路）。

**Status:** ready-for-agent

- [ ] 分析输入覆盖旧链路全部数据源（监控、订单、物流、审批售后工单、订单备注 + 仓库「物流公司反馈」接口），以旧分析服务输入字段清单为准逐一核对
- [ ] 物流公司反馈：`int_original_logistics_number` 空或接口失败时该输入行按「无」兜底，不阻断分析（对齐旧链路空串兜底行为）
- [ ] 冗余查询列清单与现 intIndex 筛选参数集逐一比对，无遗漏无多余（以 spec/Q40 清单为准）
- [ ] 只读 mapper 直查 tenant 库，不引入任何写操作；仓库接口调用为只读 HTTP，无 openfeign 依赖
- [ ] 01 的集成测试在真实输入组装路径下保持通过（mock 边界外移到 mapper 层与仓库接口）
- [ ] 单条样本监控单走全量输入 → 真实百炼 → 新表落库，结果字段完整（`@Disabled` 手工运行）
