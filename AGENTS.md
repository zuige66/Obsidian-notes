# AGENTS.md — notes 笔记库协作约定

面向在本库工作的 AI agent 与协作者。本库是 **Obsidian 主库（内容源头）**，同时通过双轨机制与多端设备、Hexo 博客保持同步。

---

## 一、本库是什么

| 项 | 事实 |
| :--- | :--- |
| 角色 | Obsidian vault，笔记原文的唯一源头 |
| 远端 | `git@github.com:zuige66/Obsidian-notes.git`（分支 `main`） |
| 博文出口 | `D:/Workplace/hexo`（Hexo 博客，独立仓库，另一套约定见其 `AGENTS.md`） |
| 附件落盘 | `assets/<笔记文件名>.md/`（见第四节） |

`.gitignore` 只排除三样，不要加别的东西：

```
.obsidian/workspace.json          # 各设备窗口布局不同，进版本库必然冲突
.obsidian/workspace-mobile.json
.workbuddy/                       # 工具产物，不是笔记内容
```

---

## 二、双轨同步架构（事实层，别记错）

两套系统各管一件事，**互不替代**：

- **内容同步**：fast-note-sync 插件 ↔ 自建服务端，负责「多端文件内容实时一致」。
- **版本同步**：obsidian-git 插件 ↔ GitHub，负责「历史快照」，**不是**跨端内容同步。

### 2.1 内容同步链路

| 组件 | 位置 / 值 | 说明 |
| :--- | :--- | :--- |
| 客户端插件 | `.obsidian/plugins/fast-note-sync` | 配置 `api: http://127.0.0.1:9000`，`vault: notes` |
| 服务端 | `D:/Workplace/note-sync/fast-note-sync-service.exe` | 配置 `config/config.yaml`，`http-port: :9000` |
| 数据 | `D:/Workplace/note-sync/storage/`（`vault/`、`database/`、`logs/`） | 服务端侧副本与历史版本（保留 100 版 / 90 天软删） |
| 外网入口 | `https://fns.zuiges.com` → `/webgui` | **2026-12-21 起**：本机 `frpc.exe`（`frpc.toml`）→ 阿里云新加坡 `8.219.255.21:7000` 的 frps（现有 cam_viewer 用的同一个，`remotePort: 18001`，在 `allowPorts 18000-18010` 内）→ 服务器 nginx 443 反代 `172.18.0.1:18001`。公网 DNS：A 记录 `8.219.255.21`、Cloudflare DNS only（橙云已关）。旧 cloudflared 隧道（`cf/config.yml`）已退役，配置保留可回退 |
| 设备 | Win11（本机，跑服务端）、手机、平板、Ubuntu 电脑 | 各端装同款插件并填 apiToken |

**实时同步的前提**：设备上 Obsidian 处于前台/未挂起。插件开了 `mobileBlurPauseEnabled`，移动端切后台会暂停；`autoPauseMinimized: false`，桌面端最小化不暂停。

**同步排除项**（插件 `syncExcludeFolders`）：`.git`、`.workbuddy`、`.obsidian/community-plugins.json`。也就是说 `.workbuddy/` 既不进 git 也不进内容同步 —— **它只存在于当前这台机器**，别把它当共享资料。

### 2.2 启停与自检

```bash
# 启动（幂等：已在跑的组件自动跳过，隐藏窗口，不弹 UAC；现在起 fast-note-sync-service + frpc，旧 cloudflared 段已注释）
wscript "D:/Workplace/note-sync/start-all.vbs"

# 停止（先杀看门狗，否则 60 秒内会被重新拉起；再杀服务端 + frpc + 旧 cloudflared 残留，不动其它隧道）
"D:/Workplace/note-sync/stop-all.cmd"

# 自检顺序
netstat -ano | grep ":9000" | grep LISTENING        # 1. 服务端在听
curl -s -o /dev/null -w "%{http_code}\n" https://fns.zuiges.com/webgui   # 2. 期望 200
```

