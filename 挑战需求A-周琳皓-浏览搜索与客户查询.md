# 挑战需求 A：周琳皓—浏览搜索与客户查询

> 状态：实现与三方联调完成，PR #9 已合并；迭代 3 质量强化见第六节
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

## 六、迭代 3 质量强化：交易回归与浏览性能

### 6.1 与上一轮的区别

| 对比项 | 挑战需求 A（上一轮） | 迭代 3（本轮） |
|---|---|---|
| 目标 | 把浏览搜索与客户查询功能实现并联调 | 验证功能在完整链路、边界输入和重复请求下是否可靠 |
| 主要工作 | 列表、搜索、类别筛选、排序、详情、客户列表与购买历史 | 交易成功/失败回归、搜索/类别/分页边界、列表/搜索性能测试 |
| 验证重点 | 接口能正确返回数据，页面能够使用 | 状态联动正确、异常输入稳定、响应时间满足 SRS 指标 |
| 自动测试 | 浏览查询 10 例，三方集成共 75 例 | 浏览查询增至 12 例、商品交易增至 16 例，全项目共 79 例 |
| 成果物 | 业务代码、接口说明、联调记录 | 回归测试、性能脚本、原始 CSV、测试记录、Wiki 与 PR |

### 6.2 实现与验证方法

1. 先对照本轮分工、Wiki 接口设计和主分支代码，确认已有业务功能无需重复修改，本轮只补测试及证据。
2. 使用 Spring Boot、JUnit 5 和 MockMvc 设计两条完整交易链路：
   - 成功：公开浏览 → 选定买家 → 商品冻结并从列表消失 → 成交扣库存并直接下架 → 意向状态联动。
   - 失败：选定买家并冻结 → 标记失败并重新排队 → 库存不变、商品恢复在售、买家回到队尾。
3. 为 `GET /api/products` 增加边界验证：无匹配关键词、101 字关键词、特殊字符、越界页、`size=1/100/0`、无商品类别和发布时间排序。
4. 扩展 PowerShell 计时脚本，在独立 H2 内存库预置 60 件在售商品；每个接口预热 5 次后连续请求 100 次，记录平均响应、P95、最大值、吞吐量和错误率。
5. 最后执行 `mvn clean package`，确认新增测试没有破坏其他模块，并将脚本、CSV、测试记录和 Wiki 一并提交。

### 6.3 本轮实测结果

```text
Tests run: 79, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

| 接口 | 请求数 | 平均响应 | P95 | 吞吐量 | 错误率 |
|---|---:|---:|---:|---:|---:|
| 商品列表 | 100 | 11.64ms | 15.24ms | 82.74 req/s | 0% |
| 搜索 `test` | 100 | 12.28ms | 15.56ms | 79.03 req/s | 0% |
| 搜索“手机” | 100 | 10.90ms | 13.76ms | 88.79 req/s | 0% |

三个接口平均响应均低于 13ms，满足 SRS「列表页常规响应不超过 2 秒」的要求。该结果是本机单线程连续请求，用于验证基础响应性能，不等同于多人并发容量。

### 6.4 成果展示与提交

- 网站截图：证明关键词搜索、二级类别筛选、价格排序和分页能够组合使用。
- 性能结果截图：证明三个接口各测试 100 次，响应时间、吞吐量和错误率均有实际记录。
- 构建结果截图：证明全项目 79 项测试全部通过并成功生成可运行 JAR。
- 代码与成果物分支：`feature/iteration3-zhoulinhao-regression-performance`，提交 `209b722`。
- Pull Request：[PR #11 · 迭代3交易回归与浏览性能测试](https://github.com/zjsu-group7/online-shop/pull/11)（已提交，待组长审核合并）。
- 汇总记录：见《[第3次测试记录](第3次测试记录)》第八节及《[第3次阶段性评审报告](第3次阶段性评审报告)》。
