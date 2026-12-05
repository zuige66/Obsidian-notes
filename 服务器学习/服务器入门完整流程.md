---
title: 服务器入门完整流程
date: 2026-12-02 17:12:00
updated: 2026-12-05 23:30:00
description: 记录一台 Linux 云服务器从 SSH 登录、密钥配置、账号安全、常用命令、端口域名检查，到部署独立服务的完整流程。
tags:
  - 服务器
  - Linux
  - SSH
  - 密钥
  - Nginx
  - 教程
categories:
  - 技术
---

## 前言

　　这台 Linux 云服务器用于学习和部署独立的 Web 服务。已知信息：公网 IP `104.168.22.222`，域名 `dentrobot.com`，配置约 2.5 GB 内存、50 GB 磁盘，管理账号 `root`，80 端口已有网站，暂时不要覆盖。

　　全文按真实操作顺序整理：从 SSH 登录和密钥配置开始，熟悉常用命令、端口与域名，再在不影响现有网站的前提下部署独立服务，最后补充对外提供服务的前置条件和故障排查。截图里出现过的密码应视为已经泄露，文中不保存密码；服务器由多人共用时，不要擅自修改 root 密码。

## 一、登录前的准备

　　SSH 是登录 Linux 服务器的方式，不是服务器本身。Windows 10/11 通常自带 `ssh` 命令，在 PowerShell 里直接使用最方便；Xshell、FinalShell、Termius、MobaXterm 等图形化 SSH 工具本质相同，只是把地址、端口、账号填进界面，再提供一个会话窗口。

　　需要提前确认：

- 公网 IP：`104.168.22.222`
- SSH 端口：默认 `22`
- 用户名：目前为 `root`
- 登录密码，或 SSH 私钥文件
- 系统类型：Ubuntu、Debian、CentOS 等 Linux 发行版

　　密码只在登录窗口中输入，不写进代码、Markdown 或 Git 仓库。

## 二、首次登录

### PowerShell 登录

　　打开 PowerShell，执行：

```powershell
ssh root@104.168.22.222    # 以 root 身份登录服务器，回车后输入密码
```

　　SSH 端口不是 22 时，改用：

```powershell
ssh -p 端口号 root@104.168.22.222    # -p 指定非默认 SSH 端口
```

　　第一次连接会显示主机指纹并询问：

