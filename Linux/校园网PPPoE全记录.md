# 校园网有线（Dr.COM PPPoE）在 Ubuntu 22.04 上跑通全记录

> 2026-12-02。广工大学城校区，有线网要 Dr.COM 认证。官方 Linux 客户端是 2016 年的 `Ver:1.0.1(Pe)`，按 RedHat 5 时代的 `eth0` + `ifconfig` + `rpm` 环境写成，在 Ubuntu 22.04 上几乎每一步都会失败。这篇记录怎么一步步拆掉这些坑，以及最后怎么让它不依赖图形界面自动拨号。
>
> 只想在一台新机器上照做，看 [`PPPoE便携部署.md`](./PPPoE便携部署.md)（操作手册）；这篇是原理与踩坑过程。

---

## 一句话结论

有线物理链路正常但**本身不出网**，认证靠 Dr.COM 建立的 PPPoE 隧道 `ppp0`。客户端打 5 处补丁后能正常拨号，最终改用 systemd 托管无头拨号（开机自动连、掉线 15 秒自动重拨）。实测下行 58.31 Mbps、上行 97.76 Mbps、时延 37 ms。

后来又补了一层 carrier 看门狗：拔网线后 **3 秒内**撤掉 `ppp0` 默认路由交给 WiFi，插回网线 **10 秒左右**自动重拨，全程不需要敲命令（见第 12 节）。

---

## 1. 现象：网线插着，能拿地址但上不了网

```
enp4s0   UP   172.17.79.35/17     # DHCP，100M 全双工
默认路由：WiFi metric 600 / 有线 metric 20100（系统优先走 WiFi）
```

分层排查结果：

| 层级 | 结果 |
| --- | --- |
| 链路 | `carrier=1`，协商 100M 全双工，正常 |
| IP | DHCP 拿到 `172.17.79.35/17`，网关 `172.17.0.1` |
| 网关 | TCP 80 可连 |
| DNS | 用校园 DNS `222.200.115.251` 能解析域名 |
| 公网 | `ping`/`curl` 全部超时 |

访问网关返回 **302**，跳到 `https://selfmanager.gdut.edu.cn/Dr.COM/?redirect=...`，说明是**强制客户端认证门户**，页面上没有网页登录框，只能下载客户端。

> 注意区分"两层地址"：`enp4s0` 的 `172.17.x.x` 是校园内网地址，**不等于**能出网。后面认证成功后多出来的 `ppp0` 才是出网通道。

---

## 2. 关键判断：到底是谁在承载流量

认证成功后：

```bash
ip -br addr show ppp0     # ppp0  UNKNOWN  10.30.92.98 peer 10.30.88.1/32
ip route                  # default dev ppp0 scope link
```

对比测试（决定性证据）：

```bash
# 强制走物理网卡 → 超时
curl --noproxy '*' --interface enp4s0 https://www.speedtest.cn    # http=000
# 走默认路由（ppp0） → 正常
curl --noproxy '*' https://www.speedtest.cn                       # http=200, local=10.30.92.98
```

结论：**`enp4s0` 只承担二层链路，`ppp0` 才是三层出口**；公网侧被 NAT 成一个联通地址（当时是 `58.248.162.232`）。

---

## 3. 老客户端的五个坑

客户端包：`~/Downloads/installers/Dr.Com-LINUX.zip`（15,410,328 字节，内含 32/64 位两份）。只需要 64 位那份，用 Python `zipfile` 解压即可（内层 zip 文件名是 GBK，解压时要注意转码）。

