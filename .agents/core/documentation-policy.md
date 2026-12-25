# 文档归属规则

本项目将文档分为长期规则、正式专题文档和阶段性材料：

## `.agents/`（长期执行规则）

存放反复指导 AI 和开发者实现、排障、验证与 review 的稳定规则：

- `core/`：项目概览、架构边界、开发指南、决策门槛、文档归属、验证规则。
- `standards/`：Git 贡献与协作卫生等横切标准。

要求：以“执行时必须知道什么”为中心，结论优先，不堆砌过程记录；新规则沉淀走 [decision-gates.md](decision-gates.md) 流程。

## `docs/`（既有正式专题与运维文档）

本仓库 `docs/` 承担正式技术与运维说明职责，**不是临时草稿箱**，保留并维护现有内容：

- `docs/本地开发指南.md`
- `docs/环境变量配置详解.md`
- `docs/DPANEL部署指南.md`
- `docs/iStoreOS网络故障排查.md`
- `docs/java-lab.md`
- `docs/order-workflow.md`
- `docs/项目进阶规划.md`

若发现旧文档引用了已不存在的文件（如 `run-local.sh`、`study-java-compose.yml`、Swagger），以源码、`pom.xml`、`docker-compose.yml` 为准，修改文档前确认范围。

## 临时与归档材料

- 尚未收口的迁移计划、联调记录或排障草稿放 `docs/temporary/`（按需创建）。
- 阶段结束后将稳定结论吸收进 `.agents/` 或对应正式 `docs/*.md`，历史过程移至 `docs/archive/`（按需创建），不让 `.agents/` 把归档材料当主入口。
