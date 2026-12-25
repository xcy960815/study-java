# study-java AI 协作入口

本文件是后续 AI 进入 `study-java` 时的薄入口与规则索引。长期执行规则、架构边界和稳定知识放在 `.agents/`。

## 项目定位与事实

- **定位**：Java 21 / Spring Boot 3.1.4 后台管理 API 项目，主包名 `com.studyjava`，入口 `src/main/java/com/studyjava/StudyJavaApplication.java`（含 `@MapperScan("com.studyjava.mapper")` 与 `@EnableScheduling`）。
- **核心技术栈**：Spring Boot Web / WebFlux / WebSocket / Validation、MyBatis Plus 3.5.3.1 + XML Mapper、MySQL 8、Redis（Lettuce）、JJWT 0.11.2、Kaptcha、Hutool、Lombok、Log4j2、OSHI 系统监控、Spotless（Google Java Format 1.19.2）。
- **主要能力**：登录/注册/验证码、JWT + Redis 会话校验、权限字符串校验（`@PreAuthorize`）、用户/角色/菜单/数据字典、商品与分类、订单工作流与支付策略、文件上传与分片上传、服务器监控与日报、DeepSeek AI 集成、Java Lab（虚拟线程/JFR/JVM 诊断）。
- **关联姊妹仓**（位于 `/Users/opera/Documents/my-repositories/`）：
  - `study-java-vue`：Vue 3 + Element Plus + Pinia 前端。
  - `study-java-react`：React 19 + Ant Design 6 + Zustand 前端。
  - 本仓库 `docker-compose.yml` 负责创建 `study-java-network` 及 MySQL、Redis、后端容器；两个前端仓库的 compose 仅运行各自前端容器并加入该网络。
- **Maven Profiles**：`dev`（默认，`8082` + `/dev-api`）、`pre`（`8083` + `/pre-api`）、`prod`（`8084` + `/prod-api`）。仓库无 Maven wrapper，统一使用系统 `mvn`。
- **测试现状**：`src/test/java/com/studyjava/` 下已有单元测试（覆盖 `component/`、`config/`、`domain/order/`、`lab/`、`service/`、`utils/` 等）；`MyBatisPlusTest.java` 为注释状态的历史类。

## 先读什么

按任务范围按需建立上下文：

1. 先读与任务相关的 `.agents/core/` 规则文档。
2. 涉及接口契约或字段变更时，核对控制器、Service、DTO/VO/DAO、Mapper 接口与 `src/main/resources/mapper/*.xml`。
3. 运行命令前核对 `pom.xml` 和 `.agents/core/development.md`。
4. 涉及部署或专题说明时，按需阅读 `docs/` 下正式文档（部分旧文档如 `readme.md` 存在过期引用 `run-local.sh`、`study-java-compose.yml`、Swagger，以当前 `pom.xml`、`docker-compose.yml` 和源码为准）。

## 规则索引

- [.agents/core/project-overview.md](.agents/core/project-overview.md)：项目用途、目录地图、外部依赖、姊妹仓与文档现状。
- [.agents/core/architecture.md](.agents/core/architecture.md)：请求流、认证授权、核心模块、AI/上传/订单/监控与扩展点。
- [.agents/core/development.md](.agents/core/development.md)：环境要求、启动、打包、Spotless 格式化、Docker 与环境变量。
- [.agents/core/decision-gates.md](.agents/core/decision-gates.md)：可直接做 vs 须先确认、精简优先、极简代码洁癖与规则沉淀模板。
- [.agents/core/documentation-policy.md](.agents/core/documentation-policy.md)：`.agents/` 与 `docs/` 的文档归属规则。
- [.agents/core/verification.md](.agents/core/verification.md)：按改动风险分级的最小充分验证与测试规范。
- [.agents/standards/git-contribution-hygiene.md](.agents/standards/git-contribution-hygiene.md)：固定提交身份、禁止 AI 尾注、Merge commit 合并规则与推送回退。

## 默认工作方式

1. 定位功能域与最终接口/业务行为，沿用现有命名（如 `StudyJavaXxxController`、`StudyJavaXxxService`、`StudyJavaXxxMapper`）。
2. 查真实调用链：controller → service 接口/实现 → DTO/VO/DAO → mapper 接口与 XML。
3. 核上下游边界：公开路径白名单、Redis key、事务、SQL 与姊妹前端契约。
4. 写前先用 `rg` 查重，优先复用已有组件/工具（如 `BaseController` 分页、`AuthRedisKeys`、`PasswordUtils`、`JsonUtils`）。
5. 对照 [.agents/core/decision-gates.md](.agents/core/decision-gates.md) 判断是否需要先请用户确认。
6. 保持分层：Controller 接收请求与参数校验，Service 做业务编排与事务，Mapper 与 XML 做数据访问，不跨层塞职责。
7. 做最小必要修改，不顺手重构无关模块。
8. 完成后按 [.agents/core/verification.md](.agents/core/verification.md) 执行最小充分验证（`mvn test`、`mvn spotless:check` 等）。
9. 未获用户明确授权，不执行提交、推送、合并或历史改写。

## 代码取舍

- **防过度防御**：几乎不会发生的边界或并发问题，先讲清概率并经用户确认后再加，严禁为“理论上更稳”私自膨胀代码。
- **入口单次校验**：外部数据（HTTP 入参、DTO/VO、文件分片参数、外部 AI 响应载荷等）只在 Controller/适配器边界通过 `jakarta.validation` 等校验一次，内部靠 Java 类型系统流转，禁止层层重复判断。
- **拒绝提前抽象**：单次使用的逻辑就近内联（至少 2 个长期真实调用方或隔离明确复杂性才抽公共模块），禁止无边界价值的换名/透传包装。
- **控制复杂度**：非必要不用 `try/catch`（禁止 `throw` + 紧邻 `catch` 当局部控制流），能单函数清晰搞定的别硬拆；语义不同路径保持分开，不硬合带开关的函数。
- **严格类型与减法优先**：遵循 Java 21 强类型与零警告约束，不随意退回裸类型或 `Object`/`Map<String, Object>`（已有历史接口除外）；改完默认追求相关代码变少，变多时必须是新的真实业务行为。

## 不要碰的内容

- 生成物与本地状态：`target/`、`logs/`、`uploadFiles/`、`uploadLargeFiles/`、`jfr-recordings/`、`.idea/`、`.vscode/`、`.DS_Store`。
- 二进制与运行数据：`src/main/resources/dump.rdb` 是二进制 Redis dump，禁止手动编辑。
- 凭据保护：真实 `.env`（已被 `.gitignore` 忽略）及 `DEEPSEEK_API_KEY`、数据库/Redis 密码严禁写入 Git 跟踪文件、文档或提交说明；`application*.yml` 沿用环境变量占位方式，`.env.example`（如有）只放模板。
- 认证边界：不要随意扩大 `AuthInterceptorConfig` 的 `EXCLUDE_PATHS` 公开路径。
- XML 一致性：MyBatis XML 的 `namespace` 与方法签名必须和 mapper 接口严格同步。

## 交付要求

每次交付至少说明：

1. **改了什么**：涉及的模块、文件和关键变更。
2. **为什么这么改**：根因、取舍或与现有规范的对齐点。
3. **做了哪些验证**：实际执行的命令与结果（如 `mvn test`、`mvn spotless:check`）。
4. **没有验证什么或还依赖哪些外部环境**：例如真实 MySQL、Redis、DeepSeek API Key、Docker Compose 环境等未覆盖项。
