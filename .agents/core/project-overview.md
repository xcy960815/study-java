# 项目概览

## 项目用途

`study-java` 是一个基于 Spring Boot 3 的后台管理类 API 后端项目，当前源码覆盖用户管理、角色/菜单/权限、商品与分类、订单工作流与支付、数据字典、文件上传（含分片）、操作日志、服务器监控与日报、DeepSeek AI 集成以及 Java Lab（虚拟线程/JFR/JVM 诊断）。

## 关联姊妹仓库

三端位于 `/Users/opera/Documents/my-repositories/`：

- `study-java`（本仓）：Spring Boot 后端，是接口契约、DTO/VO 字段名与权限注解的真相来源。
- `study-java-vue`：Vue 3 + Element Plus + Pinia 前端。
- `study-java-react`：React 19 + Ant Design 6 + Zustand 前端。

`docker-compose.yml` 仅部署 MySQL、Redis 与后端，并创建共享网络 `study-java-network`；两个前端仓的 compose 加入该网络。

## 运行形态

- Java 版本：`pom.xml` 指定 `java.version = 21`，`maven-compiler-plugin` `release = 21`。
- 框架：Spring Boot `3.1.4`。
- 构建工具：系统 Maven（无 `mvnw`）。
- 主包：`com.studyjava`；启动类 `StudyJavaApplication`，启用 `@MapperScan("com.studyjava.mapper")` 与 `@EnableScheduling`。
- Maven profiles：
  - `dev`（默认启用）：端口 `8082`，上下文路径 `/dev-api`。
  - `pre`：端口 `8083`，上下文路径 `/pre-api`。
  - `prod`：端口 `8084`，上下文路径 `/prod-api`。

## 主要目录

- `src/main/java/com/studyjava/controller/`：REST 控制器（含 `monitor/` 监控与报表 API）。
- `src/main/java/com/studyjava/service/` 与 `service/impl/`：service 接口、AI 基类与业务实现。
- `src/main/java/com/studyjava/domain/`：`dao/`（MyBatis 持久化对象）、`dto/`（请求与外部响应 DTO）、`vo/`（接口响应对象及部分 AI/文件请求对象）、`enums/`、`order/` 等。
- `src/main/java/com/studyjava/mapper/`：MyBatis mapper 接口。
- `src/main/resources/mapper/`：MyBatis XML SQL。
- `src/main/java/com/studyjava/component/`：JWT、Redis 封装、认证拦截器、雪花单号、订单支付通知监听等横切组件。
- `src/main/java/com/studyjava/config/`：Spring、Redis、MyBatis Plus、WebSocket、Kaptcha、上传、Jackson、线程池与拦截器配置。
- `src/main/java/com/studyjava/annotation/`、`handler/`、`typehandler/`、`exception/`、`task/`、`utils/`：自定义注解、处理器、类型处理器、异常、定时任务与工具类。
- `src/main/java/com/studyjava/lab/`：Java 21 虚拟线程压测、JFR 录制与 JVM 诊断实验模块。
- `src/main/resources/sql/study_java.sql`：源码级数据库 schema 与 seed SQL，改表结构或初始化数据时须同步。
- `src/test/java/com/studyjava/`：单元测试（按主包结构镜像）。
- `docs/`：正式的本地开发、DPanel 部署、环境变量、iStoreOS 网络排障、Java Lab、订单工作流与进阶规划文档。
- `scripts/`：iStoreOS Docker 网络辅助脚本。

## 外部依赖

- MySQL：业务数据持久化。
- Redis：验证码、JWT 签名密钥、access token、refresh token 与会话/缓存状态。
- DeepSeek API：依赖 `DEEPSEEK_API_KEY`，默认 base URL 为 `https://api.deepseek.com`。

## 生成物与敏感本地状态

不要手动编辑或提交：

- `target/`、`logs/`、`uploadFiles/`、`uploadLargeFiles/`、`jfr-recordings/`
- `.idea/`、`.vscode/`、`.DS_Store`
- 真实 `.env` 文件

已跟踪但需谨慎处理：

- `src/main/resources/dump.rdb`：二进制 Redis 数据，禁止手动编辑。
- `src/main/resources/sql/study_java.sql`：schema/seed 源码，变更需与代码同步。

## 文档现状提示

`readme.md` 及部分历史文档中可能存在过期引用（如 `run-local.sh`、`study-java-compose.yml`、Swagger/OpenAPI）。定位入口与配置时，优先以当前 `pom.xml`、`docker-compose.yml`、`src/` 与 `.agents/` 为准。
