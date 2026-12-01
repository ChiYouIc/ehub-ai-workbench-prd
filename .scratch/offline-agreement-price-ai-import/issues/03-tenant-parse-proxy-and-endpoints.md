# 03: ehub 解析代理 + 商品推荐 + 保存接口（ehub）

**What to build:** ehub 面向页面暴露三个接口，把 workbench 的解析能力与本地保存能力接成一条可调用的链路：传图片 URL 拿到候选、给供应商+线索拿到推荐商品、提交候选完成落库。前端不需要直连 workbench。

**Blocked by:** 01, 02

**Status:** done

- [x] 新增 Feign 客户端调用 workbench `POST /open/agreement-price/parse`，超时 60s，沿用既有 `AiWorkbenchFeign` 模式与 `ObjectRestResponse` 包装
- [x] 请求/响应 DTO 落 `ehub-common` 共享包，两仓库字段名与序列化格式一致
- [x] 暴露 `POST /supplier/offline/agreement/price/parse`：透传 workbench 结果，仅做参数校验与异常翻译
- [x] 暴露 `GET /supplier/offline/agreement/price/suggest-goods`：入参 supplierId + sku，返回该供应商名下候选我方商品列表
- [x] 暴露 `POST /supplier/offline/agreement/price/save`：入参为全局模式 + 逐条候选，返回逐条结果
- [x] 解析请求只传图片 URL；操作人由 workbench 从请求 token 解析（`AuthUserFilter` → `UserContext`），不随请求体传递
- [x] 保存路径不信任前端传入的归属关系，一律在服务端复验
- [x] `log.info` 结构化输出：操作人 / 时间 / 图片数 / 提交条数 / 逐条成败 / 总耗时
- [x] 三个接口均可用 curl 打通（含错误路径返回可读原因）
- [x] 不引入任何客户端幂等键或去重存储