**自动保活（2026-12-22 起）**：登录启动文件夹 `Startup\FastNoteSync.vbs` → 隐藏启动 `D:/Workplace/note-sync/watchdog.vbs`；看门狗每 60 秒检查一次，缺 `fast-note-sync-service.exe` 或 `frpc.exe` 就自动拉起。旧版启动项只起 `cloudflared`（已退役）导致重启后 frpc 永不启动，已于 2026-12-22 替换。手动重启/停用看门狗：任务管理器结束 `wscript.exe`（命令行含 watchdog.vbs）或用 `stop-all.cmd`。

判读：`301 → /webgui/ → 200` 是正常；**502 表示 nginx 活着但 frp 后端断了**（本机 frpc 进程没起，或服务器 `ss -lntp | grep 18001` 无监听）；`9000` 无监听则服务端根本没跑，先看 `storage/logs/`。外网不通且本地正常时，先 `nslookup fns.zuiges.com` 确认解析是 `8.219.255.21` —— 若变回 `104.21.x.x`（Cloudflare 代理）就是 DNS 被改回去了，国内直连 CF 代理段随时会被阻断，不要再依赖它。

服务器侧入口文件（8.219.255.21，root + `~/.ssh/lrs_general_ed25519`）：nginx 配置 `/root/quant-trading/infra/nginx.conf`（改后需 `docker cp nginx.conf infra-frontend-1:/etc/nginx/conf.d/default.conf` 再 `docker exec infra-frontend-1 nginx -t && nginx -s reload`，注意它是 COPY 进镜像的，不是挂载）；fns 证书续签 `/root/quant-trading/infra/renew_fns_certificate.sh`（cron `47 4,16`）。

### 2.3 版本同步（obsidian-git）的真实参数

`autoBackupAfterFileChange: true`（改文件即提交）、提交信息固定 `vault backup: {{date}}`、`autoPullOnBoot: true`、`autoPullInterval: 0`、`autoPushInterval: 0`（不自动推送）、`syncMethod: merge`、`pullBeforePush: true`。

推论，写进红线：

- 本地提交会自动产生，**推送不会**（仅指 obsidian-git 插件）。但另有一条通道：fast-note-sync 服务端自带 git 同步（`D:/Workplace/note-sync/storage/git_workspace/1/1`，HTTPS 推同一远端，提交信息 `Update from Sync Service`）会在内容同步后自动 commit + push。所以远端出现 `Update from Sync Service` 不代表本地 obsidian-git 推送了，也不代表本地已跟踪该提交 —— 本地 `main` 可能落后，`git fetch && git merge --ff-only origin/main` 前先看 `git log HEAD..origin/main`。
- 跨端内容一致性**只能信 fast-note-sync**；git 侧出现分叉时，先确认文件内容是否已被内容同步收敛，再决定 merge，**不要 `push --force`、不要 `reset --hard`**。
- 同一台机器上两套系统同时写库是既定设计，不要为了「减少冲突」去停掉其中一个。

---

## 三、notes ↔ hexo 双向同步（核心流程）

两边是**两份独立文件**，没有任何自动同步。规则按「探测 → 拉齐 → 改 → 融合 → 验证 → 双提交」执行。

### 3.1 判定：哪些笔记对应博客文章

只靠 frontmatter 会漏。本库现状：22 个 md 里只有一部分带 `title`，而 `英语学习/六级翻译真题精讲.md` 压根没有 frontmatter 却确实是博客源头。所以判定按优先级：

1. **本表 3.2 登记过的对应关系**（权威，命中即认定）。
2. frontmatter 含 `title` 且与某篇博客标题高度一致。
3. 文件名/正文与博客文章高度重合（人工比对确认后补登记）。

没有以上任一特征的，是纯笔记，不进博客，不用管。反向同理：`hexo/source/_posts` 有 25 篇，其中 20 篇没有 notes 源头，属于博客独有，不要反向塞回笔记库。

### 3.2 已知对应表

状态由 3.3 探测得出，**不要手写猜测**。日期：2026-12-07。

