# Java 正式实现进度

> 第 7 组 · 迭代 1　|　仓库目录：`pom.xml` 在根目录（Spring Boot **4.0.8** + JDK 17 + Maven + H2）
> 实现依据：《[需求规格说明书](需求规格说明书)》与《[接口设计](接口设计)》。本页记录分层、进度与集成问题处理。

## 一、分层与责任人

| 层 / 域 | 内容 | 责任人 | 状态 |
| --- | --- | --- | --- |
| 骨架与公共 | `pom.xml`、`application.yml`、`config/`、统一返回体、全局异常、JUnit 脚手架 | 李婉婷 | 已完成 |
| 公共与商品域 | `Product` 实体、`ProductRepository`、发布商品、图片上传、冻结 / 解冻 / 下架、历史商品 | 李婉婷 | 已完成 |
| 账号与后台域 | `Seller` 实体与初始化、登录与 X-Token、登录拦截器、后台首页聚合、修改密码 | 李宇轩 | 已完成 |
| 意向域 | 提交意向、口令码生成与校验、凭码查询 / 修改 / 撤销、队列排序 | 华天遥 | 已完成 |
| 交易域 | 浏览商品、选定买家进入交易、标记交易结果、状态联动 | 周琳皓 | 已完成 |
| 前端 | `static/` 下的 `index.html`、`admin.html` 与静态资源 | 邱圣洁 | 已完成 |
| 单元测试 | JUnit 5 + MockMvc，各域作者自写自己域的用例 | 全员 | 已完成（46 例全绿） |
| 构建部署 | Maven 链路已通并产出可执行 jar；Docker 镜像与部署实测 | 李婉婷 | 未开始（迭代 2） |
| 端到端 / 性能测试 | 手工走查已通；Selenium、JMeter | 邱圣洁 | 未开始（迭代 2） |

## 二、迭代 1 里程碑

| 时间 | 目标 | 状态 |
| --- | --- | --- |
| 10-09 | 骨架 + 建表 + 测试脚手架 + 接口清单冻结 | 已完成 |
| 10-12 | 商品域、账号域、买家浏览接口可跑 | 已完成 |
| 10-13 | 意向与口令码打通，前后端联调 | 已完成 |
| 10-14 | 联调修复、演示预演、材料完稿、合并 main | 已完成 |
| 10-15 | 第 2 次评审演示 | 待进行 |

## 三、代码规模

> 统计自仓库 `src/`（2026-10-14）。

| 模块 | 主代码 | 测试 | 备注 |
| --- | --- | --- | --- |
| 骨架与公共 | 约 290 行（common/config/启动类） | — | 统一返回体、全局异常、PasswordHasher |
| 商品域 | 约 440 行 | 14 用例 | ProductWorkflowIntegrationTest（含交易域） |
| 账号与后台域 | 约 300 行 | 12 用例 | SellerAuthTest（未随仓库提交，见缺陷 U-1） |
| 意向域 | 约 500 行 | 20 用例 | IntentCodeGeneratorTest 4 + IntentFlowIntegrationTest 16 |
| 交易域 | 约 200 行 | 并入商品域测试 | ProductTransactionService |
| 前端 | 约 1400 行（html/css/js） | — | index.html + admin.html + 4 个 js |
| **合计** | **约 3100 行 / 53 文件** | **46 用例（34 随仓 + 12 账号域）** | 全部通过（2026-10-11） |

## 四、技术债处理

| # | 问题 | 处理 | 状态 |
| --- | --- | --- | --- |
| U-1 | 账号域 `SellerAuthTest`（12 例）未随仓库提交 | 保留在账号域测试记录（`docs/liyuxuan/第2次测试记录.md`），待并入主分支 | 待合并 |
| U-2 | `PasswordHasher.matches` 初版缺陷 | 已修复（先解码再做恒定时间比较），纳入回归 | 已解决 |
| U-3 | 团队技术栈版本口径不一（Wiki 写 3.3，实际 4.0.8） | 已统一为 Spring Boot 4.0.8，相关 Wiki 已修订 | 已解决 |
| U-4 | 密码哈希算法与选型建议（BCrypt）不同 | 实为 SHA-256 + 随机盐，接口与存储字段不变，可平滑替换 | 已明确 |
| U-5 | 意向实体表名不一致（intents vs purchase_intents） | 已统一为 `intents` | 已解决 |
| U-6 | Docker 镜像与部署实测 | 排入迭代 2 | 未开始 |

## 五、演示口径

> 演示前必须启动：`mvn clean package` 后 `java -jar target/online-shop.jar`（pom.xml 在根目录，无需 `cd server`）；管理员账号密码见启动日志首次创建时打印的内容（默认 `seller / 12345678`）。
> 演示脚本与现场口径在各次评审报告页中维护。

## 六、迭代 2 商品域实现记录（2026-10-22 · 李婉婷）

> 分支：`feature/iteration2-liwanting` ｜ 提交：`bf3275c` ｜ 19 个文件，+650 / -32

### 6.1 完成清单

| 任务 | 内容 | 状态 |
|---|---|---|
| 建表与迁移 | `Category`、`ProductImage` 实体；`Product` 增加 `categoryId` / `stock`；`Iteration2Migration` 幂等迁移 | 已完成 |
| 类别管理 | 两级校验、同级重名、有子类别/有商品禁删 | 已完成 |
| 发布商品改造 | 取消单商品限制；类别必填且必须二级；多图；库存；富文本过滤 | 已完成 |
| 富文本过滤 | jsoup 白名单：允许 p/br/strong/em/u/s/ul/ol/li/h3/h4/a/img/video/source，禁 script/iframe/style 与事件属性 | 已完成 |
| 数据库脚本 | `db/iteration2-schema.sql`（含 buyer 表，供客户域对接） | 已完成 |
| Docker 实测 | 镜像文件已存在，实跑验证排在联调阶段 | 待验证 |

### 6.2 验证结果

```
Tests run: 34, Failures: 0, Errors: 0, Skipped: 0  -- BUILD SUCCESS
（商品交易 14 + 意向 16 + 编解码 4）
```

### 6.3 集成问题

| # | 问题 | 处理 |
|---|---|---|
| 1 | 旧测试 `tc15RejectDuplicatePublish` 断言"已有商品在售" | 挑战需求 A 已删除该约束，改为 `tc15AllowMultipleProducts` |
| 2 | 发布入参由 4 个字段扩到 7 个，测试编译失败 | 两个集成测试补建测试类别并通过 `categoryId` 传入 |
| 3 | 存量商品无类别与库存 | 由 `Iteration2Migration` 在启动时兜底，不需手工执行 SQL |