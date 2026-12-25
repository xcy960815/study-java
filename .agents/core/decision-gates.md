# 决策门槛

本文件是横切规则，适用于修 bug、新需求、重构、文档维护与 review。

## 可以直接做

确认真实调用链后，以下改动通常可直接完成：

- 小范围 bug 修复，不改变接口契约、权限语义、订单状态机或数据库结构。
- 补充缺失的单元测试、修复编译警告、清理未使用的局部变量/导入、运行 `mvn spotless:apply` 修复格式。
- 在已有 `jakarta.validation`、异常处理或 `BaseController` 分页模式内做局部修复。
- 更新 `.agents/` 中已确认规则的措辞，不扩大规则边界。

直接做也必须在交付时说明影响范围和验证结果。

## 必须先提示用户确认

若用户未明确授权，遇到以下情况先说明影响与风险并等待确认：

### 业务行为与数据语义

- 改变订单状态机流转、支付策略注册或幂等语义。
- 改变用户/角色/菜单/数据字典、商品分类、上传分片或监控报表的业务规则。
- 修改 `src/main/resources/sql/study_java.sql` 表结构、默认值、索引或历史数据兼容策略。
- 新增或删除数据库兼容层/迁移分支。

### 接口、认证与安全边界

- 修改公开 API 路径、HTTP 方法、请求/响应 DTO/VO 字段或错误码（影响 `study-java-vue`、`study-java-react` 契约）。
- 修改 `AuthInterceptorConfig` 的 `EXCLUDE_PATHS` 公开路径白名单。
- 修改 `AuthInterceptorComponent`、`JwtTokenComponent`、Redis 会话策略、`@PreAuthorize` 校验规则或 `AuthRedisKeys` 前缀。
- 修改 DeepSeek/AI 下游协议、上传路径/大小校验或 CORS/WebSocket 配置。

### 构建、部署与流程

- 修改 `pom.xml` 依赖版本、Maven profiles、Spotless 规则。
- 修改 `Dockerfile`、`docker-compose.yml`、`.github/workflows/docker-publish.yml` 或 `scripts/`。
- 修改 Git 提交身份、分支合并策略或推送通道。

### 大范围删除、迁移与重构

- 跨包移动 controller/service/mapper/domain 类或批量重命名 XML namespace。
- 抽离新公共基础模块或引入新框架/中间件。
- 删除大块历史代码或修改 `src/main/resources/dump.rdb`。

## 规则沉淀

发现值得沉淀的新规则时，可按以下格式提出建议；实际写入需获用户批准，纯审计或无关任务只报告建议，不为此暂停主任务：

```text
发现一个可能值得沉淀的新规则：
- 场景：
- 风险：
- 建议规则：
- 建议放入哪个 .agents 文件：
```

## 精简优先规则

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：HTTP 入参与 DTO/VO 校验集中在 Controller 边界（`jakarta.validation`），Service 依赖强类型对象与数据库事实，不重复判空或复制同类校验。
- **拒绝提前抽象**：只有一个明确调用方的逻辑留在当前 Service/Controller 附近；至少 2 个长期真实调用方或隔离明确复杂性才抽公共工具或基类。
- **控制复杂度**：非必要不用 `try/catch`，禁止用 `throw` + 紧邻 `catch` 当局部控制流；异常统一交由 `GlobalExceptionHandler` 或 `StudyJavaException` 边界处理。
- 不主动增加旧字段 fallback、兼容分支或“以后可能用到”的扩展接口。
- 相似但语义不同的路径保持分开，不为了形式统一硬合成带 boolean 开关的大方法。
- 复用已有工具：分页用 `BaseController`，Redis key 用 `AuthRedisKeys`，密码用 `PasswordUtils`，JSON 转换用 `JsonUtils`，雪花单号用 `SnowflakeOrderNumberGenerator`。

## 极简代码洁癖规则

- 写新代码前必须先用 `rg` 搜索同包与 `utils/`/`component/`/`service/` 确认无相似实现，严禁重复造轮子。
- 默认追求改动后相关代码总量减少；若代码变多，交付时必须说明新增代码承担的真实职责。
- 发现死代码、无效默认值、只做参数改名/透传的单次调用私有包装、未使用导入或过期字段时，优先删除。
- 检查职责归属：Controller 只做请求/校验/响应，Service 负责业务编排与事务，Mapper + XML 负责 SQL，Domain 只放数据结构与状态机核心规则。若直接涉及的方法放错层级且迁移范围可控，应迁移到正确位置并同步更新调用方与测试，不留空壳转发文件。
- 公共 API、Service 契约、状态机流转、权限/事务边界及非显然副作用应写表达真实业务语义的 Javadoc，不写重复方法名的废话注释；签名或行为变化时同步更新。
