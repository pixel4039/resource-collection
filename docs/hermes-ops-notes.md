# Hermes Ops Notes

这份文档用于记录与当前服务器上 Hermes 使用最相关的运维要点。

## Current server context

- Host: Linux server (Ubuntu)
- Main use: 部署 Hermes、练习、仓库维护
- GitHub access: 已完成 SSH 配置
- gh default protocol: ssh
- SSH port for this server: 49222

## Why this file exists

把容易忘、但之后还会重复用到的运维上下文集中放一处，避免零散散落在聊天记录里。

## Suggested sections to maintain over time

### 1. Access
- SSH 端口是否改动
- 认证方式：密码 / key
- GitHub SSH key 是否可用

### 2. Hermes runtime
- 使用哪个 profile
- 主要 provider / model
- 是否启用 cron / gateway / plugins
- 关键配置文件位置

### 3. Python environment
- 用户级虚拟环境位置
- 是否已安装 python3-venv / pip
- 与 Hermes / Agent Reach 相关的 venv 路径

### 4. Git / repositories
- 常用仓库路径
- 默认分支命名
- 是否统一使用 SSH remote

## Current known notes

- 用户级 Python 工具环境适合放在 `/home/ubuntu/.local/venvs`
- Agent Reach 已在用户目录下配置过专用 venv
- 这台服务器当前没有生产业务负载，更适合实验、练习和 Hermes 部署
- 进行系统改动、迁移、删除、重启前，应先明确告知并取得同意

## Useful paths

- Hermes home: `~/.hermes`
- Local venv base: `~/.local/venvs`
- GitHub SSH config: `~/.ssh/config`
- Resource repo: `/home/ubuntu/resource-collection`
- Hermes skills repo: `/home/ubuntu/hermes-skills-simplelife`
