# 架构说明

## 请求流

典型业务请求路径：

1. `controller/` 接收 HTTP 请求，对 DTO/VO 执行 `jakarta.validation` 参数校验。
2. 除公开路径外，`AuthInterceptorComponent` 校验 `Authorization: Bearer ...` 请求头。
3. Controller 调用 `service/` 接口，由 `service/impl/` 处理业务编排与事务边界。
4. Service 通过 `mapper/` 接口调用 `src/main/resources/mapper/*.xml` 中的 SQL。
5. `domain/dao`、`domain/dto`、`domain/vo` 分别承载持久化对象、请求/外部响应对象、接口展示对象。
6. 异常由 `GlobalExceptionHandler` 统一转为错误响应。

## 认证与授权

- `StudyJavaLoginController` 提供 `/login`、`/register`、`/captcha`、`/logout`、`/refreshToken`。
- 验证码由 Kaptcha 生成，Redis key 统一通过 `AuthRedisKeys` 生成。
- `JwtTokenComponent` 签发 access token 与 refresh token；签名密钥通过 Redis 初始化并保存。
- 登录成功后两类 token 均写入 Redis；拦截器要求请求 token 与 Redis 中的 access token 一致。
- `AuthInterceptorConfig` 当前公开路径（`EXCLUDE_PATHS`）：
  - `/login`
  - `/refreshToken`
  - `/captcha`
  - `/test/**`
  - `/deepseek/**`
  - `/v1/chat/completions`
  - `/health`
- `@PreAuthorize` 可放在 Controller 类或方法上；拦截器读取当前用户权限列表，`*:*:*` 代表超级权限。

## 核心模块

- **用户与认证**：`StudyJavaLogin*`、`StudyJavaSysUser*`、`JwtTokenComponent`、`AuthInterceptorComponent`。
- **权限与菜单**：`StudyJavaSysRole*`、`StudyJavaSysMenu*`、`@PreAuthorize`。
- **商品与分类**：`StudyJavaGoods*`。
- **订单工作流与支付**：`StudyJavaOrder*`、`OrderStateMachine`、`SnowflakeOrderNumberGenerator`、`PaymentStrategyRegistry`、`OrderPaidNotificationListener`（详见 `docs/order-workflow.md`）。
- **数据字典**：`StudyJavaSysDataDict*`。
- **文件上传**：`StudyJavaUploadFileController`、`StudyJavaUploadFileServiceImpl`（普通上传写入 `uploadFiles/`，分片上传写入 `uploadLargeFiles/`，校验文件大小、分片索引并清理文件名）。
- **监控与报表**：`controller/monitor/`、`StudyJavaServerMonitorService`、`StudyJavaServerMetricsService*`、`DailyReportTask`（集成 OSHI 与 WebSocket/STOMP 推送）。
- **AI 集成**：`StudyJavaAiService`（通用 HTTP 响应与 SSE 行读取）、`StudyJavaDeepSeekServiceImpl`（经 `DeepSeekConfig` 读取 `deepseek.api.*`，使用 `java.net.http.HttpClient` + `aiTaskExecutor` 线程池 + `SseEmitter` 流式返回）。
- **Java Lab**：`com.studyjava.lab.*` 提供虚拟线程压测、JFR 录制与 JVM 诊断能力（详见 `docs/java-lab.md`）。

## 公共 API 模式

- Controller 通常直接返回 VO、`Boolean`、`Map<String, Object>` 或列表。
- 分页统一复用 `BaseController` 的 `startPage` / `getPageData` 与 `MybatisPlusConfig`。
- 参数校验使用 `jakarta.validation`，错误统一交由 `GlobalExceptionHandler` 处理。
- 业务错误优先抛 `StudyJavaException`；AI 下游错误按场景抛 `StudyJavaAiException`。

## 新增业务资源默认路径

1. 在 `domain/` 下新增或更新 DAO、DTO、VO。
2. 在 `mapper/` 下新增 mapper 接口。
3. 在 `src/main/resources/mapper/` 下新增 XML，确保 `namespace` 与接口全限定名一致。
4. 新增 service 接口与 `service/impl/` 实现。
5. 新增 controller 路由和参数校验，需要权限控制时加 `@PreAuthorize`。
6. 表结构或初始化数据变化时同步 `src/main/resources/sql/study_java.sql`。
7. 按需同步姊妹前端仓契约，并补充单元测试。

## 扩展点与硬约束

- **新 AI provider**：复用/继承 `StudyJavaAiService`，补齐配置、service、DTO/VO 与 controller。
- **新定时任务**：使用 Spring Scheduling（启动类已启用 `@EnableScheduling`）。
- 不要把密钥写入 `application*.yml`，沿用环境变量占位。
- 不要随意扩大 `AuthInterceptorConfig` 的 `EXCLUDE_PATHS`。
- Redis key 命名统一走 `AuthRedisKeys`。
- Mapper Java 签名与 XML SQL 必须同步修改。
- 不要手动编辑上传目录、日志目录、`target/`、`jfr-recordings/` 或二进制 `dump.rdb`。