| # | 现象 | 原因 | 做法 |
| --- | --- | --- | --- |
| 1 | 弹窗 `cannot found rp-pppoe rpm` | 启动时执行 `rpm -qa \| grep rp-pppoe`，Ubuntu 没有 `rpm`，包名也不叫 rp-pppoe | 写 `shim/rpm` 兼容脚本 + `sudo apt install -y pppoe`（真正的 `/usr/sbin/pppoe` 必须有） |
| 2 | `setreuid: Operation not permitted`，弹 `no right to login` | 主程序 `DrClientLinux` 一启动就无条件 `setreuid(0,0)`（反汇编确认），普通用户必然 EPERM | 整个客户端用 `sudo -E` 启动；改 `drcomauthsvr` 属主/setuid 是走错方向 |
| 3 | 窗口出来但全白 | root 跑 Qt，X11 共享内存被拒：`X Error: BadAccess ... MIT-SHM` | `QT_X11_NO_MITSHM=1`，必要时加 `QT_GRAPHICSSYSTEM=native -style fusion` |
| 4 | `pppoe-start: ... Quitting`，配置写不进去 | 按 RedHat 路径写 `/etc/sysconfig/network-scripts/ifcfg-ppp0`，Ubuntu 没这目录 | `sudo mkdir -p /etc/sysconfig/network-scripts` |
| 5 | `get network adapter failed`，进度条永远走不完 | 枚举网卡用的是 `ifconfig \| grep "eth"`；Ubuntu 无 `ifconfig`，网卡又叫 `enp4s0` | `shim/ifconfig`（用 `ip` 模拟输出）+ 打过补丁的 `DrClientLinux-enp` |

第 5 条需要改二进制（原程序保持不动，另存副本）：

- 字符串 `ifconfig | grep "eth"` 里的 `eth` → `enp`（文件偏移 `0x8ca23e`）
- 紧接着把 `find_first_of(' ')` 改成 `find_first_of(':')`（偏移 `0x29918`，字节 `0x20` → `0x3a`），否则 `enp4s0:` 后面那个冒号会留在网卡名里

另外两个坑：

- `privillege.sh` 里的 `chown root:root` 实际没生效，`drcomauthsvr` 属主是 `nobody:nogroup`。**但这个不重要** —— 真正调 `setreuid` 的是主程序，不是它。
- `/home` 挂载是 `rw,relatime`，没有 `nosuid`，所以 setuid 本身没问题。

---

## 4. "连接超时"是误报，别再被骗

界面一直弹"连接超时"，但 `ppp0` 明明活着、`curl` 返回 200。原因是客户端的**状态判断**：

- 它执行 `pppoe-status`（PATH 查找，解析到 `/usr/sbin/pppoe-status`）；
- 系统版脚本要求 `/etc/ppp/pppoe.conf` 和 rpm 时代的 PID 文件（`pppoe-adsl.pid.pppoe` / `.pppd`）；
- 而真正的配置写在 `/etc/sysconfig/network-scripts/ifcfg-ppp0`，PID 文件也只叫 `pppoe-adsl.pid`；
- 于是**永远判定为"未连接"**，轮询一次报一次 `Cannot read configuration file`。

两处修补：

1. `DrClient/pppoe-status`（客户端自带那份）：开头改成先用 `ip -4 addr show dev ppp0` 判断，有 IPv4 就 `pppoe-status-exit:0`。
2. `shim/pppoe-status`：因为客户端调用时不带路径，会把 `/usr/sbin` 那份先命中，所以在 shim 目录放同名脚本，加到 PATH 最前面即可覆盖。

还有一个隐蔽点：客户端**每次登录都会用模板重建 `ppp/pppoe-start`**，所以改那个脚本必须连模板 `ppp/pppoe-start~` 一起改，否则下次登录就还原。监控行从

```sh
/sbin/pppoe-status $CONFIG > /dev/null 2>&1
```

改成

```sh
/sbin/ip -4 addr show dev ppp0 2>/dev/null | grep -q 'inet '
```

---

## 5. 正确的启动方式

```bash
# 一条道走到黑的错误写法（会 rpm 报错 / 找不到网卡 / 白屏）
sudo ./privillege.sh && ./DrClientLinux        # 不要用

# 正确：root + shim + MIT-SHM 修复 + enp 补丁副本
cd ~/Downloads/installers/Dr.Com-LINUX/DrClient
sudo -E env PATH="$HOME/Downloads/installers/Dr.Com-LINUX/shim:$PATH" \
  QT_X11_NO_MITSHM=1 QT_GRAPHICSSYSTEM=native ./DrClientLinux-enp -style fusion
```

想让它脱离终端跑（终端可以关），用打包好的脚本：

