# 换一台 Linux 用这个校园网：照这个流程走

> 给同学/新机器的操作手册。详细原理和踩坑过程见 [`校园网PPPoE全记录.md`](./校园网PPPoE全记录.md)，这里只讲怎么做。
>
> 依据：广东工业大学大学城校区，Dr.COM 客户端 `Ver:1.0.1(Pe)`（2016-10-17 版），Ubuntu 22.04 / X11。换校区或换客户端版本见最后一节。

---

## 0. 先确认三件事，别白折腾

| 检查 | 命令 / 现象 | 不符合就别往下走 |
| --- | --- | --- |
| 网线链路正常 | `cat /sys/class/net/enp*/carrier` → `1`，`ip -br addr` 有 `172.x` 或 `10.x` 地址 | 没地址先查 DHCP、网线、交换机口 |
| 是 Dr.COM PPPoE 模式 | 认证后 `ip -br addr` 里出现 **`ppp0`**；`ip route` 里 `default dev ppp0` | 没有 `ppp0` 说明是网页认证 / 802.1x，本文不适用 |
| 门户只给客户端 | `curl -D- http://<网关IP>/` 返回 302 跳到 `selfmanager.gdut.edu.cn/Dr.COM/...` | 有网页登录框就直接用网页登录，不用装客户端 |

只有"必须装客户端、且认证后走 `ppp0`"这种，才需要下面这套。

---

## 1. 把客户端包弄到本机

未认证时上不了网，所以先借一个能上网的通道（手机热点 / 已认证的 WiFi），把门户上的 Linux 包下载下来：

```bash
# 浏览器打开门户 → 点 Linux 图标，或直接抓链接
mkdir -p ~/Apps && cd ~/Apps
# 假设包名 Dr.Com-LINUX.zip
unzip -o Dr.Com-LINUX.zip
```

包里是 32 位和 64 位两层 zip，**只要 64 位**（内层 zip 的文件名是 GBK，`unzip` 可能显示乱码，内容没问题）：

```bash
cd Dr.Com-LINUX
unzip -o *64*.zip        # 解出 DrClient/ 目录
ls DrClient/             # 应该有 DrClientLinux、pppoe-status、ppp/、DrClientConfig
```

把 `DrClient` 放到哪都行，后面用变量 `CLIENT` 指过去：

```bash
export CLIENT=~/Apps/Dr.Com-LINUX/DrClient
```

---

## 2. 装系统侧依赖（Ubuntu / Debian）

```bash
sudo apt update
sudo apt install -y pppoe                     # 提供 /usr/sbin/pppoe（必需）
sudo mkdir -p /etc/sysconfig/network-scripts  # 客户端按 RedHat 老路径写 ifcfg-ppp0
```

`pppoe` 这个包不能省：客户端里的 `ppp/pppoe-connect` 会调用 `/usr/sbin/pppoe`。

---

## 3. 打补丁（一条命令）

把仓库里的 `files/` 目录拷到本机（U 盘、scp、git 都行），然后：

```bash
# 默认前缀 enp（enp4s0 / enp3s0 这类）；先看自己的有线网卡名：
ip -br link | awk '$1 ~ /^(en|eth)/ {print $1}'

bash /path/to/files/patch-client.sh "$CLIENT"                 # 网卡名 enp*
bash /path/to/files/patch-client.sh "$CLIENT" ens             # 网卡名 ens*（VMware 常见）
bash /path/to/files/patch-client.sh "$CLIENT" eth             # 网卡名 eth*（很老的机器）
```

它会做四件事，都是幂等的，可以重复跑：

1. 生成 `DrClientLinux-enp`：把二进制里 `ifconfig | grep "eth"` 的 3 字符前缀换成你的网卡前缀，并把取网卡名的截断字符从空格改成冒号；
2. 改 `ppp/pppoe-start` 和它的模板 `ppp/pppoe-start~` 的监控行（模板也要改，否则下次登录会被还原）；
3. 给 `DrClient/pppoe-status` 加 `ip` 判断（消除"连接超时"误报）；
4. 把 `files/shim/{rpm,ifconfig,pppoe-status}` 复制到 `$(dirname $CLIENT)/shim/`。

如果它报"偏移处不是网卡前缀，版本可能不同"就停下——说明客户端不是这一版，见最后一节。

---

## 4. 首次登录（必须有一次图形界面）

```bash
sudo -E env DRCOM_CLIENT="$CLIENT" bash /path/to/files/drcom-start.sh
```

界面上：

- **网卡选你的有线网卡**（`enp4s0` / `ens33` / `eth0`），别选 WiFi；
- 校区按提示选（大学城选"大学城校区"，龙洞/东风路选"其他校区"）；
- 输校园网账号密码，登录。

这一步不能跳过也不能用命令行替代：`/etc/sysconfig/network-scripts/ifcfg-ppp0`（含 `ETH`、`USER`）和 `/etc/ppp/pap-secrets`（密码）都是客户端登录时才写出来的，仓库里不含凭据。

---

## 5. 验证

```bash
ip -br addr show ppp0          # 有 inet，比如 10.30.x.x peer 10.30.88.1
ip route | head -1             # default dev ppp0
curl --noproxy '*' -m 8 -o /dev/null -w '%{http_code} %{local_ip}\n' https://www.baidu.com   # 200 + ppp0 的地址
```

