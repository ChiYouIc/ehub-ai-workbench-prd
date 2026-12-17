# 07: 跨仓联调与验收（全链路）

**What to build:** 三个仓库的改动合到一起后，走通完整闭环并从使用方视角确认没有副作用：图片进、协议价落库、旧通道数据零影响。

**Blocked by:** 06

**Status:** ready-for-agent

- [ ] 三仓联调：ehub-web → ehub → workbench → 百炼 → 回程落库，全链路走通
- [ ] workbench 的 `agent` 与 `analysis` 模块互不影响：既有分析链路回归通过
- [ ] `modulith.verify()` 与既有 `AnalysisArchTest` 全绿
- [ ] 确认 `third_ali_product_info.price_info` 在本特性全流程中零读写
- [ ] 确认复购合约（`repurchase` 元素）数据零影响
- [ ] 确认既有手工协议价编辑功能行为未变
- [ ] 人工验收清单逐项过：多图上传 / 类型与数量边界 / 解析失败重试 / 标黄与待确认 / 双绑定与批量绑定 / 覆盖二次确认 / 逐条成败 / 仅重提失败行 / 关闭即清空
- [ ] `GLOSSARY.md` 增补「线下协议价（独立表）」，与「旧通道协议价（`price_info` 人工元素）」「复购合约价」区分
- [ ] 应用日志能按操作人检索到一次导入的完整痕迹
- [ ] 跨服务调用异常（workbench 超时 / 不可用）时，前端拿到可读提示且无脏数据落库