# GitHub Workflow

适合个人项目与服务器开发环境的 Git / GitHub 起步工作流。

## Resources

- Name: GitHub flow
  Link: https://docs.github.com/get-started/quickstart/github-flow
  Category: 官方工作流文档
  Tags: github, workflow, branches, pull-request
  Why it matters: GitHub 官方推荐的基础协作模型：分支、提交、PR、合并。
  Notes: 即使是个人项目，也值得按这个思路做。
  Status: useful

- Name: Pull requests documentation
  Link: https://docs.github.com/en/pull-requests
  Category: 官方文档
  Tags: github, pull-request, review
  Why it matters: 以后你做功能改动、代码审查、讨论变更时都会用到 PR。
  Notes: 适合配合 gh 使用。
  Status: useful

- Name: Creating a pull request
  Link: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request
  Category: 官方操作文档
  Tags: github, pr, how-to
  Why it matters: 适合在第一次正式走 PR 流程时照着做。
  Notes: 很适合新手回查。
  Status: useful

- Name: GitHub CLI Manual
  Link: https://cli.github.com/manual/
  Category: 官方文档
  Tags: gh, github-cli, cli
  Why it matters: 你当前服务器已经配置好 gh 和 SSH，后续大量 GitHub 操作都能走命令行。
  Notes: repo、pr、issue、workflow 都能从这里查命令。
  Status: useful

## Suggested workflow

1. clone 仓库
2. 新建分支
3. 本地修改
4. git add / git commit
5. git push
6. 用 gh 或网页开 PR
7. 合并后同步 main

## Useful commands

```bash
gh repo clone owner/repo
cd repo
git checkout -b feature/something
git add .
git commit -m "Describe the change"
git push -u origin feature/something
gh pr create --fill
gh pr status
```

## Notes for this server

- 当前机器已验证可通过 SSH push 到 GitHub
- `gh auth status` 正常
- `gh` 的默认 Git 协议已切到 `ssh`
- 适合直接做仓库维护、README 更新、文档仓库整理
