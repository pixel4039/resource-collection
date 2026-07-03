# Linux Troubleshooting

面向这台服务器场景的常见排障入口，重点是“先看什么”。

## First checks

### System basics
```bash
uname -a
whoami
pwd
date
```

### Disk / memory
```bash
df -h
free -h
```

### Processes / ports
```bash
ps aux | less
ss -tulpn
```

### Service status
```bash
systemctl status <service-name>
journalctl -u <service-name> -n 100 --no-pager
```

## Common troubleshooting directions

### 1. 命令能不能运行
先看：
- 命令是否安装
- PATH 是否正确
- 是否在正确的虚拟环境里

可用思路：
```bash
command -v <cmd>
python3 --version
pip --version
```

### 2. Python / venv 问题
先看：
- 是否进了错误环境
- 是否用了系统 Python 而不是 venv
- 是否遇到 PEP 668 限制

原则：
- 尽量使用 venv
- 用户级工具优先放 `~/.local/venvs`

### 3. 网络 / 远程连接问题
先看：
- DNS 是否正常
- 目标端口是否可达
- SSH 配置是否正确

常用检查：
```bash
ping -c 2 github.com
curl -I https://github.com
ssh -T git@github.com
```

### 4. GitHub / Git 问题
先看：
- `gh auth status`
- `git remote -v`
- 当前分支名是否正确
- SSH key 是否被 GitHub 接受

### 5. 服务起不来
先看：
- 日志
- 配置文件
- 端口冲突
- 权限问题

常用检查：
```bash
systemctl status <service>
journalctl -xeu <service>
ss -tulpn | grep <port>
```

## Practical habit

排障时尽量按这个顺序：
1. 先确认现象
2. 再确认环境
3. 再看日志
4. 再做修改
5. 修改后重新验证

不要一上来就盲改配置。