```bash
sudo -E bash ~/Downloads/installers/Dr.Com-LINUX/drcom-start.sh
# 仓库里也有同一份，可以拷来直接用：
#   ~/Workplaces/linux/campus-pppoe/files/drcom-start.sh
```

**为什么不能直接关终端**：客户端是 `sudo` 起的前台进程，关了终端就 SIGHUP 杀掉它；它退出时会执行 `pppoe-stop`，`ppp0` 随之消失，网就断了。`drcom-start.sh` 用 `setsid` + 重定向让进程完全脱离终端，日志写 `/tmp/drcom.log`。

---

## 6. 更省事的做法：systemd 托管无头拨号

图形客户端其实只是个外壳，真正干活的是客户端目录里的 `ppp/pppoe-start` + `pppd`：

- 不带参数时会自己扫 `/etc/sysconfig/network-scripts/ifcfg-ppp0`，从中取 `ETH=enp4s0`、`USER=3125001266`；
- 密码在客户端登录时已写入 `/etc/ppp/pap-secrets`（600，属主 `nobody`，root 可读）。

所以完全可以不要 GUI。文件放在本仓库 `files/systemd/`（`~/Downloads/installers/Dr.Com-LINUX/systemd/` 是早先的运行时副本，内容一致）：

| 文件 | 作用 |
| --- | --- |
| `drcom-pppoe-watch` | 每 15 秒检查 `ppp0` 有无 IPv4，没有就调 `pppoe-start` 重拨；客户端路径读 `/etc/default/drcom-pppoe` |
| `drcom-pppoe.service` | `Type=simple`，`Restart=always`，`After=network-online.target`，`EnvironmentFile=-/etc/default/drcom-pppoe` |
| `install.sh` | 一次性安装：拷到 `/usr/local/sbin`、`/etc/systemd/system`，写 `/etc/default/drcom-pppoe`，enable + start |
| `uninstall.sh` | 停用并删除上述文件（客户端和 `ifcfg-ppp0` 不动） |

```bash
sudo bash ~/Workplaces/linux/campus-pppoe/files/systemd/install.sh
systemctl status drcom-pppoe
journalctl -u drcom-pppoe -n 50
# 还原：
sudo bash ~/Workplaces/linux/campus-pppoe/files/systemd/uninstall.sh
```

装完的效果：开机自动拨号、拔插网线/待机恢复/被踢后 15 秒内自动重连，**不再需要图形界面**。安装当下不会断网（`ppp0` 已在，服务只是空转）。

和 GUI 的关系：两边都能拨号，同时开会抢 `ppp0`。要用 GUI（改密码、换校区）先 `sudo systemctl stop drcom-pppoe`。

### 还有一个隐藏的第二个拨号器：NetworkManager 的 PPPoE 连接

如果之前在图形界面里手动建过 PPPoE 连接（本例叫 `schoolnetwork`，`connection.type=pppoe`、`interface-name=enp4s0`、`autoconnect=yes`），那么每次网线插上会**同时**发生两件事：

- NM 拉起系统 `pppd` 2.4.9 + `nm-pppd-plugin.so`，建 `ppp1`；
- 本服务拉起客户端自带 `pppd` 2.4.5 + `rp-pppoe.so`，建 `ppp0`。

两个 PADI 撞在一起，PPPoE 服务器只应答一个，另一个表现为 `Timeout waiting for PADO packets` / `LCP: timeout sending Config-Requests`，60 秒一轮循环，日志里能刷出上百次失败。

判别方法：

```bash
nmcli -t -f NAME,TYPE,DEVICE connection show | awk -F: '$2=="pppoe"'
nmcli -t -f connection.autoconnect connection show <名字>
```

处理：**二选一**，留无头服务就关掉 NM 那条（保留配置便于回退）：

```bash
nmcli connection modify schoolnetwork connection.autoconnect no
```

改完把它设为 `no` 的那一刻，服务的下一轮重试（≤15 秒）就能成功。本例实测：13:53:06 网线 Link Up → 13:53:15 发起拨号 → 13:53:17 `PAP authentication succeeded`，拿到 `10.30.92.98`。

