# Linux 折腾记录

> 给自己看的 Ubuntu 折腾笔记。目标不是"复制命令"，而是每次都写清 **现象 → 原因 → 做法 → 坑**。
> 以后遇到新问题，往对应章节下面追加即可。
>
> 网络专题单独成篇：[校园网有线（Dr.COM PPPoE）折腾全记录](./校园网PPPoE全记录.md)

---

## 环境速查

| 项目 | 当前值 |
| --- | --- |
| 系统 | Ubuntu 22.04 LTS |
| 桌面 | GNOME 42.9，X11 会话 |
| 显示器 | DP-0，2560×1600 @ 60Hz，约 16 寸 / 192 PPI |
| 显卡 | AMD A8-7850K APU + NVIDIA GTX 1060 6G |
| 项目根目录 | `~/Workplaces` |

常用检查命令：

```bash
echo $XDG_SESSION_TYPE          # x11 或 wayland
echo $XDG_CURRENT_DESKTOP
gnome-shell --version
xrandr --query                  # 分辨率、刷新率、接口
gsettings get org.gnome.desktop.interface scaling-factor
gsettings get org.gnome.mutter experimental-features
```

---

## 显示与缩放

### 问题：100% 字太小，200% 又太大

**现象**：2560×1600 / 192 PPI 的屏幕，GNOME 显示设置里只有 100% 和 200% 两档，中间没有过渡。

**原因**：这个 PPI 下舒适的逻辑分辨率大概在 150% 左右（等效 1707×1067），但 GNOME 在 X11 下默认只暴露整数倍缩放。分数缩放被藏在实验特性后面。

**做法**（X11）：

```bash
gsettings set org.gnome.mutter experimental-features "['x11-randr-fractional-scaling']"
```

然后 **注销重新登录**（或重启）。再打开 `设置 → 显示 → 缩放`，就会出现 **125% / 150% / 175%**。这台机器建议先试 **150%**。

**验证**：

```bash
gsettings get org.gnome.mutter experimental-features
# 应输出：['x11-randr-fractional-scaling']
```

**撤销**：

```bash
gsettings reset org.gnome.mutter experimental-features
```

**坑 / 注意**：

- X11 分数缩放的原理是"按更高分辨率渲染再缩回目标分辨率"，所以会**轻微发虚**，并且吃 GPU。GTX 1060 扛得住，但老机器要留意。
- 个别老 Qt / 原生 X11 程序可能不跟随缩放，窗口或图标大小不对。
- 不建议为了这个切 Wayland：本机 NVIDIA 专有驱动下，Ubuntu 22.04 的 Wayland  session 容易出问题。
- 如果 Wayland 环境需要分数缩放，命令不同：

  ```bash
  gsettings set org.gnome.mutter experimental-features "['scale-monitor-framebuffer']"
  ```

### 自定义任意缩放比例，例如 135%

**现象**：GNOME 显示设置只给 125% / 150% / 175%，没有 135%。

**原因**：GUI 只暴露几档预设值，但底层 `~/.config/monitors.xml` 里的 `<scale>` 接受任意小数，mutter 按这个值算。

**做法**：

```bash
# 先备份
cp ~/.config/monitors.xml ~/.config/monitors.xml.bak

# 把 DP-0 对应的 <scale> 从 1.25 改成 1.35
# 然后注销重新登录
```

本机已经把 `~/.config/monitors.xml` 中 DP-0 的 scale 改成 **1.35**，并备份为 `~/.config/monitors.xml.bak-20261202`。

**实时生效（不用先注销，验证用）**：

```bash
# GNOME 以 2x 渲染，xrandr 缩进到 2/1.35 ≈ 1.48148，得到有效 135%
xrandr --output DP-0 --mode 2560x1600 --scale 1.48148x1.48148

# 验证
xrandr --verbose | grep -A3 'DP-0 connected'
# Transform 应约为 1.48148，有效缩放 = 2 / 1.48148 = 1.35
```

