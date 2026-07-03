# Useful Commands

适合当前这台服务器长期保留的一组高频命令。

## System

```bash
uname -a
whoami
hostname
pwd
date
```

## Files / disk

```bash
df -h
du -sh <path>
find . -maxdepth 2 -type f
```

## Memory / processes / ports

```bash
free -h
ps aux
ss -tulpn
```

## Services / logs

```bash
systemctl status <service>
systemctl list-units --type=service --state=running
journalctl -u <service> -n 100 --no-pager
```

## Git / GitHub

```bash
git status
git branch -vv
git remote -v
gh auth status
ssh -T git@github.com
```

## Python / virtualenv

```bash
python3 --version
python3 -m venv <venv-dir>
source <venv-dir>/bin/activate
pip list
```

## Networking

```bash
ping -c 2 github.com
curl -I https://github.com
curl ifconfig.me
```

## Hermes-oriented paths

```bash
cd ~/.hermes
cd /home/ubuntu/resource-collection
cd /home/ubuntu/hermes-skills-simplelife
```

## Notes

- 对系统状态、时间、磁盘、进程等，优先查实况，不凭印象判断
- 进行修改前先做只读检查
- 对长期命令可后续再按主题拆分成 cheatsheet