确认没用之后可以直接删掉，避免以后又手滑打开：

```bash
nmcli connection delete schoolnetwork
```

### 拔掉网线后 60 秒"黑洞"：有 WiFi 也上不了网

现象：拔掉网线，WiFi 明明连着、能 ping 通 `10.44.0.1` 和 `223.5.5.5`、DNS 也正常，但网页打不开、`curl` 超时。

原因不在 WiFi，在 `ppp0` 抢着当默认网关：

```text
default dev ppp0 scope link                       # metric 0，永远最优先
default via 172.17.0.1 dev enp4s0 metric 100
default via 10.44.0.1 dev wlx40a5ef2d9343 metric 600   # WiFi，排最后
```

pppd 判断"链路死了"靠 LCP 保活，默认 `LCP_INTERVAL=20` × `LCP_FAILURE=3` = **60 秒**。这 60 秒里 `ppp0` 还在、默认路由还在，但网线已断，所有包发出去就掉进黑洞，WiFi 那条 metric 600 的路由根本没机会被用到。

本例实测时间线：14:01:46 `Link is Down` → 14:02:25 重新插上（间隔 39 秒），这段时间 WiFi 完全可用却上不了网。

三个层次的解法（推荐前两个都做）：

```bash
# 1) 让 watchdog 盯 carrier：carrier=0 立刻撤掉 ppp0 默认路由，把出口让给 WiFi
sudo install -m 755 ~/Workplaces/linux/campus-pppoe/files/systemd/drcom-pppoe-watch \
     /usr/local/sbin/drcom-pppoe-watch

# 2) 缩短 LCP 保活，让 pppd 自己 10 秒内就认输（下次拨号生效）
sudo sed -i 's/^LCP_INTERVAL=.*/LCP_INTERVAL=5/; s/^LCP_FAILURE=.*/LCP_FAILURE=2/' \
     /etc/sysconfig/network-scripts/ifcfg-ppp0

# 3) 应用改动（会拆掉当前 ppp0，约 15 秒后自动重拨）
sudo systemctl restart drcom-pppoe
```

新版 watchdog 的逻辑（`files/systemd/drcom-pppoe-watch`）：

| carrier | ppp0 有 IP | 动作 |
| --- | --- | --- |
| 0 | — | 立刻 `ip route del default dev ppp0`；连续 2 次（≈6 秒）后杀掉残留 pppd；再检查是否一条默认路由都不剩 |
| 1 | 有 | 若默认路由被撤过就补回来，正常巡检 15 秒 |
| 1 | 无 | 调 `pppoe-start` 重拨 |

### 坑二：备用出口的默认路由会自己消失

撤掉 `ppp0` 路由后还要求"别的接口确实有默认路由"，否则照样没网。本例就遇到过：WiFi 连着、有 `10.44.213.201`、DHCP 租约里明明写着 `routers = 10.44.0.1`，但 `nmcli` 显示 `IP4.GATEWAY: --`，路由表里没有 `default via 10.44.0.1`——WiFi 变成"有 IP 但没出口"，`curl` 直接报 `No route to host`。

所以 watchdog 在 carrier=0 时多做一步：发现**全局一条默认路由都没有**，就让 NetworkManager 按现有租约重放一次 IP 配置（不重连、不断开）：

```bash
nmcli device reapply wlx40a5ef2d9343
```

这一步实测能立刻把 `default via 10.44.0.1 dev wlx… metric 600` 补回来。万一 reapply 也没用，脚本再读一次 DHCP 里的 `routers` 和 `IP4.GATEWAY`，直接 `ip route add … metric 601` 兜底。

备用出口默认自动识别（`nmcli` 里 state=connected 的 wifi 设备），要指定就写进 `/etc/default/drcom-pppoe`：

```bash
DRCOM_FALLBACK_IF=wlx40a5ef2d9343
```

注意 `systemctl restart` 会把 pppd 一起带走（systemd 默认按 cgroup 杀进程），所以当前 `ppp0` 会短暂消失；如果 WiFi 连着，这段时间不影响上网。

---

## 7. 托盘那个"?"图标