**坑 / 注意**：

- 改完 `monitors.xml` 后**必须注销重新登录**才会被 GNOME 稳定接管；只改 xrandr 是临时的，重启/插拔显示器会丢。
- 设置 → 显示里的滑块**不会显示 135%**，可能仍显示 100% / 125%，别以为没生效；看 `monitors.xml` 和实际观感。
- 恢复 125%：把 `<scale>` 改回 `1.25`，或还原备份 `cp ~/.config/monitors.xml.bak-20261202 ~/.config/monitors.xml`，然后注销重登。
- 实时回退：`xrandr --output DP-0 --mode 2560x1600 --scale 1.6x1.6`（对应 125%）。

### 只放大文字（不动图标，立刻生效）

如果图标大小能接受、只是字小，可以不用开分数缩放：

```bash
gsettings set org.gnome.desktop.interface text-scaling-factor 1.25
```

常用值 `1.0`～`1.5`，例如 `1.2` / `1.25` / `1.33`。撤销：

```bash
gsettings reset org.gnome.desktop.interface text-scaling-factor
```

### 问题：Flameshot 一点区域截图，整屏抖动 / 闪烁

**现象**：按截图快捷键进 Flameshot 的自定义区域界面时，整个屏幕抖动、闪烁，偶尔黑一下；按 Esc 退出就恢复。只是浮层闪一下还能忍，这个是连显示器输出一起在跳。

**原因**：X11 分数缩放（当前 125%）下，mutter 让 X 的虚拟屏幕变成 **4096×2560**（逻辑 2048×1280 再 ×2），NVIDIA 驱动用 `Transform=1.6` + Bilinear 下采样回物理 **2560×1600**。Flameshot 11.0.0（Qt 5.15）算不准该按哪个尺寸建全屏选区窗口，窗口几何在两种尺寸之间反复摆动，直接把显卡拖进 modeset 循环：

```
Setting mode "DP-0: @2560x1600 {ViewPortIn=2560x1600, ViewPortOut=2560x1600}"
Setting mode "DP-0: @4096x2560 {Transform=1.6, ViewPortIn=4096x2560, ViewPortOut=2560x1600}"
Setting mode "NULL"
```

每切一次屏幕就重新同步一次，肉眼看到的就是"抖"。**这不是软件画面抖动，是显示器在做真模式切换。**

**定位命令**：

```bash
xrandr --current                                  # Screen 0: current 4096 x 2560，但模式只有 2560x1600
cat ~/.config/monitors.xml | grep -E "scale|width|height"
gsettings get org.gnome.mutter experimental-features   # ['x11-randr-fractional-scaling']
grep "NVIDIA(0): Setting mode" ~/.local/share/xorg/Xorg.0.log | tail -20
```

**做法**：让 Flameshot 绕过 Qt 的 DPI 自动缩放，按物理像素处理。建 `~/.local/bin/flameshot-fix.sh`：

```sh
#!/bin/sh
export QT_AUTO_SCREEN_SCALE_FACTOR=0
export QT_SCREEN_SCALE_FACTORS=1
exec /usr/bin/flameshot gui "$@"
```

```bash
chmod +x ~/.local/bin/flameshot-fix.sh

# 快捷键（当前是 Shift+Super+S，custom0）指向脚本
gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command '/home/zuige/.local/bin/flameshot-fix.sh'
```

**验证**（实测有效）：

```bash
L=~/.local/share/xorg/Xorg.0.log
grep -c "NVIDIA(0): Setting mode" "$L"   # 记下基线，比如 47
# 按一次截图快捷键、退出，再数一遍
grep -c "NVIDIA(0): Setting mode" "$L"   # 仍为 47 → 不再 modeset，不抖了
```

改前每点一次会 +2~4，改后为 0。

**坑 / 注意**：