| notes（源头） | hexo（`source/_posts/`） | 内容比对 | 状态 |
| :--- | :--- | :--- | :--- |
| `服务器学习/服务器入门完整流程.md` | `server-getting-started.md` | 完全一致 | 已同步 |
| `英语学习/markdown-guide.md` | `markdown-guide.md` | 博客侧 +63 行 | 有差异：博客侧加工（frontmatter 等） |
| `英语学习/六级翻译真题精讲.md` | `2026-11-20-cet6-translation-guide.md` | +87 / −37 | 有差异：需人工融合，下次改动前必须先处理 |
| `课内/校内信息.md` | `2026-12-01-campus-office-guide.md` | +8 / −6 | 有差异：疑似 frontmatter 字段不同 |
| `英语学习/六级作文真题与模板.md` | `cet6-writing-guide.md` | 博客侧只替换前言/下载区/内链，正文逐字一致 | 已同步（纯发布层差异，不回灌） |

新配对确认后必须补进本表；本表是探测脚本的唯一输入。

### 3.3 探测（每次动手前先跑）

```bash
python - <<'PY'
import os, re, hashlib, subprocess, time
A = r'D:/Workplace/notes/AGENTS.md'
N = r'D:/Workplace/notes'
H = r'D:/Workplace/hexo/source/_posts'
rows = []
for line in open(A, encoding='utf-8'):
    cells = re.findall(r'`([^`]+)`', line)
    # 只认 3.2 表：首两个单元格都是 .md 文件
    if line.startswith('|') and len(cells) >= 2 and cells[0].endswith('.md') and cells[1].endswith('.md'):
        rows.append((cells[0], cells[1]))
def md5(p):
    return hashlib.md5(open(p, 'rb').read()).hexdigest()
def mt(p):
    return os.path.getmtime(p)
def fmt(t):
    return time.strftime('%m-%d %H:%M', time.localtime(t))
for n, h in rows:
    pn, ph = os.path.join(N, n), os.path.join(H, h)
    if not (os.path.exists(pn) and os.path.exists(ph)):
        print(f'MISSING  {n} | {h}'); continue
    if md5(pn) == md5(ph):
        print(f'SAME     {n} | {h}'); continue
    stat = subprocess.run(['git', 'diff', '--no-index', '--numstat', pn, ph],
                          capture_output=True, text=True, encoding='utf-8', errors='replace')
    num = stat.stdout.split()[:2]
    newer = 'notes' if mt(pn) > mt(ph) else 'hexo'
    print(f'DIFF     {n} | {h} | +{num[0]} -{num[1]} | mtime较新={newer} (n:{fmt(mt(pn))} h:{fmt(mt(ph))})')
PY
```

**环境坑（2026-12-05 实测，会静默失效，务必记住）**：本机 Bash 会把命令里的 `\s` 改写成 `/s`（MSYS 反斜杠转换），正则因此匹配不到任何东西、输出为空却不报错。应对：

- 正则里**不写 `\s`**，用 `[ \t]` 之类的字符类代替；
- 命令一律用 heredoc `python - <<'PY'`，不要用 `python -c "..."`；
- 稍复杂的脚本**落成 `.py` 文件再跑**（文件内容不受 shell 转义影响）。

上面这段脚本已按此规避，可直接跑。

输出解读：`SAME` 无需处理；`DIFF` 才需要进入 3.4/3.5。`mtime较新` 只是参考信号 —— fast-note-sync 跨端写文件会刷新 mtime，别把它当「谁改的」证据。

### 3.4 改之前先拉齐对面

**这是硬流程**：准备修改表内任一文章前，先跑 3.3。

- 对面 `SAME` → 直接改。
- 对面 `DIFF` 且**只有对面有新增内容**（博客侧加工）→ 先确认加工是否已过时；若 notes 侧这次要改的正是那些段，先把博客侧的新内容并回 notes，再统一改。
- 对面 `DIFF` 且**两边都动过正文** → 进 3.5 融合，不要先改。

### 3.5 冲突融合（两边都改过）

融合 = 保住两边各自有价值的东西，不是二选一：

- **正文内容**以 notes 为准（笔记库是原文）。博客侧对正文的事实纠错、补充段落，回灌 notes。
- **语义型 frontmatter 两端写同一份**（2026-12-07 修订）：`title` / `date` / `updated` / `description` / `tags` / `categories` 六项在两边保持一致——Obsidian 的「笔记属性」面板就是读这份 FM，两端不同会让面板显示成另一套。已有先例：`服务器入门完整流程`、`六级作文真题与模板`、`markdown-guide`、`六级翻译真题精讲`、`校内信息`（五组全部对齐）。
- **字段顺序固定**（2026-12-07）：`title` → `date` → `updated`（可选）→ `description` → `tags` → `categories` → hexo 侧再追加 `toc`。顺序不一致会让 `git diff --no-index` 每次误报差异，别随手改序。
- **主题开关与路径类字段只留 hexo，不回灌**：`toc` / `mathjax` / `permalink` 等，回笔记库只是噪音。
- **其余发布层元素只留 hexo，不回灌**：`/img/` 绝对路径、下载包引用、站内链接、为博客定的「去第二人称」文风。
- **Astro 风格 FM 已清理（2026-12-07）**：`课内/校内信息.md` 原带 `pubDate`/`draft`/`image`/`slugId`/`category`/`pinTop`，来源是 `D:/Workplace/astro`（该目录已不存在，仅剩 `hexo/sync-codex-post-to-astro.ps1` 引用）。已按用户决定统一为 Hexo 风格语义 FM。**若将来重建 Astro 站，需重新补这些字段。**
- **同一段落两边写法不同且判断不了哪个是最终版** → 停下来问 zuige，附上两边原文片段。禁止「谁新用谁」这种粗暴覆盖。
- 融合完成后，把结论（哪段取哪边、为什么）写进 `.workbuddy/memory/<当日>.md`。

### 3.6 图片与附件

notes 侧是相对路径 `assets/<笔记名>/xxx.png`，hexo 一律用绝对路径 `/img/<主题>/xxx.png`。同步必须搬图并改链接，否则线上直接裂图：

1. 建 `D:/Workplace/hexo/source/img/<slug>/`，把该笔记 `assets/` 下的图片拷进去（目录名用文章语义名，如 `diy-portable-monitor`、`hyper-melolock`）。
2. 正文里 `assets/<笔记名>/x.png` → `/img/<slug>/x.png`。
3. `source/_posts` 里不要留相对路径。

### 3.7 验证与提交

```bash
cd "D:/Workplace/hexo" && rm -f db.json && npx hexo generate
```

改过 frontmatter 或正文就必须**全量**生成（Hexo 只按源文件 hash 判重，主题/配置变更增量不生效）。不要用 `hexo clean`（会删 `public/`，易触沙箱批量删除阈值）。

然后**两个仓库各自提交**：

```bash
cd "D:/Workplace/notes" && git add -A && git commit -m "notes: <改了什么>"
cd "D:/Workplace/hexo"  && git add -A && git commit -m "post: <改了什么>" && git push origin main
```

博客推送后由 GitHub Actions 生成 `gh-pages`，**不要在本地跑 `hexo generate -d`**，会与 Actions 互相覆盖。

### 3.8 「自动同步」的边界

改到表内文章时，agent 默认动作是**自动推进另一边**，不必每次问；但下列情况必须停下：

- 3.5 的不可判冲突；
- 需要删除博客侧独有素材（图片、下载包、评论配置）才能「对齐」；
- 涉及改文章标题/URL slug（会影响线上链接与搜索收录）。

---

## 四、附件规范（custom-attachment-location 实参）

| 配置 | 值 | 后果 |
| :--- | :--- | :--- |
| `attachmentFolderPath` | `./assets/{{noteFileName}}` | 附件进 `assets/<笔记名>.md/`，**目录名带 `.md` 后缀** |
| `markdownUrlFormat` | `assets/{{noteFileName}}/{{generatedAttachmentFileName}}` | 正文写相对路径 |
| `generatedAttachmentFileName` | `file-{{date:YYYYMMDDHHmmssSSS}}` | 粘贴图自动命名为 `file-20261202175326487.png`，不含语义 |
| `attachmentRenameMode` | `All` | 附件一律按规则改名，保留原始文件名会失效 |

固定规则：

- 新增笔记的附件**只放 `assets/<笔记名>.md/`**，不要在库根目录留散图（现存 `file-20261202174704165.png` 就是早期误留的孤儿，可删）。
- 附件目录**跟随笔记文件名**。改名有坑：`advanced-rename-and-delete-handler` 的 `shouldHandleRenames: false`，**改名不会自动迁移附件目录**，链接会全断。所以要改名，先把 `assets/<旧名>.md/` 手动改成新名，再改笔记名。
- 分享用/体积大的二进制（PDF、ZIP）不要塞 `assets/`：会同时被 fast-note-sync 同步到所有设备，并进 git 历史。这类文件放博客的 `source/downloads/` 或网盘。

---

## 五、红线

1. **不动 `.obsidian/`**：`app.json`、`appearance.json`、`workspace*.json`、插件 `data.json` 一律不手改、不提交改动。插件 `data.json` 里有 `apiToken`，**绝不能出现在提交或文档里**。`data.json` 自 2026-12-21 起已加入 `.gitignore` 并从索引移除（`git rm --cached`，本地文件保留）；若发现它又回到跟踪列表（如服务端 git workspace 没拉到新 .gitignore），重新 `git rm --cached` 即可。
2. **不改写笔记原文**（frontmatter 除外）。要润色文风只在博客侧做；笔记库保留原始记录。
3. **不要仅凭文件名相似就认定同源**，以内容比对为准。
4. **不要把无 frontmatter 的笔记当博文发布**（除非本表已登记）。
5. **同一篇文章不许两仓各改一半只提交一边**。
6. **git 侧禁止 `push --force` / `reset --hard`**；多端分叉先确认内容已由 fast-note-sync 收敛。
7. **`.workbuddy/` 不进 git、不进内容同步**，属本机产物；要跨端共享的结论写进笔记正文或本文件。
8. **`D:/Workplace/note-sync/` 不是 git 仓库**，里面 `cf/*.json` 与 `frpc.toml` 的 token 是密钥，别复制、别外传、别提交。

---

## 六、故障排查

| 现象 | 先查 | 结论方向 |
| :--- | :--- | :--- |
| 某端改了，另一端没动 | 该端 Obsidian 是否前台、插件是否 `syncEnabled` | 移动端切后台会暂停 |
| 插件报连不上 | `netstat -ano \| grep :9000` | 服务端没起 → 跑 `start-all.vbs` |
| 外网 `fns.zuiges.com` 502 | 本机 `frpc.exe` 进程、服务器 `ss -lntp \| grep 18001` | nginx 在、frp 链路断（跑 `start-all.vbs`） |
| 外网打不开且本地正常 | `nslookup fns.zuiges.com` 是否 `8.219.255.21`；本机 frpc / 服务器 nginx | DNS 变回 CF 代理 IP，或 frpc 没起，或 nginx 配置丢 |
| 同步后出现重复文件 | 检查是否某端离线改了同一篇 | 服务端 `storage/database` 有历史版本可取回 |
| 博客文章图裂 | `source/img/<slug>/` 是否存在、路径是否 `/img/...` | 3.6 没执行 |

---

## 七、改完必做

任何对本库的实质改动（新增/修改笔记、动同步配置、改本文件），收尾时都要：

1. 追加 `.workbuddy/memory/YYYY-MM-DD.md`（只记有长期价值的东西：改动点、踩坑、结论）。
2. 若涉及博客同步，按 3.7 双仓提交，并在 hexo 侧同日日志留结论。
3. 若本文件的规则被改，同步更新 `D:/Workplace/hexo/AGENTS.md` 第三节的指向，避免两份文档口径打架。