GNOME 显示有线"已连接"但托盘是问号，两者不矛盾：

- 面板只表示链路 + IP 正常；
- 问号来自 **NetworkManager 的联网探测**：它拿自己管的 `enp4s0` 去测外网（`nmcli -f CONNECTIVITY general` 显示 `limited / connected (site only)`），而未认证的 `enp4s0` 本身不出网；
- 真正出网的 `ppp0` 是客户端/服务拉起来的，NM 不认识它（`nmcli` 里 `ppp0: disconnected`），所以它永远看不到这条通道。

想消掉问号（纯显示问题，不影响上网）：

```bash
sudo mkdir -p /etc/NetworkManager/conf.d
sudo tee /etc/NetworkManager/conf.d/99-no-connectivity-check.conf >/dev/null <<'EOF'
[connectivity]
enabled=false
EOF
sudo nmcli general reload
```

副作用：以后连需要网页登录的 WiFi，托盘不再提示"需要登录"。用 `nmcli general reload` 而不是重启 NetworkManager，避免把正在跑的链路搞断。

---

## 8. 验证命令清单

```bash
ip -br addr                      # 看 enp4s0 有没有 IP、ppp0 有没有起来
ip route | head -3               # default 应该 dev ppp0
curl --noproxy '*' --interface enp4s0 -m 5 https://www.baidu.com   # 应超时（证明确实靠隧道）
curl --noproxy '*' -m 8 -o /dev/null -w '%{http_code} local=%{local_ip}\n' https://www.baidu.com
systemctl status drcom-pppoe
journalctl -u drcom-pppoe -n 30
```

---

## 9. 经验（可复用到别的老软件适配）

1. **先分层，再猜**：链路 → IP → 网关 → DNS → 公网 → 应用。每层用独立命令验证，别一上来就重装。
2. **别信界面状态，信 `curl --interface`**。客户端说"超时"、托盘说"无网络"、浏览器说"找不到服务器"，三个都可能骗人。
3. **老软件失败先看它调了什么命令**：`strings` 找出脚本和命令名，必要时 `objdump` 反汇编确认调用点，再决定是"塞 shim"还是"改配置"还是"打二进制补丁"。这次五种手段各用了一次。
4. **改脚本前先找模板**：客户端这类程序常把脚本当模板每次重建，改完运行版不顶用。
5. **shim 优于改系统**：`rpm` / `ifconfig` / `pppoe-status` 都做成 PATH 前置的兼容脚本，`apt` 装的东西越少越好，也便于回滚。
6. **图形程序用 root 跑要防 X11 问题**：`QT_X11_NO_MITSHM=1` 是通用解，白屏/黑块优先试它。
7. **不要用 `ps` 判断目标进程是否在跑**（在受限沙箱里 `ps` 只看得到自己的命名空间，`ppp0` 有流量反而是更可靠的事实依据）。
8. **同一块网卡只能有一个拨号器**：自己写的服务 + NetworkManager 的 PPPoE 连接 + 图形客户端，任意两个同时活着都会互相打断。排查时先数 `ps | grep pppd` 和 `nmcli` 里的 `pppoe` 类型连接，再谈账号密码。
9. **先看 carrier，再看配置**：`cat /sys/class/net/enp4s0/carrier`（1=有线连着）比任何上层日志都快。carrier=0 时一切拨号失败都是必然，别浪费时间调参数。

---

## 10. 未完成 / 待验证