再做个反向确认，证明真的是隧道在承载：

```bash
curl --noproxy '*' --interface <有线网卡> -m 5 https://www.baidu.com    # 应该超时
```

---

## 6. 可选：交给 systemd，以后不用图形界面

```bash
sudo env DRCOM_CLIENT="$CLIENT" bash /path/to/files/systemd/install.sh
systemctl status drcom-pppoe
```

装完的效果：开机自动拨号，拔插网线/待机恢复/被踢后 15 秒内自动重连。卸载：

```bash
sudo bash /path/to/files/systemd/uninstall.sh
```

注意：这个服务和图形客户端会抢 `ppp0`，要用 GUI（改密码、换校区）先 `sudo systemctl stop drcom-pppoe`。

---

## 7. 排错对照表

| 症状 | 原因 | 处理 |
| --- | --- | --- |
| 弹 `cannot found rp-pppoe rpm` | 启动时跑 `rpm -qa \| grep rp-pppoe`，Ubuntu 没 rpm | 确认启动时 `shim/` 在 `PATH` 最前面；`apt install pppoe` |
| `setreuid: Operation not permitted`、`no right to login` | 主程序启动就要 root | 用 `sudo -E`；改 `drcomauthsvr` 属主没用 |
| 窗口出来但全白 | root 跑 Qt，X11 MIT-SHM 被拒 | `QT_X11_NO_MITSHM=1`（脚本已带） |
| `pppoe-start ... Quitting` | 缺 `/etc/sysconfig/network-scripts` | `sudo mkdir -p` 那个目录 |
| `get network adapter failed`、进度条不走 | 用 `ifconfig \| grep "eth"` 枚举网卡 | 装 `net-tools` 或确认 `shim/ifconfig` 生效；网卡前缀要匹配 |
| 界面一直"连接超时"但 `ppp0` 有 IP | 客户端 `pppoe-status` 找 rpm 时代的 PID 文件 | 用打过补丁的 `pppoe-status` / `shim/pppoe-status` |
| `pppoe-start: Link is attached to ppp0, but ppp0 is down` | 系统版 `pppoe-status` 依赖 `netstat` + 老 PID 文件 | 同上，别用系统版 |
| 托盘显示"?"但能上网 | NetworkManager 拿未认证的网卡做探测 | 纯显示问题，可关 `[connectivity] enabled=false` |
| 关了终端就断网 | 客户端是前台进程，退出时执行 `pppoe-stop` | 用 `drcom-start.sh`（setsid 脱离终端） |
| 日志刷满 `Timeout waiting for PADO packets` / `LCP: timeout` | 同一块网卡上有第二个拨号器（常见是 NM 里手动建过的 `pppoe` 类型连接，`autoconnect=yes`） | `nmcli -t -f NAME,TYPE,DEVICE connection show \| awk -F: '$2=="pppoe"'`，把多余那条 `connection.autoconnect` 设 `no` |
| 一切拨号都失败、`ip -br addr` 里网卡没地址 | 网线物理层没通 | `cat /sys/class/net/enp*/carrier`：`0` 就是线/口的问题，换线换口，别调软件 |
| 拔掉网线后 WiFi 有 IP、能 ping 通，但网页打不开 | `ppp0` 默认路由 metric 0 仍在，pppd 要 60 秒才发现链路已死，期间所有流量黑洞 | 等 60 秒，或把 `LCP_INTERVAL`/`LCP_FAILURE` 调成 5/2，并让 watchdog 盯 `carrier` 撤路由（见 README §6「拔掉网线后 60 秒黑洞」） |

---

## 8. 换版本 / 换校区要改什么

| 变量 | 本仓库的取值 | 怎么重新确认 |
| --- | --- | --- |
| 客户端二进制偏移 | `0x8ca23d`（网卡前缀）、`0x29918`（截断字符） | `strings -t x DrClientLinux \| grep 'ifconfig \\\| grep'`，再 `objdump -d` 找引用处；对不上就重新分析 |
| 依赖包名 | Debian 系 `pppoe` | Fedora/RHEL 系 `rp-pppoe`，其它发行版自行确认 `/usr/sbin/pppoe` 是否存在 |
| 网卡前缀 | `enp` | `ip -br link`，取前 3 个字符传给 `patch-client.sh` |
| 门户地址 | `selfmanager.gdut.edu.cn` | `curl -D- http://<网关IP>/` 看 302 跳哪 |
| 认证方式 | PPPoE（拨完有 `ppp0`） | 没有 `ppp0` 就是别的模式，这套不适用 |

**不适合照搬的情况**：学校改用网页 portal 认证、802.1x（`wpa_supplicant`/`nmcli` 直接填账号）或客户端已经出新版本（新版可能自带 Linux 支持，先在门户上找一圈）。

---

## 9. 两条红线

1. **凭据不进仓库**：`/etc/ppp/pap-secrets`（0520 权限）和 `ifcfg-ppp0` 里的账号是个人凭据，分享这套流程时别把自己的打包发出去。
2. **别改系统网络配置文件的结构**：这套方案只在 `/etc/sysconfig/network-scripts/` 里放客户端自己生成的 `ifcfg-ppp0`，不动 NetworkManager 的配置（除了可选的关联网探测），出问题好回滚。

---

_最后更新：2026-12-02_
