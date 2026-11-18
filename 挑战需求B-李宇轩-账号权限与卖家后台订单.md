# 挑战需求 B：李宇轩 账号权限与卖家后台订单

> 所属域：账号与后台域（产品经理）｜个人分支 `feature/iteration4-liyuxuan`｜状态：四个工作点已完成并通过测试
> 依赖关系：订单核心域（周琳皓）通过 `OrderGateway` 契约接入，双方互不改对方的类；本文图 1、2、3 与《[业务流程图](业务流程图)》配套，图 4、5、6 与《[接口设计](接口设计)》《[数据库设计](数据库设计)》配套。

## 一、分工与实现

| 任务 | 实现 |
|---|---|
| 1. 收藏 / 购物车 / 订单接口要求登录 + 账号隔离 | `CustomerAuthWebConfig` 把四类路径统一纳入拦截，缺失 `X-Token` 返回 401；买家接口不收 `customerId` 入参，身份一律取自 token；`AccountGuard` 在写操作后复核订单归属 |
| 2. 卖家订单列表 + 状态推进 + 卖家取消 | `SellerOrderController` / `SellerOrderService`；`GET /api/seller/orders` 支持状态过滤与分页；`advance` 只做动作码白名单，合法迁移由订单域判定，跳级返回 409 |
| 3. 买家订单列表接口 | `BuyerOrderController` / `BuyerOrderService`；`GET /api/orders` 只返回本人订单，`POST /api/orders/{orderNo}/cancel` 仅发货前可取消 |
| 4. 更新 Wiki 四页 | 《接口设计》《数据库设计》《业务流程图》《用例表》的迭代 4 增量，配六张图与 TC-41～TC-58 共 18 条用例 |

## 二、新增接口（5 个）

| 接口 | 方法 | 鉴权 | 说明 |
|---|---|---|---|
| `/api/seller/orders` | GET | token | 订单列表，`status` 过滤 + `page`/`size` 分页，下单时间倒序 |
| `/api/seller/orders/{orderNo}/advance` | POST | token | 状态推进：确认 / 备货完成 / 开始发货 / 交易完成 |
| `/api/seller/orders/{orderNo}/cancel` | POST | token | 卖家取消（交易完成前） |
| `/api/orders` | GET | token | 我的订单，倒序 + 翻页 |
| `/api/orders/{orderNo}/cancel` | POST | token | 买家取消（开始发货前） |

出参统一为 `SellerOrderView`（13 字段），含机器码 `status`、展示文案 `statusText` 与当前状态允许的动作 `allowedActions`；前端按钮显隐只依据 `allowedActions`，不写状态判断。

## 三、流程图与设计图

### 1. 订单五态状态机

客户下单 → 商家确认 → 备货完成 → 开始发货 → 交易完成，单向推进、不可回退不可跳级；取消为终态。买家在「开始发货」前可取消，商家在「交易完成」前可取消。

![订单五态状态机](images/iter4-B-01-order-state-machine.png)

### 2. 卖家后台订单管理时序

卖家进入后台拉取订单列表，选中一笔推进状态；服务端校验动作合法性后更新订单并回写下单时间与状态，列表按状态筛选重新渲染。

![卖家后台订单管理时序](images/iter4-B-02-seller-order-sequence.png)

### 3. 买家取消订单流程

买家在「我的订单」发起取消，服务端先校验登录与订单归属，再判断状态是否在发货前；通过则置为已取消、记录取消原因并释放锁定库存，否则返回 409。

![买家取消订单流程](images/iter4-B-03-buyer-cancel-flow.png)

### 4. 账号隔离三层校验链

拦截器负责「有没有登录」（401），服务层负责「是不是你的」（404 / 403），订单域负责「按账号过滤」；三层叠起来保证输入他人订单号也拿不到数据。

![账号隔离三层校验链](images/iter4-B-04-account-isolation-chain.png)

### 5. 库存三动作时点

下单锁定（`locked_stock += n`）、交易完成扣减（`stock -= n` 且 `locked_stock -= n`）、取消释放（`locked_stock -= n`）。下单校验口径为 `stock - locked_stock >= 购买数量`，缺货逐件提示，不整单失败。

![库存三动作时点](images/iter4-B-05-stock-three-actions.png)

### 6. 订单相关 ER 图

订单主表与明细表一对多，明细保存商品名、图片、单价的下单快照；`orders.customer_id` 关联客户表，是「我的订单」与账号隔离的物理基础。

![订单相关 ER 图](images/iter4-B-06-order-er.png)

## 四、与订单核心域的接缝

`OrderGateway` 定义五个方法（卖家列表、买家列表、推进、卖家取消、买家取消）。订单域实现该接口并注册为 Bean 即可接入；本域用 `ObjectProvider` 做软依赖，实现缺席时应用照常启动，只有访问订单接口才返回 503「订单核心域尚未接入」。

外层由 `OrderViewNormalizer` 统一补齐 `statusText`、兜住 `allowedActions`/`items` 空值、按「单价 × 数量」补明细小计；`OrderStatusCodes` 把订单域的 `CUSTOMER_SUBMITTED / SELLER_CONFIRMED / READY_TO_SHIP` 归一为 `PENDING / CONFIRMED / PACKED`，避免状态名拼对却返回空列表。

## 五、实测与交付

- 本域新增 27 例：`OrderAdminIntegrationTest` 17 例（鉴权、归属、状态推进、分页与状态过滤）、`OrderGatewayAbsentTest` 1 例（降级 503）、`OrderViewNormalizerTest` 9 例（出参整形）。
- 合并队友代码后全量回归 `mvn test`：102 例，失败 0、错误 0、跳过 0，`BUILD SUCCESS`。
- 联调环境（8081 单分支、18090 三方合并）实跑：未登录 401、缺失订单域 503、跳级推进 409、合法推进 200 且 `status=READY_TO_SHIP`；真实浏览器登录卖家后台可见 6 笔订单。
- 逐条接口、错误码与用例见个人分支 `docs/liyuxuan/` 下《迭代4-账号权限与卖家订单-接口说明》《迭代4-数据库设计增量》《迭代4-业务流程图增量》《迭代4-用例表增量》《迭代4-测试记录》。
