# 验证规则

按改动风险选择最小充分验证；通过且无未解决风险时停止扩展。

## 命令清单（来自 `pom.xml`）

本仓库无 Maven wrapper，统一使用系统 `mvn`：

```bash
mvn -DskipTests compile     # 仅编译检查
mvn test                    # 运行 src/test 下全部单元测试
mvn spotless:check          # Google Java Format / import 顺序 / 未使用 import 检查
mvn spotless:apply          # 自动格式化
mvn clean package -P prod   # 生产 profile 打包（仅在涉及打包/部署/依赖变更时运行）
```

定向运行单个测试类：

```bash
mvn test -Dtest=OrderStateMachineTest
```

## 分级验证要求

- **纯文档修改（`AGENTS.md`、`.agents/`、`docs/`）**：检查 Markdown 相对链接真实存在、`git status --short` 范围准确、无敏感信息。无需跑 `mvn test` 或打包。
- **局部工具/纯逻辑修改**：运行对应定向测试 + `mvn spotless:check`。
- **Service / Controller / 认证 / 订单 / 上传 / Mapper 修改**：运行 `mvn test` + `mvn spotless:check`；涉及 SQL/XML 时人工核对 `namespace`、参数名、排序字段白名单及与 `src/main/resources/sql/study_java.sql` 的一致性。
- **接口契约变更**：说明对 `study-java-vue`、`study-java-react` 的调用影响。
- **`pom.xml` / Profile / Dockerfile / Compose 修改**：运行 `mvn test`、`mvn spotless:check` 与 `docker compose --env-file .env config`（在本地存在 `.env` 时）；无环境则标注未验证。

## 现有测试说明

`src/test/java/com/studyjava/` 已包含单元测试（如 `component/AuthInterceptorComponentTest`、`domain/order/OrderStateMachineTest`、`service/StudyJavaOrderServiceImplTest`、`lab/`、`utils/` 等）。`config/MyBatisPlusTest.java` 为历史注释文件，不代表有效覆盖。

新增回归测试规范：

- 默认 mock MySQL、Redis、DeepSeek HTTP 调用，避免依赖外部服务或真实密钥。
- 按主包结构镜像放置测试类。
- 修复 bug 时优先补能在修复前失败的最小单测。

## 交付说明清单

最终交付至少包含：

- 改了什么。
- 为什么这么改。
- 做了哪些验证（实际命令与结果）。
- 没有验证什么或还依赖哪些外部环境（如真实 MySQL、Redis、DeepSeek API Key、Docker 运行态）。