```text
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

　　确认 IP 无误后输入 `yes`，随后输入密码。Linux 输入密码时不显示字符或星号，输入完成后按 Enter。

　　登录成功后执行只读命令了解服务器：

```bash
whoami                # 显示当前登录用户名，确认是不是 root
hostname              # 显示服务器主机名
cat /etc/os-release   # 查看系统发行版和版本号
uname -a              # 查看内核版本与 CPU 架构
uptime                # 查看开机时长与 1/5/15 分钟平均负载
free -h               # 以 GB/MB 为单位查看内存和交换分区
df -h                 # 查看各分区已用和可用空间
ip addr               # 查看网卡与 IP 地址
ss -lntp              # 列出正在监听的本机 TCP 端口及所属进程
```

　　退出使用 `exit`。

　　后续若出现 `REMOTE HOST IDENTIFICATION HAS CHANGED`，不要立即删除记录，先确认服务器是否重装或更换了密钥。

### 图形化 SSH 工具登录

　　任何 SSH 工具的操作步骤都是一样的：

- 新建一个 SSH 会话。
- 主机地址填 `104.168.22.222`，端口填 `22`，协议选 `SSH`。
- 首次连接会提示主机指纹，确认 IP 无误后接受。
- 用户名填 `root`，再输入密码并按 Enter。

　　图形化工具只是把上面这几步变成表单，连上之后的命令与 PowerShell 完全一致。

### 登录失败怎么办

　　出现 `Permission denied, please try again.` 说明 SSH 端口可达，但账号验证失败；网络、IP 和 SSH 服务本身正常。先按 `Ctrl+C` 退出，避免连续失败触发临时封禁。

- 切到英文输入，检查大写锁定。
- 注意大小写，以及数字 `0/1` 与字母 `O/l/I` 的区别。
- 粘贴后不要输入多余空格。
- 向提供服务器的人确认账号是否为 `root`、端口是否为 `22`、密码是否已改、是否只允许密钥登录。
- 拥有云厂商后台权限时，使用控制台网页终端或 VNC 检查，或使用“重置密码”；操作前确认不会影响其他使用者。

　　需要详细客户端日志时执行：

```powershell
ssh -vvv root@104.168.22.222    # -vvv 输出最详细的连接与认证过程，用于定位失败环节
```

　　恢复登录后应通过 `passwd` 更换截图里暴露过的密码，仅在服务器归属明确且不影响其他人时执行。新密码至少 16 位，存入密码管理器。长期建议使用普通用户和 SSH 密钥，并先验证新方式能登录，再调整 root 或密码登录策略。

## 三、SSH 公钥与私钥

### 原理：为什么密钥比密码安全

　　SSH 支持两种认证方式：密码和密钥。

- **公钥（public key）**：可以公开，放在服务器的 `~/.ssh/authorized_keys` 里，相当于“门锁”。
- **私钥（private key）**：必须只留在自己的电脑上，绝不外发、绝不上传服务器、绝不提交进 Git，相当于“钥匙”。

　　登录时服务器拿公钥出一道题，只有持有私钥的客户端能算出正确答案，服务器验证通过即放行。私钥本身从不在网络上传输，所以不存在被键盘记录、被暴力猜测的问题；即使密码泄露，密钥登录仍然拦得住。反过来，私钥一旦泄露，等于把钥匙交给了别人，只能立即删除服务器上对应的公钥。

　　一对密钥由同一次生成产生，公钥文件带 `.pub` 后缀，私钥文件没有后缀。公钥丢了可以重新复制，私钥丢了就只能重新生成一对。

### 生成密钥对

　　在**自己的电脑**上（不是服务器上）执行：

```powershell
ssh-keygen -t ed25519 -C "zuige-笔记本"    # 生成 ed25519 密钥对，-C 是备注，用于日后区分是哪个设备
```

　　连续回车即可，期间会提示：

```text
Enter file in which to save the key (C:\Users\用户名\.ssh\id_ed25519):
Enter passphrase (empty for no passphrase):
```

- 第一项是保存路径，直接回车使用默认值。
- 第二项是私钥口令（passphrase），可以留空；填了更安全，但每次登录要多输一次，也可以配合 `ssh-agent` 免重复输入。

　　生成后得到两个文件：

```text
~/.ssh/id_ed25519        # 私钥，权限必须严格，不交给任何人
~/.ssh/id_ed25519.pub    # 公钥，需要上传到服务器
```

　　需要兼容老旧系统时才用 RSA，命令为 `ssh-keygen -t rsa -b 4096 -C "备注"`，密钥更长、更慢，安全性反而不如 ed25519。

### 把公钥上传到服务器

　　服务器上要有一个 `~/.ssh` 目录和一个 `authorized_keys` 文件，公钥追加进去即可。

　　Linux / macOS 或带 `ssh-copy-id` 的环境，一条命令完成：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub root@104.168.22.222    # 自动创建 ~/.ssh 目录并把公钥追加到 authorized_keys
```

