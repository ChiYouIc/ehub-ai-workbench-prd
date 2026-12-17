# 00: 数据库变更（人工执行 DDL：AI 分析新表 + 监控表加列）

**What to build:** 开发人员在 tenant 库手动执行本期两处数据库变更：① 创建 AI 监控分析新表 `ai_monitor_intl_logistics_analysis`（承载分析结果 + 冗余查询列，每单一条覆盖式）；② 监控表 `monitor_abnormal_international_logistics` 新增售后命中标记 JSON 列。DDL 由代码工程产出终版，此工单跟踪人工执行与各环境（测试/生产）落库确认。Agent 无法直接操作数据库，此单为人工工单。

**Blocked by:** None（可立即开始；终版 DDL 随工单 01/03 实现产出后执行）。

**Status:** completed（2026-09-17 用户确认已执行；各环境明细未回填本单）

- [ ] 测试环境执行：新表 DDL（结构以工单 01 产出终版为准，含 `uk_monitor` 唯一键、动作前缀索引）
- [ ] 测试环境执行：监控表新增售后命中 JSON 列（列名与快照结构以工单 03 产出终版为准）
- [ ] 生产环境在发布窗口执行同样变更（先于 workbench 新链路发布，见 spec 发布依赖顺序）
- [ ] 各环境执行后回填确认（表结构截图/DESCRIBE 结果记录于本单）

## 新表 DDL 草案（供工单 01 定稿；对齐 ai_customer_profile 纪律：控制面/数据面/失败面分离）

```sql
CREATE TABLE ai_monitor_intl_logistics_analysis (
  id                       BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
  monitor_id               INT NOT NULL COMMENT '监控记录ID，覆盖式锚点（join 监控表）',
  -- 冗余查询列（Q40 + r2：AI 分析页面实际使用的筛选；初始跟踪号/子状态/是否已付款/是否有售后/仓库售后单未作查询使用，不冗余）
  order_id                 BIGINT NOT NULL COMMENT '订单号（与 customer_order_id 二选一命中筛选）',
  customer_order_id        BIGINT NULL COMMENT '客户订单号',
  customer_id              INT NULL COMMENT '客户ID',
  tracking_number          VARCHAR(64) NULL COMMENT '跟踪号',
  warehouse_id             INT NULL COMMENT '仓库ID',
  manager_id               INT NULL COMMENT '跟单员ID',
  hypersku_status          TINYINT NULL COMMENT '监控状态',
  -- 数据面（仅成功覆盖；失败不动，保留上次成功结果）
  risk_level               TINYINT NULL COMMENT '风险等级：1高风险 2有风险 3已成功',
  suggested_actions        VARCHAR(256) NULL COMMENT '建议动作JSON数组（9项词表内多选，筛选键）',
  summary                  TEXT NULL COMMENT 'summary JSON：风险评估/进度总结/最新物流轨迹/物流公司反馈 4 字段',
  -- 失败面（失败仅回写此区）
  run_failed               TINYINT NOT NULL DEFAULT 0 COMMENT '最近一次分析失败：0成功 1失败',
  fail_type                VARCHAR(32) NULL COMMENT '失败类型：PARSE_INVALID_JSON / PARSE_VOCAB_VIOLATION / AI_CALL_ERROR / OTHER',
  run_error                VARCHAR(500) NULL COMMENT '失败原因摘要（≤500）',
  fail_count               INT NOT NULL DEFAULT 0 COMMENT '连续失败计数（成功清零；超阈值熔断跳过，待监控更新触发重启）',
  -- 控制面（行级抢占，与数据面分离）
  run_state                VARCHAR(16) NOT NULL DEFAULT 'IDLE' COMMENT 'IDLE / RUNNING：单语句原子 UPDATE 抢占，后到触发幂等跳过',
  -- 计量审计（对齐 ai_customer_profile 三件套）
  model                    VARCHAR(64) NULL COMMENT '分析所用模型',
  input_token              BIGINT NULL COMMENT '输入 token',
  output_token             BIGINT NULL COMMENT '输出 token',
  crt_time                 DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  upd_time                 DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  UNIQUE KEY uk_monitor (monitor_id) COMMENT '覆盖式 upsert 键：每单一条',
  KEY idx_actions (suggested_actions(64)) COMMENT '动作筛选下推',
  KEY idx_order (order_id),
  KEY idx_customer (customer_id),
  KEY idx_tracking (tracking_number),
  KEY idx_hypersku (hypersku_status),
  KEY idx_fail (run_failed, fail_count) COMMENT '失败面观测与熔断扫描'
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='AI 监控分析（国际物流监控，每单最新一条）';
```

### 关键写路径（对齐 ai_customer_profile，工单 01 实现依据）

| 时机 | 操作 |
|---|---|
| 触发抢占 | `UPDATE ... SET run_state='RUNNING' WHERE monitor_id=? AND run_state='IDLE'`；影响行数 0 = 分析中，本条增量消息直接 ack 跳过（幂等拒绝），全量扫描同理；首次分析先 INSERT 占位行（RUNNING） |
| 分析成功 | 覆盖式 upsert 数据面（risk_level + suggested_actions + summary + 冗余列 + token 三件套），run_state='IDLE'，run_failed/fail_type/run_error 清零、fail_count 归零 |
| 分析失败（JSON 非法 / 词表越界 / 调用异常） | run_state='IDLE'，run_failed=1，fail_type + run_error 记录，fail_count+1；**数据面不动（上次成功结果保留）** |
| 重试 | 失败行由下一轮定时全量自然重试（受控频率）；fail_count 超阈值（常量，建议 3）熔断跳过不再烧 token，待监控数据更新触发增量重新抢占（抢占时重置） |
| 增量消息业务异常 | 消息级 nack 不重回 → DLQ 留痕（表内失败面与消息级失败互不遮蔽） |

## 监控表加列草案（供工单 03 定稿）

```sql
ALTER TABLE monitor_abnormal_international_logistics
  ADD COLUMN after_sales_hit_snapshot JSON NULL COMMENT '售后命中标记快照（配置ID+动作+命中条件）';
```