- Flameshot 自己的选区工具栏会按 1:1 显示，图标偏小，属正常副作用，能接受。
- 根因在上游：Flameshot 11 + Qt5 不完整支持分数缩放（issue #564 / #1386），要等 Qt6 版本才可能根治。
- 不想带 workaround 的替代路径：① 缩放回 100%（原生 2560×1600，画面最清晰，但字小）；② 用 GNOME 自带截图 `Shift+PrintScreen` 选区，走 gnome-shell 路径，天生兼容缩放，缺点是没有标注涂鸦。
- **回退**：

  ```bash
  gsettings set org.gnome.settings-daemon.plugins.media-keys.custom-keybinding:/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/ command 'flameshot gui'
  ```

---

## 网络与代理

### 问题：系统代理明明开着，git / curl 还是连不上

**现象**：GNOME 设置里配了手动代理 `127.0.0.1:10808`，浏览器能用，但终端里 `git clone` / `curl` 访问被墙站点直接超时。

**原因**：命令行工具**完全不读** GNOME 的代理设置。`gsettings org.gnome.system.proxy` 只作用于 GTK 系应用。`git` / `curl` / `wget` 只认两样东西——环境变量 `http_proxy` / `https_proxy`，或各自的配置文件（`git config http.proxy`）。所以「系统代理开着但 git 连不上」是正常现象，不是代理坏了。

**先判断代理死活**（别用 `ps | grep v2ray`，AppImage 进程名被截断成 15 字符且不含 v2ray 字样）：

```bash
ss -lntp | grep 10808
curl -sI -m 10 -x socks5h://127.0.0.1:10808 https://www.google.com -o /dev/null -w "%{http_code}\n"
```

**做法：按目标站分工，不要一刀切**（2026-12-03 实测）：

| 目标 | 直连 | 走 10808 |
| --- | --- | --- |
| `github.com` | **0.8s ✅** | 7.2s |
| `gitee.com` | 正常 ✅ | — |
| `google.com` | 000 失败 | **3.2s ✅** |
| `youtube.com` | — | 超时 |

```bash
# 单次走代理，不污染全局配置
curl -x socks5h://127.0.0.1:10808 <url>
git -c http.proxy=http://127.0.0.1:10808 clone <url>

# 查系统代理残留值
gsettings get org.gnome.system.proxy mode
gsettings get org.gnome.system.proxy.http port
```

**坑**：

- 10808 是 **v2rayN AppImage 的混合端口**（HTTP CONNECT 与 SOCKS5 都通），传统 v2rayN 的 10809 已关。两种写法都能用，`socks5h` 能顺带过 DNS 污染，优先用它。
- **别把代理写进全局 git config**。GitHub 直连更快，写了反而全局变慢；需要时用 `-c` 临时挂。
- 代理带宽有限，几十 MB 以上的下载（AppImage、GitHub Release 资产）容易卡在 SSL 阶段。优先国内镜像：`mirrors.ustc.edu.cn`、`mirrors.tuna.tsinghua.edu.cn`。
- **测线路用小目标**。别拿 `git/git.git` 这种几万 refs 的巨型仓库判断连通性——一次网络抖动就会让人误判成「协议被墙」，白白绕远路。
- SSH 与 HTTPS 是两条独立链路：`github.com:22`、`ssh.github.com:443` 均直连可达，SSH 不经代理。密钥配好后 `git clone git@github.com:...` 比 HTTPS 稳。

---

## 待补充

- [x] 网络与代理 → 见上面「网络与代理」章节
- [x] 校园网有线（Dr.COM PPPoE）适配与自动拨号 → 见 [`校园网PPPoE全记录.md`](./校园网PPPoE全记录.md)
- [ ] 软件安装分类：`.deb` 归档到 `~/Downloads/installers`，AppImage / 绿色软件放 `~/Apps`
- [ ] ROS2 / 嵌入式 / Android 环境相关的坑
- [ ] 其他想到就加

---

_最后更新：2026-12-03_