　　Windows PowerShell 没有 `ssh-copy-id`，改用管道手动追加：

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh root@104.168.22.222 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"    # 读取本地公钥，通过 SSH 追加到服务器并顺手修正权限
```

　　上传后可以在服务器上核对：

```bash
cat ~/.ssh/authorized_keys    # 查看已授权的公钥，确认末尾出现了自己那条备注
wc -l ~/.ssh/authorized_keys  # 统计行数，多台设备就是多行，每行一把钥匙
```

　　每台设备生成各自的密钥对，各自追加一行，不要多台机器共用同一把私钥；将来某台设备丢失，只需删掉对应那一行。

### 用私钥登录

　　密钥就位后直接登录，SSH 会自动读取默认路径的私钥：

```powershell
ssh root@104.168.22.222    # 私钥在默认路径时无需额外参数
```

　　私钥不在默认路径、或一个服务器对应多把钥匙时，显式指定：

```powershell
ssh -i $env:USERPROFILE\.ssh\id_ed25519 root@104.168.22.222    # -i 指定本次使用的私钥文件
```

```bash
ssh -i ~/.ssh/id_ed25519 root@104.168.22.222    # Linux/macOS 写法
```

　　想确认这次到底是密码登录还是密钥登录，加 `-v` 看认证过程：

```bash
ssh -v root@104.168.22.222    # 日志里出现 Authenticated to ... (publickey) 即为密钥登录成功
```

　　私钥设了口令时，可以用 `ssh-agent` 在本次会话内缓存：

```powershell
ssh-add $env:USERPROFILE\.ssh\id_ed25519    # 把私钥加入代理，之后同一会话内不再重复输口令
ssh-add -l                                  # 列出代理中已加载的密钥
```

### 用配置文件简化命令

　　每次敲 IP 和用户名容易出错，可以在本地写一个别名。编辑 `~/.ssh/config`（Windows 为 `C:\Users\用户名\.ssh\config`，文件不存在就新建）：

```text
Host dent                       # 自定义别名，之后用 ssh dent 即可
    HostName 104.168.22.222     # 服务器地址
    User root                  # 登录用户名
    Port 22                    # SSH 端口
    IdentityFile ~/.ssh/id_ed25519    # 指定使用的私钥
    ServerAliveInterval 60     # 每 60 秒发一次保活包，避免长时间无操作被断开
```

　　之后登录只需：

```powershell
ssh dent    # 读取 ~/.ssh/config 中名为 dent 的配置，等价于上面整条命令
```

### 权限要求（最常见的坑）

　　OpenSSH 对权限极其敏感，权限过宽会直接拒绝使用密钥，报 `bad permissions` 或 `Permissions 0644 ... are too open`。

　　服务器端：

```bash
chmod 700 ~/.ssh                 # 目录只允许本人进入
chmod 600 ~/.ssh/authorized_keys # 文件只允许本人读写
chmod 700 /root                  # 家目录不能被其他用户读取，否则 sshd 也会拒绝
ls -ld ~/.ssh ~/.ssh/authorized_keys    # 核对权限是否为 drwx------ 和 -rw-------
```

　　Windows 本地私钥也要收紧继承权限，否则同样报错：

```powershell
icacls "$env:USERPROFILE\.ssh\id_ed25519" /inheritance:r /grant:r "${env:USERNAME}:(R)"    # 去掉继承权限，只保留当前用户读取
```

### 关闭密码登录（可选，最后再做）

　　密钥确认能稳定登录之后，才可以考虑关掉密码登录。**顺序不能反**，先关密码再验密钥，一旦出错就再也进不去，只能去云厂商控制台救场。

　　先备份并检查当前配置：

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak    # 改配置前先备份，出错可回滚
grep -E 'PubkeyAuthentication|PasswordAuthentication' /etc/ssh/sshd_config    # 查看这两项当前取值
```

　　编辑 `/etc/ssh/sshd_config`，确认存在或改成：

```text
PubkeyAuthentication yes        # 允许密钥认证，必须为 yes
PasswordAuthentication no      # 禁止密码登录，改完只能靠密钥进入
PermitRootLogin prohibit-password    # root 只能用密钥登录，不能用密码
```

　　改完先验证语法，再重载：

```bash
sshd -t                     # 只检查配置语法，不改动运行状态；无输出即通过
systemctl reload ssh        # Debian/Ubuntu 重载 SSH 服务，已建立的连接不中断
systemctl reload sshd       # CentOS/RHEL 的服务名是 sshd
```

　　重载（reload）不是重启（restart），reload 不会踢掉当前会话，正好用来留一条后路：重载后**不要关掉现在这个窗口**，另开一个新窗口试密钥登录，成功后再关。

　　多人共用的服务器不要单方面关闭密码登录，否则其他人会直接失去访问。需要回滚时：

```bash
cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config    # 恢复备份
systemctl reload ssh                                # 重新加载，恢复密码登录
```

### 红线

