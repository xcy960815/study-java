# 开发与运行指南

## 环境要求

- JDK 21（`pom.xml` 的 `java.version` 与 `release` 均为 `21`）。
- Maven 3.6+（仓库无 `mvnw`，请使用系统 `mvn`）。
- MySQL 8 与 Redis：完整启动和联调需要这两个外部服务。
- Docker：仅在构建镜像或 Compose 部署时需要。

## 安装依赖与编译

无独立安装脚本，Maven 在编译/测试时自动解析依赖：

```bash
mvn -DskipTests compile
mvn test
```

## 本地启动

使用默认 `dev` profile 启动：

```bash
mvn spring-boot:run -P dev
```

预期本地接口基准地址：`http://localhost:8082/dev-api`，健康检查：

```bash
curl http://localhost:8082/dev-api/health
```

`application-dev.yml` 默认连接测试环境 MySQL（`3308`）与 Redis（`6381`），如本机地址不同，启动前通过环境变量或本地覆盖配置调整。

## 打包

```bash
mvn clean package -P prod
mvn clean package -DskipTests -P prod   # 仅构建容器产物时跳过测试
```

产物输出在 `target/`。

## 代码格式化（Spotless）

`pom.xml` 配置了 `spotless-maven-plugin`（Google Java Format `1.19.2`，固定 import 顺序 `java,javax,org,com,`）：

```bash
mvn spotless:check   # 检查格式（已绑定在默认检查中）
mvn spotless:apply   # 自动修复格式
```

## 测试

```bash
mvn test
```

详细分级验证与新增测试规范见 [.agents/core/verification.md](verification.md)。

## Docker 与 Compose

```bash
docker build -t study-java:latest .
docker compose --env-file .env config
docker compose --env-file .env up -d
```

`docker-compose.yml` 仅包含 MySQL、Redis 和后端，并创建 `study-java-network`；Vue、React 前端仓加入该网络。

## 常用环境变量

- `SPRING_PROFILES_ACTIVE`
- `SPRING_DATA_REDIS_HOST` / `SPRING_DATA_REDIS_PORT` / `SPRING_DATA_REDIS_PASSWORD`
- `SPRING_DATASOURCE_URL` / `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD`
- `DEEPSEEK_API_KEY` / `DEEPSEEK_BASE_URL`

严禁提交真实密钥。真实 `.env` 已在 `.gitignore` 中忽略。
