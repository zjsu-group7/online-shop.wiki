# 挑战需求 A：周琳皓—浏览搜索与客户查询

> 状态：实现与三方联调完成，PR #9 待审核合并
>
> 分支：`feature/iteration2-zhoulinhao-browse-orders`
>
> 日期：2026-10-21

## 一、完成范围

- `GET /api/products`：分页、名称/描述关键词、二级类别、发布时间/价格排序。
- `GET /api/products/{id}`：有序多图、安全富文本详情。
- `GET /api/seller/customers`：全部注册客户、电话脱敏、成功/失败统计。
- `GET /api/seller/customers/{id}/orders`：指定客户成功/失败购买历史。

未修改商品发布、库存、状态机、买家登录或下单逻辑。精确请求与响应契约见《接口设计》9.5～9.6。

## 二、实现结构

- `ProductQueryService` 独立承担公开查询；`ProductRepository` 增加 Specification 能力。
- 列表使用 `ProductSummaryView`，不传输详情富文本和内部交易字段；返回封面 `imageUrl` 与单元素 `images` 兼容前端。
- 详情复用李婉婷的 `ProductImageRepository` 与安全富文本结果。
- `SellerCustomerQueryService` 只读复用李宇轩的 `Customer / CustomerOrderLink`。
- 客户历史复用买家“我的订单”终态聚合，保证双方成功/失败口径一致。
- 卖家接口继续由现有 `/api/seller/**` 拦截器统一鉴权。

## 三、实测记录

专项测试：

```text
mvn -B -Dtest=BrowseAndCustomerQueryIntegrationTest test
Tests run: 10, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

全量构建：

```text
mvn -B clean package
Tests run: 61, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
生成 target/online-shop.jar
```

JAR 实际启动后完成：类别树 → 卖家登录 → 发布商品 → 组合条件列表 → 商品详情 → 注册客户 → 卖家客户列表。

| 检查项 | 实测 |
|---|---|
| 类别、发布、列表、详情、注册、客户列表 HTTP 状态 | 全部 200 |
| 本机 H2 空载列表耗时 | 26 ms（小样本，非压力测试） |
| 列表是否包含完整 description | 否 |
| 详情是否包含 script | 否 |
| 存量单图回退 | 通过 |
| 客户电话 | `138****1234` |

自动测试覆盖分页 12、状态过滤、关键词/类别组合、四种排序、通配符转义、非法参数、多图顺序、富文本 XSS、存量单图、角色鉴权、脱敏、终态统计、客户隔离和 404。

三方临时集成分支同时接入华天遥状态机与邱圣洁前端：

```text
mvn -B clean package
Tests run: 75, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

页面实测通过：关键词搜索、二级类别、价格排序、详情多图与安全富文本、卖家客户列表、客户购买历史；实际成交后库存扣减并直接下架，客户历史显示“交易成功”。

## 四、尚未解决的问题

1. 当前 Java 代码使用 `customers + customer_order_links`，迁移 SQL 另有 `buyers`，通知要求又是 `intention.buyer_id`；须由李婉婷统一迁移口径。
2. 主干仍保留旧口令码与撤销意向后端能力；按分工不由本模块修改。
3. 通知引用 SRS 第 10 章，但当前 v3 仅有第 1～9 章；本实现按 SRS 第 3～6、8～9 章及《接口设计》完成。

## 五、提交说明

- 代码只提交到个人功能分支，通过 PR 合并，不直接修改 `main`。
- 华天遥与邱圣洁代码仅在本地临时集成分支验证，不混入周琳皓个人 PR。
- 功能分支：`feature/iteration2-zhoulinhao-browse-orders`
- Pull Request：[PR #9 · 周琳皓浏览搜索与客户查询](https://github.com/zjsu-group7/online-shop/pull/9)