- [x] systemd 服务的**真实拨号**已验证（2026-12-03 13:53）：网线拔插触发 Link Up 后 10 秒内自动拨号成功，`PAP authentication succeeded`，`ppp0=10.30.92.98`，`default dev ppp0`，`curl` 200。同时确认 20 包 0 丢包、RTT 36ms。
- [x] 重复拨号器已清理（2026-12-03 14:0x）：`nmcli connection delete schoolnetwork`，NetworkManager 侧不再有第二个 PPPoE。
- [x] 看门狗 v3 已安装并生效：`/usr/local/sbin/drcom-pppoe-watch`，盯 carrier（3s 一轮）、断线撤路由 + 杀残留 pppd、回线自动重拨。已实测两个方向都正常（见第 12 节）。
- [x] `LCP_INTERVAL=5` / `LCP_FAILURE=2` 已写进 `/etc/sysconfig/network-scripts/ifcfg-ppp0`，pppd 自己 10 秒内就会认输，不再有 60 秒黑洞。
- [ ] 网线本身疑似接触不良：12-03 当天出现多次 `Link is Down`（12:20、12:24、13:04，分别 2 秒到 29 分钟才恢复）。若复发，先换线/换墙插再谈软件。
- [ ] 校区是否要求客户端"心跳"未知。如果无头拨号后出现反复被踢/重拨，说明学校强制客户端在线，那就改成开机自启 GUI 客户端（GNOME autostart + sudoers 白名单）。
- [ ] 校园网是否有网页登录方式（认证页只给客户端下载，未找到网页入口）。
- [ ] 是否长期保留 `pppoe` apt 包与 shim（目前 pppoe 必需，shim 全部只需在客户端目录内）。
- [ ] 客户端本体（15 MB 压缩包 / 18 MB 二进制）不适合进仓库，是否需要另行备份到 `~/Apps` 待定；适配过程已可一键重放（见下一节）。

---

## 11. 仓库里的可复用文件（`files/`）

客户端本体不进仓库，只保留**能一键重放的全部补丁与自动化**：

```
files/
├── patch-client.sh              # 给解压后的客户端打全部补丁（幂等，可重复执行）
├── drcom-start.sh               # 脱离终端启动 GUI 客户端
├── shim/
│   ├── rpm                      # 骗过 rpm -qa | grep rp-pppoe
│   ├── ifconfig                 # 用 ip 模拟 ifconfig，供客户端枚举网卡
│   └── pppoe-status             # ppp0 有 IP 就报"已连接"，消除超时误报
└── systemd/
    ├── drcom-pppoe-watch        # 看门狗：盯 carrier（3s），断线撤路由/杀 pppd，回线自动重拨
    ├── drcom-pppoe.service      # 开机自启 + 崩溃自动重启
    ├── install.sh               # 安装（写 /etc/default/drcom-pppoe）
    └── uninstall.sh             # 卸载
```

`patch-client.sh` 做了四件事：生成 `DrClientLinux-enp`（两处二进制补丁，带偏移校验，版本不符会直接中止）、改 `ppp/pppoe-start` 与其模板 `pppoe-start~` 的监控行、给 `DrClient/pppoe-status` 插入 `ip` 判断、把三个 shim 复制到客户端上级的 `shim/`。落地用 `os.replace`，客户端正在运行也不会 `Text file busy`。

**重装系统 / 换机器后恢复整套环境的顺序**：

```bash
# 1. 解压官方包（只需 64 位那层），得到 DrClient 目录
# 2. 打补丁（默认路径就是 ~/Downloads/installers/Dr.Com-LINUX/DrClient）
bash ~/Workplaces/linux/campus-pppoe/files/patch-client.sh
sudo apt install -y pppoe                      # 提供 /usr/sbin/pppoe
sudo mkdir -p /etc/sysconfig/network-scripts   # 客户端按 RedHat 路径写 ifcfg-ppp0

# 3. 首次登录（必须有一次图形登录，才会生成 ifcfg-ppp0 和 pap-secrets）
sudo -E bash ~/Workplaces/linux/campus-pppoe/files/drcom-start.sh

# 4. 之后交给 systemd，不再需要 GUI
sudo bash ~/Workplaces/linux/campus-pppoe/files/systemd/install.sh
```

第 3 步不能省：`ifcfg-ppp0`（含 `ETH` / `USER`）和 `/etc/ppp/pap-secrets`（密码）都是客户端登录时才写出来的，仓库里不含凭据。

---

## 12. 最终验收：只留无线也正常（2026-12-03 14:36）

场景：网线拔掉，机器上只剩 USB 无线网卡 `wlx40a5ef2d9343`。