- 私钥不发给任何人、不放在服务器上、不进 Git 仓库、不贴到聊天工具里。
- 公钥可以随便给，它本来就是公开的。
- 截图、日志、求助信息里出现私钥内容，等同于泄露，立即重新生成。
- 关闭密码登录前，先用新方式成功登录过一次。

## 四、登录后的检查与常用命令

　　使用 root 时每条命令都拥有最高权限，输入前认真检查。不要执行来源不明的脚本，也不要执行 `rm -rf` 这类删除命令。

### 系统状态

```bash
who                                  # 查看当前有哪些用户在线、从哪个 IP 登录
last -n 20                           # 查看最近 20 条登录记录，异常 IP 要警惕
ps aux                               # 列出所有进程及 CPU、内存占用
top                                  # 实时查看进程和负载，按 q 退出
ss -lntp                             # 查看监听端口与对应进程
systemctl status nginx               # 查看 Nginx 服务状态，只读
journalctl -u nginx -n 100 --no-pager # 查看 Nginx 最近 100 行日志，不分页
```

### 目录与文件

```bash
pwd           # 显示当前所在目录
ls -lah       # 列出目录内容，含隐藏文件、权限、大小
cd /var/www   # 进入指定目录
cd ..         # 返回上一级目录
cd ~          # 回到当前用户的家目录
cat 文件名    # 一次性输出文件全部内容，适合短文件
less 文件名   # 分页查看长文件，按 q 退出
head -n 30 文件名   # 查看文件前 30 行
tail -n 50 文件名   # 查看文件后 50 行，日志排查最常用
tail -f 文件名      # 持续跟踪文件新增内容，按 Ctrl+C 停止
```

### 资源占用

```bash
uptime              # 看平均负载，长期高于 CPU 核数说明压力过大
free -h             # 看内存与交换分区使用情况
df -h               # 看各分区剩余空间
du -sh /var/www/*   # 统计 /var/www 下每个子目录的占用大小
```

　　磁盘接近 100% 时，服务可能无法写日志或启动。

### 修改前先备份

```bash
cp 原文件 原文件.bak    # 复制一份备份，文件名必须换成实际值
```

　　修改 Nginx 后先运行 `nginx -t`，通过后才可重载。谨慎对待 `rm`、`mv`、`chmod`、`chown`、`systemctl stop/restart`、防火墙和 SSH 配置修改，以及下载后直接交给 shell 的脚本；不清楚时先看 `命令 --help` 或 `man 命令`。

## 五、端口、域名与备案

　　常见端口用途：

| 端口 | 常见用途 |
| --- | --- |
| `22` | SSH 远程登录 |
| `80` | HTTP 网站 |
| `443` | HTTPS 网站 |

　　服务器的 80 端口已有网站，不要让新程序直接占用 80 端口，也不要停止现有 Web 服务。登录服务器后检查：

```bash
ss -lntp                                  # 列出所有监听端口
ss -lntp | grep -E ':22|:80|:443'         # 只看这三个关键端口被谁占用
systemctl status nginx                    # 查 Nginx 是否在运行
systemctl status apache2                  # 查 Apache2 是否在运行
systemctl status httpd                    # 查 CentOS 系的 httpd 是否在运行
```

　　有些服务不存在很正常，不要为了测试而启动它们。安装 Nginx 后可运行 `nginx -T` 展开配置，重点查看 `server_name`、`listen`、`root` 和 `proxy_pass`。

　　在 Windows PowerShell 中检查域名：

```powershell
nslookup dentrobot.com              # 查询域名解析结果，看是否指向服务器 IP
curl.exe -I http://dentrobot.com    # 只看响应头，确认 80 端口是否通
curl.exe -I https://dentrobot.com   # 确认 443 与证书是否正常
```

　　DNS 结果包含 `104.168.22.222` 才表示域名指向这台服务器。服务器内部可测试：

```bash
curl -I http://127.0.0.1    # 在服务器本机测试 Web 服务是否响应，排除网络因素
```

　　`200` 表示成功，`301/302` 表示跳转，`404` 表示路径不存在，`502` 常表示反向代理找不到后端。

