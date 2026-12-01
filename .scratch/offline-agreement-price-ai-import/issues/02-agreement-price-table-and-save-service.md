# 02: 线下协议价表 + 保存服务（ehub）

**What to build:** ehub 落一张全新的独立表承载供应商线下协议价，并提供保存服务：给定一批已绑定 `(供应商, 我方商品, 价格)` 的候选，按「新增」或「覆盖」模式逐条写入，返回逐条成败。不触碰旧的 `third_ali_product_info.price_info`。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] 建表 `supplier_offline_agreement_price`（tenant_100 schema），字段 `id / goods_id / supplier_id / price DECIMAL(12,2) / crt_* / upd_*`
- [ ] 唯一键 `uk_goods_supplier (goods_id, supplier_id)`；另加 `supplier_id` 单列索引
- [ ] `goods_id` 落我方 `goods_base_info.id` 语义（与 `third_ali_product_info.goods_id` 等价，已由既有 Mapper 联表口径核实）
- [ ] 实体 / Mapper / Service 落地，实体沿用项目审计基类惯例
- [ ] 保存模式 `INSERT_ONLY`：已存在 → 该条失败，原因「已存在协议价，请改用覆盖」；不存在 → 插入
- [ ] 保存模式 `UPSERT`：存在 → 更新 `price` 与 `upd_*`；不存在 → 插入
- [ ] 逐条独立事务：N 条中 1 条失败，其余仍然落库
- [ ] 提交期归属强校验：`(supplierId, goodsId)` 必须落在该 supplier 名下 1688 货源行映射出的 goods 集合内，否则该条失败并给出可读原因
- [ ] 未同时绑定 supplier 与 goods 的候选：不产生任何持久化
- [ ] 幂等：覆盖模式重放同值 → 价格不变，仅 `upd_*` 刷新
- [ ] 返回逐条结果（下标 / 成败 / 失败原因），供前端精确回填
- [ ] 不建任何日志表 / 批次表 / 明细表
- [ ] Seam B 单测（mock 主表 mapper + 货源查询 mapper）：8 类用例全部覆盖