# 挑战需求 B：周琳皓订单核心域

## 本轮承担的工作

本轮从此前负责的浏览搜索与测试，转向订单核心后端：实现多商品下单、部分缺货处理、订单状态推进、取消与库存联动，并接入买卖家订单接口。功能代码通过 [PR #14](https://github.com/zjsu-group7/online-shop/pull/14) 合并；集成后的修正与测试通过 [PR #18](https://github.com/zjsu-group7/online-shop/pull/18) 合并。

| 任务 | 实现 |
|---|---|
| 订单模型与状态 | 复用李婉婷已建立的 `Order / OrderItem / OrderStatus`；五个业务进度状态单向推进，另有取消终态 |
| 购物车多选下单 | 从本人购物车选条目，一个订单含多个商品项；保存商品名和单价快照、数量、订单号、总金额 |
| 逐件缺货校验 | 按 `stock - lockedStock` 判断；可买条目下单，缺货/下架条目返回原因并留在购物车 |
| 整单取消 | 买家发货前、商家完成前可取消；释放每项锁定库存，订单保留为已取消 |
| 库存与订单列表 | 下单锁库存、完成扣库存、取消释放；本人订单按创建时间和 ID 倒序分页 |

## 协作与接口对接

- 复用李婉婷负责的订单实体、商品库存字段及库存锁定基础，在订单服务中实现下单、取消和完成时的联动。
- 与华天遥负责的购物车模块对接：按买家选中的购物车条目结算，缺货条目保留在购物车。
- 通过 `OrderGateway` 与李宇轩负责的买卖家订单管理接口对接：订单核心提供状态推进、取消和查询能力；邱圣洁负责的前端页面调用集成后的接口。
- 我负责的结算接口包括 `POST /api/customer/purchase-orders`、`GET /api/customer/purchase-orders?page=1&size=12` 和 `POST /api/customer/purchase-orders/{id}/cancel`，使用 `X-Token` 鉴权。集成后的买卖家接口包括 `GET /api/orders`、`POST /api/orders/{orderNo}/cancel`、`GET /api/seller/orders`、`POST /api/seller/orders/{orderNo}/advance` 和 `POST /api/seller/orders/{orderNo}/cancel`。

## 遇到的问题与处理

1. 多选商品中可能只有部分有货：逐件按 `stock - lockedStock` 校验；有货的生成一个订单，缺货的返回原因并留在购物车。
2. 下单后仍可能取消：用事务处理下单锁定、取消释放、完成扣减；商品行由 JPA 写锁保护，避免同时下单时超出可售库存。
3. 集成时发现状态跳级等冲突返回 400，与接口约定的 409 不一致：核对接口契约后修正服务层异常，并更新测试断言。
4. 原有单元测试模拟了 Repository，无法覆盖真实数据保存：补充 JPA 链路测试，检查部分缺货、金额、购物车条目和库存从锁定到扣减的变化。

## 验证与交付

- `OrderServiceTest` 3 项通过：部分缺货、价格/数量快照、取消释放、跳级拒绝、成交扣库存、发货后禁止买家取消。
- 全组集成后，2026-11-18 在当前主线基础上补做真实 JPA 链路测试：部分缺货仍生成订单、可售商品锁定库存、完成后扣库存并释放锁定；`OrderCorePersistenceTest` 1 例通过。
- 同日 `mvn clean package`：122 例，失败 0、错误 0、跳过 0，`BUILD SUCCESS`，生成 `target/online-shop.jar`。订单冲突码修正与新增测试已通过 [PR #18](https://github.com/zjsu-group7/online-shop/pull/18) 合并进 `main`。
- 详细接口与测试记录见 [`docs/zhoulinhao/挑战需求B-订单核心域-接口与测试记录.md`](https://github.com/zjsu-group7/online-shop/blob/main/docs/zhoulinhao/%E6%8C%91%E6%88%98%E9%9C%80%E6%B1%82B-%E8%AE%A2%E5%8D%95%E6%A0%B8%E5%BF%83%E5%9F%9F-%E6%8E%A5%E5%8F%A3%E4%B8%8E%E6%B5%8B%E8%AF%95%E8%AE%B0%E5%BD%95.md)。

## 本次迭代的结果与收获
-小组内部的合作与对接
- 理解了下单、取消和成交属于同一条跨模块业务链：库存需要先锁定，订单终止后再释放或扣减；Spring 事务与 JPA 写锁要和业务规则一起考虑。
- 学会先按组内分工确认数据来源和接口契约，再把自己的服务接入其他同学的模块；集成后还要重新核对实际返回码，而不只看单元测试通过。
- 从模拟 Repository 的单元测试扩展到真实 JPA 链路测试，能更有把握地判断订单和库存是否真正一起落库；通过 PR 留下可复查的改动与测试证据。