　　需要独立子域名时，先在 DNS 中添加指向服务器 IP 的 A 记录，例如 `api.dentrobot.com`。

　　解析、网站部署、ICP 备案和 HTTPS 是四件不同的事。打开工信部备案管理系统 <https://beian.miit.gov.cn/>，进入 ICP 备案查询，输入根域名（不带 `http://`、`https://`、路径或 `www`）。查询结果显示有效备案号和主办单位才说明域名已备案。域名解析成功、网站能通过 IP 打开，都不等于域名已备案。服务器位于中国大陆时，域名对外提供网站服务通常需要先完成备案。

## 六、部署独立服务

　　目标是不影响 80 端口上的现有网站：

```text
浏览器 → HTTPS 443 → Nginx → 127.0.0.1:3001（自己的程序）
```

　　自己的程序只监听 `127.0.0.1:3001`，由 Nginx 负责 HTTPS 和转发。部署前检查：

```bash
ss -lntp | grep ':3001'    # 确认 3001 端口是否已被占用
nginx -T                   # 展开 Nginx 全部生效配置，确认没有冲突站点
```

　　3001 已占用时选择另一个端口。

　　Nginx 配置示例（证书路径必须换成真实值，不能直接照抄）：

```nginx
server {
    listen 443 ssl;                 # 监听 443 并启用 HTTPS
    server_name api.dentrobot.com;  # 该站点绑定的域名

    ssl_certificate /实际证书路径/fullchain.pem;      # 证书链文件，按实际路径替换
    ssl_certificate_key /实际证书路径/privkey.pem;    # 证书私钥文件，按实际路径替换

    location / {
        proxy_pass http://127.0.0.1:3001;              # 把请求转发给本机 3001 端口的程序
        proxy_set_header Host $host;                   # 透传原始域名
        proxy_set_header X-Real-IP $remote_addr;       # 透传真实客户端 IP
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  # 追加代理链 IP
        proxy_set_header X-Forwarded-Proto $scheme;    # 告知后端原始协议是 http 还是 https
    }
}
```

　　安全修改顺序：

1. 找到实际配置并备份。
2. 新增独立站点配置，不覆盖原站点。
3. 执行 `nginx -t`。
4. 检查成功后再执行 `systemctl reload nginx`。
5. 用 `curl -I` 和浏览器确认新旧服务都正常。

　　重载 Nginx 会影响服务器上的公共服务，操作前必须确认配置正确。不要直接修改 `/etc/nginx/nginx.conf`。正式程序应由 `systemd` 管理，不要依赖一直开着的 SSH 窗口；具体配置取决于 Node.js、Python、Java 等技术。

## 七、对外提供服务的前置条件

　　服务要在公网上被别人访问，一般需要：

- 一个可控制的有效域名。
- 域名完成 ICP 备案（服务器在中国大陆时）。
- 配置可信的 HTTPS 证书。
- 云厂商安全组／防火墙放行 443 端口。
- 如果接入第三方平台（App、公众号等），平台侧通常还要把域名加入其白名单或合法域名列表，且大多只接受 HTTPS。

　　涉及用户上传文件的接口，按下面的链路处理，不要在图省事的前端里假装校验：

```text
用户选择文件
    ↓
上传到自己的 HTTPS 接口
    ↓
服务端校验类型、大小与内容
    ↓
通过：返回结果
不通过：拒绝并提示
    ↓
服务器删除临时文件
```

　　不要长期保存用户上传的原图或原始文件；只为必要的校验短暂使用，并在处理完成后删除。

## 八、故障排查

　　原则：先观察再修改，一次只改一件事，修改前备份，修改后验证。

　　域名打不开时，先在 Windows 检查 DNS 指向与端口连通：

```powershell
nslookup dentrobot.com              # 确认域名当前解析到哪个 IP
curl.exe -I http://dentrobot.com    # 测试 80 端口与跳转是否正常
curl.exe -I https://dentrobot.com   # 测试 443 端口与证书是否正常
```

　　服务器端逐层检查：