| 检查项 | 实测结果 |
| --- | --- |
| 设备状态 | `wlx40a5ef2d9343: wifi connected: gdut`；`enp4s0: ethernet unavailable`（网线没插） |
| 地址 | `10.44.213.201/16`，网关 `10.44.0.1`，DNS `222.200.115.252` 等 4 个 |
| 默认路由 | 只有一条：`default via 10.44.0.1 dev wlx… metric 600` |
| 网关丢包 | 0%（RTT 13–77 ms） |
| 公网 `223.5.5.5` | 3/3 通，0% 丢包，平均 48 ms |
| DNS | 正常解析 `www.baidu.com` |
| HTTP | baidu 200 / qq 302，耗时约 0.06 s |
| 拨号残留 | `pppd` 进程 0 个，`ppp0` 不存在（网线没插，正常） |
| 服务 | `drcom-pppoe.service` = `active (running)` + `enabled`（开机自启） |

看门狗日志印证了让路动作：

```
14:29:34 备用出口路由已由 NetworkManager 恢复
14:29:37 carrier 持续 down：结束 pppd(9503)，等网线回来重拨
```

### 现在的自动行为（不用记命令）

| 场景 | 看门狗动作 | 恢复时间 |
| --- | --- | --- |
| 网线拔掉 | 读到 `carrier=0` → 立刻 `ip route del default dev ppp0`；连续 2 次（约 6 s）杀掉残留 `pppd`；若一条默认路由都不剩，`nmcli device reapply` 唤回 WiFi 出口 | 约 3 秒内 WiFi 接管 |
| 网线插回 | `carrier=1` 且 `ppp0` 没 IP → 调 `ppp/pppoe-start` 重拨，成功即把默认路由切回 `ppp0` | 约 10 秒 |
| 短时抖动（拔了立刻插） | 会话还在就只补回被撤的默认路由，不重拨 | 秒级 |
| 开机 | systemd 拉起服务 → 有 carrier 就拨号 | 开机即连 |

### 收尾状态一览

- 重复拨号源已消除：`schoolnetwork`（NetworkManager 的 PPPoE 连接）已删除。
- 看门狗 v3 落在 `/usr/local/sbin/drcom-pppoe-watch`；配置在 `/etc/default/drcom-pppoe`（`DRCOM_CLIENT`、`DRCOM_INTERVAL`，`ETH` 从 `ifcfg-ppp0` 读）。
- 终端可以随便关：服务在 systemd 下跑，`setsid` 的 GUI 方案只是备用。
- 唯一遗留风险是**物理层**：这块口/这根线多次出现 `carrier=0` 假死，无线能顶住，但有线 100M 全双工比无线快，建议换线或换墙插。

---

## 附：关键文件位置

| 路径 | 说明 |
| --- | --- |
| `~/Workplaces/linux/campus-pppoe/README.md` | 本文 |
| `~/Workplaces/linux/campus-pppoe/files/` | 全部补丁与自动化脚本（可复用的源） |
| `~/Downloads/installers/Dr.Com-LINUX.zip` | 官方客户端原始包（32/64 位都在，未改动） |
| `~/Downloads/installers/Dr.Com-LINUX/DrClient/` | 解压后的 64 位客户端 |
| `~/Downloads/installers/Dr.Com-LINUX/DrClient/DrClientLinux-enp` | 打过 enp 补丁的副本（用它启动） |
| `~/Downloads/installers/Dr.Com-LINUX/shim/` | 三个兼容脚本的运行时副本 |
| `~/Downloads/installers/Dr.Com-LINUX/drcom-start.sh` | 脱离终端启动 GUI 客户端（运行时副本） |
| `~/Downloads/installers/Dr.Com-LINUX/systemd/` | 无头自动拨号的运行时副本 |
| `/etc/default/drcom-pppoe` | 服务生成的配置：客户端路径、轮询间隔 |
| `/etc/sysconfig/network-scripts/ifcfg-ppp0` | 客户端生成的拨号配置（`ETH=enp4s0`、`USER=...`） |
| `/etc/ppp/pap-secrets` | 客户端登录时写入的密码 |
| `/tmp/drcom.log` | GUI 客户端运行日志 |

---

_最后更新：2026-12-03（12-02 打通有线，12-03 补齐断线让路与自动重拨）_
