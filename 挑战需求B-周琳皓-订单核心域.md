# 挑战需求 B：周琳皓订单核心域

> 个人功能分支：`feature/iteration4-zhoulinhao-order-core`，提交 `082e1a3`。基于李婉婷的订单/库存骨架及华天遥的购物车分支开发，**已合并进 main（PR #14）**。

## 分工与实现

| 任务 | 实现 |
|---|---|
| 订单模型与状态 | 复用李婉婷已建立的 `Order / OrderItem / OrderStatus`；五个业务进度状态单向推进，另有取消终态 |
| 购物车多选下单 | 从本人购物车选条目，一个订单含多个商品项；保存商品名和单价快照、数量、订单号、总金额 |
| 逐件缺货校验 | 按 `stock - lockedStock` 判断；可买条目下单，缺货/下架条目返回原因并留在购物车 |
| 整单取消 | 买家发货前、商家完成前可取消；释放每项锁定库存，订单保留为已取消 |
| 库存与订单列表 | 下单锁库存、完成扣库存、取消释放；本人订单按创建时间和 ID 倒序分页 |

结算下单接口为 `POST /api/customer/purchase-orders`、`GET /api/customer/purchase-orders?page=1&size=12`、`POST /api/customer/purchase-orders/{id}/cancel`，沿用 `X-Token` 鉴权。买家订单管理与卖家后台由李宇轩通过 `OrderGateway` 契约接入：`GET /api/orders`、`POST /api/orders/{orderNo}/cancel`、`GET /api/seller/orders`、`POST /api/seller/orders/{orderNo}/advance`、`POST /api/seller/orders/{orderNo}/cancel`。旧 `/api/customer/orders` 属挑战需求 A 的意向接口，仍保留。

## 实测与交付

- `OrderServiceTest` 3 项通过：部分缺货、价格/数量快照、取消释放、跳级拒绝、成交扣库存、发货后禁止买家取消。
- 全组集成后，2026-11-18 在当前主线基础上补做真实 JPA 链路测试：部分缺货仍生成订单、可售商品锁定库存、完成后扣库存并释放锁定；`OrderCorePersistenceTest` 1 例通过。
- 同日 `mvn clean package`：122 例，失败 0、错误 0、跳过 0，`BUILD SUCCESS`，生成 `target/online-shop.jar`。订单冲突码修正与新增测试已通过 [PR #18](https://github.com/zjsu-group7/online-shop/pull/18) 合并进 `main`。
- 详细接口与测试记录见个人分支的 [`docs/zhoulinhao/挑战需求B-订单核心域-接口与测试记录.md`](https://github.com/zjsu-group7/online-shop/blob/feature/iteration4-zhoulinhao-order-core/docs/zhoulinhao/%E6%8C%91%E6%88%98%E9%9C%80%E6%B1%82B-%E8%AE%A2%E5%8D%95%E6%A0%B8%E5%BF%83%E5%9F%9F-%E6%8E%A5%E5%8F%A3%E4%B8%8E%E6%B5%8B%E8%AF%95%E8%AE%B0%E5%BD%95.md)。

## 集成状态

1. ✅ 李宇轩已接入卖家订单管理及买家订单管理接口（`OrderGateway` 契约由 `OrderGatewayAdapter` 实现并合并 main）。
2. ⏳ 商品两态化（删除 FROZEN）与旧意向交易链路替换仍未完成（代码仍保留 FROZEN / FrozenBy）。
3. ✅ 前端（邱圣洁）已合并；本次全组集成回归 `mvn clean package` 122 例全绿。

## 2026-11-18 晨会汇报：问题、处理与验证

| 发现的问题 | 判断与处理 | 验证证据 |
|---|---|---|
| 订单状态跳级、发货后买家取消、终态卖家取消在接口契约中应为 HTTP 409，但服务层仍抛出 400 | 对照卖家订单接口说明与 `OrderService`，只把这三处状态冲突改为 `BusinessException.conflict`；参数错误仍保持 400 | 更新状态机单元断言；完整构建 122 例通过，[修正提交与 PR](https://github.com/zjsu-group7/online-shop/pull/18) |
| 既有订单测试主要模拟 Repository，不能证明实际数据库能保存部分缺货订单并正确联动库存 | 增加一条真实 JPA 链路测试：两件购物车商品中一件缺货，另一件下单；检查订单金额、缺货条目留在购物车、库存锁定，并逐态推进到完成后检查扣减和解锁 | `OrderCorePersistenceTest` 通过；`mvn clean package` 122/122 通过 |

**可直接口述：**我负责挑战需求 B 的订单核心域。下单时逐件计算可售库存，把可买商品合并成一个订单并保存价格快照；缺货商品只返回提示，其他商品照常下单。订单按五个进度状态单向推进，取消释放锁定库存，完成时扣减库存。本次联调发现状态冲突返回码与接口契约不一致，我核对接口和服务层后改为 409，并补了真实数据库测试验证部分缺货、锁库和扣库链路。最终 122 个测试全部通过，代码已通过 PR #14 和 #18 合并。商品两态化及旧意向链路替换仍由相应负责人继续集成。
