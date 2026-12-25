# Git 贡献与合并规则

本文件约束 `study-java` 的提交身份、commit message、分支合并、Hooks 与 GitHub 推送通道。

未获用户明确授权时，严禁主动执行提交、推送、合并、tag 或历史改写。**授权提交不等于授权推送**。

## 固定提交身份

本项目提交身份统一为：

```text
xcy960815 <18763006837@163.com>
```

已获授权提交前核查：

```bash
git config user.name
git config user.email
git var GIT_AUTHOR_IDENT
git var GIT_COMMITTER_IDENT
```

若发现本机临时身份（如 `opera@macbookpro16.lan`、`Alikaaa`、`MacBook-Pro`、`xuchongyu@weidian.com` 等），修正本仓库配置：

```bash
git config user.name xcy960815
git config user.email 18763006837@163.com
```

## 禁止 AI 协作者尾注

commit 只能归属于项目维护者本人，严禁在 commit message 中加入任何 AI 协作者或生成器尾注：

```text
Co-Authored-By: ...
Generated with ...
noreply@anthropic.com
cursoragent@cursor.com
```

推送前如需排查即将推送的提交：

```bash
git log origin/master..HEAD --format='%an <%ae>%n%cn <%ce>%n%B' \
  | rg -n 'Claude|claude|anthropic|Cursor|cursoragent|Co-Authored-By|Co-authored-by|Generated with'
```

无输出后再推送。

## 分支与 PR 合并

- 本仓库默认分支为 `master`。
- 分支合入 `master` 统一使用 **Merge commit**，保留源分支提交和合并节点：
  - GitHub PR 选择 **Create a merge commit**（或 `gh pr merge --merge`），不使用 Squash / Rebase merge。
  - 本地合并使用 `git merge --no-ff <分支名>`。
- 不为补提交图重写已发布历史或移动 tag。

## 本地 Hooks 与 CI

- 当前仓库**无 `.husky/`**，无本地 commit-msg / pre-commit 钩子。
- 提交 Java 代码前请自行运行 `mvn test` 与 `mvn spotless:check`；避免依赖 CI 事后拦截。
- `.github/workflows/docker-publish.yml` 负责镜像构建与发布；修改 CI/发布流程须先按 [decision-gates.md](../core/decision-gates.md) 确认。

## 推送通道与网络回退

当前 `origin` 使用 HTTPS 地址（`https://github.com/xcy960815/study-java.git`）。常规推送：

```bash
git push origin master
```

遇到 HTTP/2 断流、握手超时或 `Failed to connect to github.com port 443` 时，按顺序临时回退（不修改全局配置）：

1. HTTPS HTTP/1.1 回退：

```bash
git -c http.version=HTTP/1.1 push origin master
```

2. 若本机已配置 GitHub SSH key/deploy key 且 HTTPS 持续不可达，可临时走 SSH over 443：

```bash
GIT_SSH_COMMAND="ssh -o BatchMode=yes -o ConnectTimeout=10 -o StrictHostKeyChecking=accept-new -o HostName=ssh.github.com -o Port=443" git push origin master
```

## 敏感信息防护

- 严禁提交真实 `.env`、`DEEPSEEK_API_KEY`、数据库密码、Redis 密码、私钥或令牌。
- 严禁在 commit message 或文档正文中复述明文凭据。