```bash
uptime                                   # 负载是否异常飙升
df -h                                    # 磁盘是否写满
free -h                                  # 内存是否耗尽或大量使用 swap
ss -lntp                                 # 目标端口是否在监听
systemctl status nginx                   # Nginx 是否活着
journalctl -u nginx -n 100 --no-pager    # 看最近日志里的报错原因
```

　　常见 HTTP 状态：

| 状态 | 检查方向 |
| --- | --- |
| `200` | 请求成功 |
| `301/302` | 检查跳转目标 |
| `403` | 检查权限或访问规则 |
| `404` | 检查路径和路由 |
| `500` | 查看应用日志 |
| `502` | 检查后端程序和代理端口 |
| `504` | 检查后端卡死或超时 |

　　密钥登录失败时，单独确认 SSH 侧的原因：

```bash
ssh -vv root@104.168.22.222                                  # 本地看认证过程，确认是否尝试了 publickey
ls -ld ~/.ssh ~/.ssh/authorized_keys                         # 服务器上看权限是否为 700 / 600
tail -n 50 /var/log/auth.log                                 # Debian/Ubuntu 看认证失败的具体记录
tail -n 50 /var/log/secure                                   # CentOS/RHEL 的对应日志文件
```

　　求助时提供命令、完整报错、系统版本、服务状态和最近日志，必须遮住密码、私钥、API Key、Cookie、数据库密码和令牌。

## 九、后续建议

　　即使暂时使用 root，长期部署也建议创建独立用户，避免误操作整个服务器。示例仅供服务器所有者确认后执行：

```bash
adduser pindou              # 创建普通用户 pindou
usermod -aG sudo pindou     # 把 pindou 加入 sudo 组，允许其执行管理命令
```

　　之后使用：

```powershell
ssh pindou@104.168.22.222    # 用普通用户登录，需要提权时在命令前加 sudo
```

　　普通用户也可以配置自己的密钥：

```bash
ssh-keygen -t ed25519 -C "pindou-笔记本"    # 在本地生成密钥对
ssh-copy-id pindou@104.168.22.222           # 把公钥追加到该用户的 authorized_keys
```

　　多人共用服务器时，创建用户、调整防火墙、修改 SSH 配置或更改 root 密码前，先确认不会影响现有使用者。

　　第一次登录时推荐的操作顺序：

1. 用 PowerShell 或图形化 SSH 工具登录。
2. 执行系统信息和磁盘检查命令。
3. 生成密钥并上传公钥，验证密钥可以登录。
4. 使用 `ss -lntp` 查看现有端口。
5. 查看 Nginx/Apache 状态，先不修改。
6. 在本机查询域名 DNS 和工信部备案。
7. 确认域名、备案、HTTPS 条件满足后，再部署自己的服务。
8. 后端先监听 `127.0.0.1:3001`，避免直接暴露端口。
9. 最后配置 Nginx 子域名与平台侧白名单。

## 十、常见问题

- **密码输入时没有显示**：Linux SSH 输入密码默认不显示任何内容，直接输入后按 Enter。
- **SSH 工具与云服务器控制台的区别**：SSH 工具通过 22 端口远程登录；控制台由云厂商提供，通常还能管理重启、安全组、快照等资源。
- **公钥和私钥有什么区别**：公钥放服务器，可以公开；私钥留本地，绝不外发。生成时是一对，丢掉公钥可以重传，丢掉私钥只能重新生成一对。
- **为什么密钥登录更安全**：私钥不在网络上传输，也无法被猜测，密码泄露不会影响密钥登录。
- **能不能多台电脑共用一把私钥**：技术上可以，但不好排查也不好追责。每台设备生成一对，服务器上多行公钥更清晰。
- **改完 SSH 配置连不上了**：用云厂商控制台网页终端登录，恢复备份的 `sshd_config` 后重载服务。
- **能否直接用服务器 IP 对外提供接口**：开发测试可临时使用，正式对外通常需要已备案的 HTTPS 域名，很多平台不接受 IP。
- **能否直接占用 80 端口**：不建议。80 端口已有网站，应让程序监听其他本地端口，再通过 Nginx 反向代理。
- **能否一直使用 root**：技术上可以，但误操作会影响整台服务器，正式部署更适合独立普通用户。
