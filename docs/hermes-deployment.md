# Hermes Deployment

面向 Linux 服务器、自托管、长期运行场景的 Hermes 起步资源与实践入口。

## Resources

- Name: Hermes Agent Documentation
  Link: https://hermes-agent.nousresearch.com/docs/
  Category: 官方文档
  Tags: hermes, docs, deployment, official
  Why it matters: Hermes 的安装、配置、provider、tools、cron、memory 等都应优先以这里为准。
  Notes: 配置 Hermes 时的第一参考源。
  Status: useful

- Name: Configuration | Hermes Agent
  Link: https://hermes-agent.nousresearch.com/docs/user-guide/configuration
  Category: 官方配置文档
  Tags: hermes, config, providers, deployment
  Why it matters: 具体配置项、provider、语音、cron、无人值守等细节在这里最集中。
  Notes: 改配置前先查这里，避免猜字段名。
  Status: useful

- Name: NousResearch/hermes-agent
  Link: https://github.com/nousresearch/hermes-agent
  Category: 官方仓库
  Tags: hermes, github, source
  Why it matters: 适合查看 README、源码、issue、变更方向。
  Notes: 文档和源码配合看更稳。
  Status: useful

- Name: hermes-autonomous-server
  Link: https://github.com/JackTheGit/hermes-autonomous-server
  Category: 社区部署参考
  Tags: hermes, linux, server, systemd
  Why it matters: 偏服务器、自动运行、headless 场景，与你现在的使用方式很接近。
  Notes: 可参考思路，但若和官方文档冲突，以官方为准。
  Status: useful

## Practical checklist

- 明确运行位置：本机 / VPS / 长期开机服务器
- 先完成 provider 配置，再考虑 cron、gateway、plugins
- 尽量把长期配置文档化：端口、profile、SSH key、仓库地址
- 涉及自动化前，先用手动命令走通一次
- 改 Hermes 配置时，优先查官方文档而不是凭记忆

## For this server

- 当前机器已经完成 GitHub SSH 配置
- gh 默认 Git 协议已切到 SSH
- 适合继续做 Hermes 的仓库管理、技能仓库维护、定时任务探索
