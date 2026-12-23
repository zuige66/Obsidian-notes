---
title: Minecraft 1.20.1 模组清单与快捷键手册
date: 2026-12-09
tags: [游戏, Minecraft, 模组]
---

# Minecraft 1.20.1 模组清单与快捷键手册

> 本笔记对应当前 PrismLauncher 实例 `1.20.1 Fabric`（**40 个 mod**：首批 31 个 + 2026-12 新增 9 个）。所有键位以**游戏内「选项 → 控制 → 按键绑定」实际显示为准**，mod 键位尤其容易被整合包/版本改动。

## 一、实例概览

| 项 | 值 |
| :--- | :--- |
| 实例路径 | `~/Workplaces/minecraft/instance/1.20.1 Fabric/`（2026-12-21 从 `~/.local/share/PrismLauncher/instances/` 迁入） |
| 游戏版本 | Minecraft **1.20.1** |
| 加载器 | Fabric Loader **0.20.1** |
| Java | Microsoft OpenJDK **17.0.15** |
| 内存分配 | 最低 512 MB / 最大 **3072 MB** |
| 光影 | Iris 1.7.6，`shaderpacks/` 现有 6 个：Complementary Reimagined / Unbound r5.10.1、MakeUp-UltraFast 9.6b（当前启用）、Potato 1.0d、VanillaPlus 3.3、DrDestens 2.1.5（详见第八章） |
| 存档 | `新的世界`（已开作弊，`/player`、`/tick` 等命令可用） |
| 游戏时长 | 约 56 分钟（3358 秒） |
| 材质包 | 无 |

一句话概括这套配置的定位：**Fabric 轻量性能优化 + masa 系生电/投影工具链 + Xaero 地图 + 少量 QoL**。典型「单人建机器 / 服务器盖大工程」的配置。

---

## 二、首批 31 个 mod 是什么（括号内为中文名）

> 括号里是**中文社区名**（MC百科 / 作者自带译名 / 通用简称）。搜资料、搜下载时用**英文 ID 更准**，中文名主要用来认界面和跟人交流。

### 2.1 前置与基础（删了就崩）

| Mod（中文名） | 作用 |
| :--- | :--- |
| `fabric-api` 0.92.13（Fabric API，Fabric 基础接口） | 几乎所有 Fabric mod 的公共 API，必备 |
| `cloth-config` 11.1.136（布匹配置库 / Cloth Config） | 配置界面库（部分 mod 的设置界面依赖它） |
| `fabric-language-kotlin` 1.14.4（Fabric Kotlin 语言支持） | Kotlin 运行库，某些 mod 用 Kotlin 写 |
| `malilib` 0.16.3（MaliLib，玛莉） | **masa 系的总配置库**，Litematica / MiniHUD / Tweakeroo / Item Scroller 的界面和热键系统都靠它 |
| `libIPN` 4.0.2（libIPN） | Inventory Profiles Next 的库 |
| `modmenu` 7.2.2（模组菜单 / Mod Menu） | 模组列表界面，进各 mod 设置的入口 |

### 2.2 性能优化（对 A8-7850K + GTX 1060 很关键）

| Mod（中文名） | 作用 | 备注 |
| :--- | :--- | :--- |
| `sodium` 0.5.13（**钠**） | 渲染重写，帧数提升最大的一项 | 与 OptiFine 不兼容，这里走 Sodium 路线 |
| `iris` 1.7.6（**鸢尾花** / Iris 光影加载器） | 光影加载器（Sodium 版 OptiFine 光影） | 两个 Complementary 就靠它 |
| `indium` 1.0.36（**铟**） | 让 Sodium 支持 Fabric Rendering API | 有些 mod 的方块/模型在 Sodium 下会花，靠它兜底 |
| `lithium` 0.11.4（**锂**） | 服务端/客户端逻辑优化（AI、寻路、流体） | 纯提升 tick 性能 |
| `krypton` 0.2.3（**氪**） | 网络层优化 | 多人时降低延迟抖动 |
| `ferritecore` 6.0.1（**铁氧体核心**） | 内存占用优化 | **3 GB 内存必备**，能省 20–30% 堆内存 |
| `moreculling` 0.24.6（**更多剔除**） | 更激进的方块面剔除 | 大建筑场景收益明显 |

### 2.3 生电 / 投影工具链（这套配置的核心）

| Mod（中文名） | 作用 | 关键点 |
| :--- | :--- | :--- |
| `litematica` 0.15.4（**投影**） | **投影**：选区保存结构、加载投影照着盖、材料清单、分层渲染 | 工具物品默认是**木棍** |
| `litematica-printer` 3.2.1（**投影打印机**） | 自动建造投影（sakura-ryoko 的 printer 分支） | 按一下键自动往投影位置放方块，**服务器慎用** |
| `minihud` 0.27.1（**迷你 HUD**） | HUD 信息：坐标、生物群系、光照、**区块边界**、刷怪球、结构边框 | 比 F3 好看且常驻 |
| `tweakeroo` 0.17.1（**微调** / 微调器） | 一堆小功能：**freeCam（灵魂出窍）**、灵活放置、周期点击、伽马覆盖、物品栏预览 | 生电党的万能瑞士军刀 |
| `tweakermore` 3.33.2（**更多微调**） | Tweakeroo 的补充包（sakura 系），补 masa 没做的小功能 | 设置项很杂，按需开 |
| `syncmatica` 0.3.11（**投影共享**） | 多人**共享投影**（服务端也要装） | 团队盖机器用 |
| `servux` 0.1.0（Servux，服务端辅助） | masa 的**服务端**辅助 mod（给 Litematica 提供结构/实体数据同步） | ⚠️ 它该装在**服务器**的 mods 里，放客户端基本不起作用 |
| `itemscroller` 0.20.0（**物品滚轮** / Item Scroller） | 滚轮批量移动物品、拖拽分配、村民交易一键补货 | 无快捷键，靠鼠标 |
| `accurate-block-placement` 1.2.1（**精准方块放置**） | 让放置的方块朝向/状态跟着你的视线走（靠墙放楼梯、原木不歪） | 配合 printer / 手动照着投影放时非常有用 |
| `carpet` 1.4.112（**地毯**） | 生电神器：`/player` 假人、`/tick warp`、各种规则开关 | 单人需开作弊；服务器需装同名服务端 mod |
| `carpet-extra` 1.4.115（**地毯扩展**） | Carpet 扩展规则 | 同上 |

### 2.4 信息与 QoL

| Mod（中文名） | 作用 |
| :--- | :--- |
| `xaerominimap` 26.6.0（**Xaero 的小地图**） | 小地图（可开实体雷达：玩家/怪/掉落物） |
| `xaeroworldmap` 1.47.0（**Xaero 的世界地图**） | 全屏世界地图，随探索自动点亮 |
| `jade` 11.13.3（**玉**） | 准星对准方块/实体时顶部显示信息（方块名、容器内容、刷怪笼、作物生长等） |
| `appleskin` 2.5.2（**苹果皮**） | 显示饥饿值/饱和度/生命恢复细节，吃得值不值一眼看出 |
| `shulkerboxtooltip` 4.0.4（**潜影盒提示**） | 鼠标悬停潜影盒直接预览内容，不用摆出来 |
| `inventory-profiles-next` 1.10.20（**一键整理** / 背包配置 IPN） | 一键整理背包/箱子（默认 **R**），还有村民交易锁定、自动补货 |
| `gamma-utils` 1.7.16（**伽马工具**） | 调伽马实现「全亮」/夜视（当前 `defaultGamma=100`，切换值 `1500`，夜视未开） |

---

## 三、快捷键

### 3.1 原版基础（本实例实际绑定，没改过）

| 键 | 功能 | 键 | 功能 |
| :--- | :--- | :--- | :--- |
| W A S D | 移动 | 空格 | 跳跃（水中上浮） |
| 左 Shift | 潜行（防掉边） | 左 Ctrl | 疾跑 |
| E | 背包 | Q | 丢弃 |
| F | 副手交换 | 1–9 | 快捷栏 |
| 鼠标中键 | 选取方块（创造模式复制方块） | T | 聊天 |
| `/` | 命令 | Tab | 玩家列表 |
| C | 保存快捷栏 | X | 载入快捷栏 |
| L | 进度 | P | 社交界面 |
| F1 | 隐藏 HUD（截图用） | F2 | 截图 |
| F5 | 切换视角（第一/第三/背后） | F11 | 全屏 |

### 3.2 F3 调试屏（重点，也是最常被问的）

**F3 本身显示什么**（1.20.1 布局）：

- 左上角：`Minecraft 1.20.1` + 加载器信息、**精确坐标 XYZ**、方块坐标、**所在区块的区块内偏移 + 区块编号**、朝向 Facing（含「朝正北/南」和 yaw/pitch 数值）
- 左侧中段：维度、生物群系、**光照（Sky / Block，看刷怪就靠它）**、局部难度、游戏时间/天数
- 右侧：FPS、各阶段耗时、**已用/最大内存**、显卡与驱动、Java 版本、屏幕分辨率
- 下方：`Targeted Block`（看向的方块：ID、方块状态、NBT）与 `Targeted Entity`（实体 ID、UUID、生命值）

**F3 + 某键**（原版，最实用的部分）：

| 组合 | 作用 | 什么时候用 |
| :--- | :--- | :--- |
| **F3 + G** | **显示区块边界**（16×16 的竖线） | 「看区块」就用它：机器对齐、区块加载、红石跨区块都靠这个 |
| F3 + A | 重新加载全部区块 | 投影粘贴后画面没刷新、方块残影 |
| F3 + B | 显示实体碰撞箱 + 视线 | 调试实体、看打印机瞄准的实体 |
| F3 + H | 高级提示框（显示耐久、NBT、方块状态全名） | **照着投影调方块状态**时必开 |
| F3 + I | 把看向的方块/实体数据复制到剪贴板 | 拿方块状态、给投影改属性 |
| F3 + N | 创造 ↔ 旁观者模式切换（单人/有权限时） | 穿墙看机器内部 |
| F3 + T | 重新加载资源包/材质 | 加材质包、装光影后 |
| F3 + Q | **列出所有 F3 组合键**（帮助页） | 记不住就按这个 |
| F3 + F4 | 游戏模式切换菜单（按住 F3 再按 F4 循环） | 生存/创造/旁观快切 |
| F3 + F | 降低渲染距离 | 卡的时候应急 |
| F3 + C | 复制坐标（按住 10 秒会崩游戏，别长按） | 发坐标给人 |

> 记法：**G = grid（网格/区块）**，区块边界就是 F3+G，不是 Ctrl+G 也不是 F9。

### 3.3 小地图 Xaero（默认键位）

| 键 | 作用 |
| :--- | :--- |
| **Y** | 打开小地图设置（雷达、大小、位置、亮度显示都在这里） |
| **M** | 打开全屏世界地图（Xaero's World Map） |
| **B** | 在当前位置新建航点 |
| **U** | 航点列表管理（改名、改色、删除、传送） |

另外：**右键点小地图**可直接弹出缩放/显示开关；死亡点会自动记录成航点。

> ⚠️ M 同时是 Litematica 主菜单的老默认键，如果按 M 弹出的是投影菜单，去「按键绑定」里把其中一个改掉（推荐改 Xaero 世界地图）。

### 3.4 Litematica 投影（masa 系）

**先搞清楚一件事**：malilib 系 mod（Litematica / MiniHUD / Tweakeroo / Item Scroller / Tweakermore）的热键**默认大量留空**，新版本尤其如此。按键没反应不是你操作错了，是**压根没绑**。

绑定步骤：`选项 → 控制 → 按键绑定` → 搜索框输入 `litematica` / `minihud` / `tweakeroo` → 找到 `Open GUI`（打开设置菜单）→ 点一下再按键。

`Open GUI` 绑好后，界面上会显示「按 XXX 打开」。进入菜单后各子页签：Generic（通用）、Info Overlays（HUD 叠加）、Visuals（视觉）、Hotkeys（热键）、Render Layers（渲染层）。

**木棍操作（工具物品默认 = 木棍，这部分是鼠标操作，版本稳定）**：

| 操作 | 效果 |
| :--- | :--- |
| 手持木棍 | 左下角出现模式提示；`Ctrl + 滚轮` **切换模式**（模式1 选区 / 模式2 放置 / 模式5 粘贴 / 模式8 删除） |
| 左键 / 右键点方块 | 设置选区的两个角点（`Shift + 点击` = 把点嵌进方块内部而不是贴在表面） |
| 鼠标中键 | 选择元素（锚点 / 子区域框） | 
| `Alt + 滚轮` | 微调/移动选中元素，**方向跟着你的朝向**（朝哪就朝哪推） |
| `Ctrl + S` | 把选区保存成 `.litematic` 文件 |

**建议自己绑的热键**（名称在 `Hotkeys` 页签里搜，键位随你，下面是和现有默认不冲突的一套）：

| 热键名 | 建议键 | 作用 |
| :--- | :--- | :--- |
| `Open GUI` | `L` | 打开 Litematica 主菜单 |
| `Execute Operation` | `O` | **执行当前模式的操作**：模式5 下按它 = 粘贴投影 |
| `Easy Place Toggle` | `U` | 轻松放置：准星对着的方块自动按投影状态摆 |
| `Layer Mode Toggle` | `I` | 分层模式开关（大投影只显示一层） |
| `Layer Next` / `Layer Previous` | `]` / `[` | 切上一层 / 下一层 |
| `Toggle All Rendering` | `,` | 一键隐藏/显示所有投影 |

**标准建机器流程**：选区（木棍 + 角点）→ `Ctrl+S` 存 → 主菜单 `Load Schematics` 载入 → 在 `Schematic Placements` 里调位置/旋转/镜像 → 木棍模式2 把投影摆到目标位置 → 按 `Execute Operation` 粘贴（创造）或照着投影手动摆（生存）。

**分层建造**：投影太大看着眼晕时，开 `Layer Mode`，用 `Layer Next/Previous` 一层层往上盖，配合 `Easy Place` 效率最高。

> ⚠️ **多人服务器粘贴有坑**：单人模式粘贴基本不产生方块更新，机器盖完就能用；多人/服务器粘贴按原版规则触发更新，很多带侦测器的机器一粘就坏，甚至火把、悬挂物成片掉落。服务器盖机器建议纯手动 + `Easy Place`。

### 3.5 Tweakeroo：灵魂出窍（freeCam）

不是装了就有一个键能用，要绑：

1. 打开 Tweakeroo 设置：`Open GUI` 热键，或（很多教程用的）**同时按 `X` + `C`**；都不行就去 Mod Menu 里点 Tweakeroo 的配置按钮。
2. 左侧分类选 `Tweaks`（或 `Generic`），顶部搜索框输入 `freeCam`。
3. 把 `tweakFreeCamera` 的开关打到 **ON**。
4. 点它旁边的热键按钮（`Hotkey`），按下你想用的键（如 `右 Alt`），松开即完成。
5. 回到游戏，按该键进出「灵魂出窍」：**视角脱离身体飞出去，本体原地不动**。

要点与坑：

- 这是**纯客户端**功能，服务器只收到本体的坐标，所以一般看不到你在飞——但别在竞技/严格反作弊服乱用，也别飞出已加载区块（会看到虚空/缺块）。
- 与「WI 变焦（zoom）」类功能可能有渲染冲突，二选一关掉。
- 移动速度在 freeCam 相关参数里调，太快容易触发 `PlayerMovedTooQuickly` 一类警告（部分服）。

**Tweakeroo 里另外几个值得开的 tweak**：

| Tweak | 作用 |
| :--- | :--- |
| `tweakFlexibleBlockPlacement` | 按住 `Ctrl` 放置 = 从点击面偏移一格放，搭墙不用挪身位 |
| `tweakAccurateBlockPlacement` | 放置朝向跟随视线（与 ABP mod 二选一，别同时开） |
| `tweakPeriodicHoldAttack` / `PeriodicHoldUse` | 自动连点（刷怪、插火把），生电常用 |
| `tweakGammaOverride` | 强行拉满伽马，夜里不用点火把（与 gamma-utils 重复，留一个） |
| `tweakInventoryPreview` | 快捷栏叠加显示背包内容 |
| `tweakSneakOverride` | 强制潜行（防止走位掉边） |

### 3.6 其它 mod 的常用操作

| Mod（中文名） | 操作 |
| :--- | :--- |
| **MiniHUD**（迷你 HUD） | 绑 `Open GUI` 后开：坐标+朝向、生物群系、**区块边界常驻线**、光照等级、刷怪球（spawn sphere）、结构边框、TNT 爆炸范围 |
| **Item Scroller**（物品滚轮） | 无快捷键，全鼠标：背包里**滚轮在小格子上滚** = 逐格移入/移出；**Shift+滚轮** = 整堆移动；**按住左键拖过多格** = 平均分配；村民交易界面 `Shift+点击` = 一次补满 |
| **Inventory Profiles Next**（一键整理 IPN） | 背包/箱子界面按 **R** 一键整理；设置里可开「自动补货」「锁定交易」，村民交易刷书很省事 |
| **Jade**（玉） | 看向方块/实体即显示信息；`Shift` 按住看更详细内容（部分插件） |
| **AppleSkin**（苹果皮） | **按住 Shift** 显示饥饿值、饱和度、预计回血量 |
| **Shulker Boxtooltip**（潜影盒提示） | 鼠标**悬停**潜影盒即预览内容，不用放出来 |
| **Gamma Utils**（伽马工具） | 设置里切换 `toggledGamma=1500` 实现全亮；热键在「按键绑定」搜 `Gamma` 自行绑 |
| **Xaero 雷达**（Xaero's Minimap） | 小地图设置里开 `Entity Radar`，显示玩家（白）/敌对（红）/友好（黄）/掉落物。**多人服常被禁，进服前关掉** |

### 3.7 Carpet 命令（本存档已开作弊，可直接用）

```text
/player <名字> spawn            生成假人（挂机、测试机器）
/player <名字> kill             移除假人
/tick warp 1000                 快进 1000 tick（测试计时器、农场）
/tick freeze                    冻结世界（调试红石）
/carpet                          查看/修改所有规则
/log tps                         看服务器 TPS
```

常用规则：`/carpet lagFreeSpawning true`、`/carpet fastRedstoneDust true`、`/carpet commandPlayer true`（服务器上要手动开）。

---

## 四、界面汉化

### 4.1 为什么 masa 系会"一片英文"

masa 的配置项显示名**不是从语言文件直接读的**，而是代码拼键去查翻译（反编译 `IConfigBase` / `FeatureToggle` 确认）：

```java
getTranslatedOrFallback("config.name." + getName().toLowerCase(), getName())
getTranslatedOrFallback("config.comment." + getName().toLowerCase(), getName())
```

所以 `tweakFreeCamera` 的翻译键是 **`config.name.tweakfreecamera`**（全小写）。不知道这个规则，翻出来的键名对不上，改了也不生效 —— 这就是网上很多汉化包对 masa 失灵的根因。

现状盘点：

| Mod | 自带中文 | 配置项名 |
| :--- | :--- | :--- |
| Litematica | ✅ 有 `zh_cn.json`（440 条，界面已中文） | ❌ 英文 |
| MaliLib | ✅ 有 `zh_cn.json` | ❌ 英文 |
| Tweakeroo | ❌ 只有英文 | ❌ 英文（**灵魂出窍看不懂的元凶**） |
| MiniHUD | ❌ 只有英文 | ❌ 英文 |
| ItemScroller | ❌ 只有英文 | ❌ 英文 |

### 4.2 已装的解决方案：一个包覆盖全部

资源包 **`[1.20.1]汉化补充包.zip`**（99 KB，`pack_format 15`，合计 **3055 条**翻译），已放进实例 `resourcepacks/`，`options.txt` 的 `resourcePacks` 里也已启用。

| 来源 | 覆盖的命名空间 | 条目 |
| :--- | :--- | ---: |
| 社区项目 `masa-mods-chinese` 1.20 分支（醉梦巅峰 / 新兵Sinbing），键格式按 4.1 规则转换 | tweakeroo / litematica / minihud / malilib / itemscroller | 503 / 701 / 349 / 99 / 95 |
| Modrinth 资源包「金合欢的 Xaero 地图翻译 v9」 | xaeroworldmap / xaerominimap / xaerolib | 327 / 647 / 46 |
| Modrinth 资源包「钠-汉化包 8.0」 | sodium | 114 |
| **自译**（本工程 `translations/` 目录） | villager_ordinance / accurateblockplacement / expanded_bow_enchanting / owo | 152 / 3 / 3 / 17 |

- Tweakeroo 78 个功能项逐条中文命名 + 60 余条中文说明（灵魂出窍、灵活放置、周期点击等都写清了作用和坑）
- **Villager Ordinance 152 条全部人工翻译**：预览、重刷、自动循环、条件编辑器、村庄交易浏览器、傻子策略都覆盖
- 顺手修了社区源里 **3 处被打坏的占位符**（`%d` 被截成 `%`、`(%s)` 丢失、Tweakeroo 标题里的版本号被替换成译者署名），否则界面会显示残缺
- 没覆盖到的条目会回落显示英文原名，不影响功能；已校验 3055 条中**占位符不一致 0 条**

构建源码与重建脚本在 `~/Workplaces/minecraft/masa-l10n/`：`build.py` 一键重建，`translations/<命名空间>/zh_cn.json` 放自译文本，mod 升级后重跑即可。

### 4.3 全量中文状态（40 个 jar）

| 情况 | 模组 |
| :--- | :--- |
| **自带中文**（不用管） | JEI（656）/ Zoomify（122）/ Jade（282）/ Gamma Utils / IPN（519）/ AppleSkin / Cloth Config / ModMenu（154）/ MoreCulling / ShulkerBoxTooltip / Syncmatica / Tweakermore（736）/ Iris / MezzConfig / YACL / Xaero 小地图（646）/ Carpet 与 Carpet Extra / libIPN / Litematica / MaliLib / NoExpensive / IMBlocker |
| **靠资源包补齐** | Tweakeroo、MiniHUD、ItemScroller、Xaero 世界地图、xaerolib、Sodium、Villager Ordinance、Accurate Block Placement、Expanded Bow Enchanting、owo-lib |
| **仍是纯英文** | **无** |

### 4.4 验证与回退

进游戏 → 打开村民交易界面看按钮是否中文、按热键开 Tweakeroo 界面看功能列表、`F3` 之外的 Sodium「视频设置」看页签。若仍是英文，去「选项 → 资源包」确认汉化包在**右侧已启用**列表里，且语言是简体中文。

回退：删除 `resourcepacks/[1.20.1]汉化补充包.zip`，并从 `options.txt` 的 `resourcePacks` 数组里去掉 `"file/[1.20.1]汉化补充包.zip"`。不改动任何 mod 本体，风险为零。

---

## 五、2026-12 新增模组（31 → 40 个 jar）

这一批是"生存 QoL"补强，装前已备份 `mods-backup-20261210.tar.gz`（初版，29 MB）与 `mods-backup-20261210b.tar.gz`（换模组前，38 MB）。

| 模组（中文名） | 版本 | 作用 | 操作 |
| :--- | :--- | :--- | :--- |
| **Villager Ordinance**（**村民条例**） | 1.0.1 | 一个 mod 同时做两件事：**预览 1–5 级未解锁交易** + **手动/自动重刷交易且不丢职业**（152 条界面文本已汉化） | 交易界面新增按钮；按键绑定里有 `村民条例` 分类 |
| **JEI**（**物品管理器**） | 15.75.0.244 | 物品栏右侧显示全部物品，查配方/用途 | `R` 看怎么做、`U` 看能干什么、左下角搜索框 |
| ├ MezzConfig（配置库前置） | 0.7.3 | JEI 15.75+ 的新前置（老版不需要） | — |
| **Zoomify**（**缩放**） | 2.15.2 | 望远镜式变焦，光影下也能用 | 按住 **C**，滚轮调倍率 |
| ├ YACL（又一个配置库） | 3.6.6 | Zoomify 的配置库前置 | — |
| **IMBlocker**（**输入法屏蔽**） | 1.0.24 | 不输入文字时自动关输入法，WASD 不再被 fcitx 吃掉 | 无键位，全自动 |
| **NoExpensive**（**不昂贵**） | 1.9.0 | 移除铁砧"过于昂贵"，顺带放开附魔互斥 | `/noexpensive maxLevel` 等命令 |
| **Expanded Bow Enchanting**（**弓附魔扩展**） | 1.0.0 | 弓能上抢夺，无限 + 经验修补可共存 | 无键位 |
| └ owo-lib（owo 库） | 0.11.2 | 它的前置 | — |

### 5.1 已换掉的：Trade Peek + Trade Cycling 会互相打架

| 被换掉 | 原因 |
| :--- | :--- |
| **Trade Peek**（**交易窥视**）2.0.0 | 它把 1–5 级交易**直接塞进原版交易表**，并用存档标记 `TradePeekAllGenerated` **永久拦截**原版重新生成（`if (allGenerated) ci.cancel()`）。任何"职业变化"之后，原版再也无法重建交易表 → 界面空白；职业被重置为无业后，原版村民无业时本来就不给开交易界面 → 右键点不开 |
| **Trade Cycling**（**交易循环**）1.0.18 | 它的"循环交易"实现就是**重置职业 + 清空交易表**，正好踩中上面那条永久拦截 |

两个 jar 已挪到 `~/Workplaces/minecraft/mods-optional/`，**不要一起放回 mods**。

### 5.2 Villager Ordinance 使用要点

- 预览走**独立缓存**（`LockedTradeCache` / `PersistentPreviewStore`），不污染原版交易表、也不拦截原版生成 → 和"刷新"天生兼容，这就是换它的理由。
- **控制面板默认是收起的**：交易界面里只会看到一个小按钮 `VO`（源码里 `Component.literal("VO")` 写死，不是翻译缺失），点它才展开面板。这件事 2026-12-10 踩过一次——以为没刷新，其实按钮藏在 VO 里。
- 面板展开后依次是：`刷新`（Refresh）、`重刷`（Reroll）、`开始/停止循环`（Cycle）、`浏览`（Brw）、`Cfg`（设置）、`Inv`（看村民背包）、`Pick`、`移除职业`（detrain）、`X`（收起）。
- **GUI 缩放太大会把面板挤成折叠条**：面板固定 244 px 宽，原版交易窗 276 px，两者并排需要 520 逻辑像素。缩放 5 时窗口只有 256×160 逻辑像素，装不下 → 面板被压到窗口下方，按钮全收进 `VO`。把「界面尺寸」调回 **3（或 2）**，面板就恢复正常显示在右侧。
- 重刷交易：手动单次 / 自动循环（`Max Rerolls = 0` 即无限），可设重刷间隔、时长上限，能"刷到出现指定交易为止"。
- 关键开关都在设置界面：`Show Locked Trade Previews`（预览）、`Allow Auto Cycle`（自动刷）、`Allow Rerolls After Trading`（交易过还能不能刷）。
- **`Allow Rerolls After Trading` 默认 false**（`config/villager_ordinance-server.toml` 的 `trade_behavior.allow_rerolls_after_trading`），意思是**已经交易过的村民不能刷**；新手、没交易过的照常能刷。要放开就把这项改成 `true`（文件支持热重载）。
- 还有 `Nitwit Policy`（傻子政策）：可把已有傻子转成无业、阻止新傻子生成，不影响正常村民。
- **界面已汉化**（mod 本体 152 条 lang 键全英文，靠第四章的 `[1.20.1]汉化补充包.zip` 全部译成中文，占位符已校验）。

### 5.3 事故复盘：被刷坏的那个村民

现象：点两次刷新 → 交易界面变空白 → 之后右键村民点不开交易界面。

- **不是傻子**。傻子（nitwit）是生成时随机定的绿袍村民、职业永久锁死，任何 mod 都不会把村民变成傻子。这里是"职业被重置为无业 + 交易表被清空 + 原版重建被拦截"。
- 修复顺序（重启游戏、换完 mod 之后做）：① 用 Ordinance 的职业控制把职业设回去；② 或把工作站拆掉重新放回，让它自己认领；③ 实在不行 `/kill @e[type=villager,limit=1,sort=nearest,distance=..5]` 换新的。
- 存档改动前快照：`~/Workplaces/minecraft/world-backups/新的世界-20261210-1150/`（44 MB）。

### 5.4 键位冲突备忘

- Zoomify 的 **C** 和 Modern UI 的默认变焦键相同——以后装 MUI 必须改一个。
- Xaero 世界地图的 **M** 与 Litematica 默认 **M** 冲突（老问题，仍需改一个）。

---

## 六、几个值得注意的点

1. **内存偏紧**：40 个 mod + Sodium/Iris + Complementary 光影，只给 3 GB。实测大建筑或加载投影时容易 GC 卡顿，建议在 Prism 实例设置里调到 **4096–6144 MB**（A10-7850K 平台、物理内存只有 7.7 G，别超过 6 G，否则整机换页反而更卡）。**已实测排查详见 8.5。**
2. **`servux` 装错位置了**：它是**服务端** mod（给 Litematica 同步结构数据用），放客户端 mods 目录基本不生效。单人存档无所谓，连服务器时会话需要服务器装；本机不需要就删掉，少一个加载项。
3. **~~缺两个最常见的补丁~~（2026-12-10 已补）**：JEI 与 Zoomify 已装，见第五章。
4. **`litematica-printer` 的合规风险**：自动放方块在多数公开服务器算作弊，封号案例不少。只在自己服/单人用。
5. **`options.txt` 里没有 mod 键位**：文件时间戳早于 mod 安装，说明**游戏还没正常退出过一次**（或启动后崩溃），所以 mod 的默认键位没被写入。第一次进游戏后正常退出一次，键位表就完整了；也正因如此，本笔记里 masa 系的键位只写「推荐」，实际以你绑的为准。

---

## 七、参考资料

- Litematica 官方 wiki：<https://github.com/maruohon/litematica/wiki>
- Tweakeroo 功能列表：<https://github.com/maruohon/tweakeroo/wiki>
- MiniHUD 功能列表：<https://github.com/maruohon/minihud/wiki>
- Xaero's Minimap / World Map（CurseForge / Modrinth）
- Carpet 规则说明：`/carpet` 命令自带列表，或 <https://github.com/gnembon/fabric-carpet/wiki>

---

## 八、低配光影与帧率（2026-12-10 实测排查）

### 8.1 现象与定性

Complementary Reimagined / Unbound r5.10.1 只有 ~20 FPS。先排除「光影包选错」这个方向：

| 检查项 | 实测结果 | 结论 |
| :--- | :--- | :--- |
| 显卡 | 日志 `OpenGL Renderer: NVIDIA GeForce GTX 1060 6GB`，驱动 550.107.02 | **跑的是独显，没掉到核显**，显卡不是瓶颈 |
| CPU | AMD **A10-7850K**，4 核 4 线程（2014 年 APU） | **主嫌疑**：4 核对 1.20.1 + 40 个 mod，阴影/区块更新都是 CPU 侧开销 |
| 内存 | 物理 7.7 GB，**已用 6.0 GB**，可用仅 1.3 GB，swap 已吃 **696 MB** | **次嫌疑**：只有 3 GB 给 MC，且系统本身在换页 |
| 游戏设置 | 渲染距离 12、图形 Fancy、实体距离 1.0、垂直同步开 | 都有下调空间 |
| Iris 配置 | `maxShadowRenderDistance=32`（等于按渲染距离 12 全开阴影） | 阴影分辨率与距离都偏高 |

> 一句话：这 20 帧**不是换个光影包就能翻倍**的事。1060 跑光影没问题，撑不住的是 4 核 CPU 和 3 GB 堆内存。换低配包能拿到的是「明显可玩」，不会是 60 帧。

### 8.2 已装的四款低配光影（Modrinth，均已校验 zip 完整）

| 光影包 | 版本 / 体积 | 特点 |
| :--- | :--- | :--- |
| **MakeUp - Ultra Fast** | 9.6b / 397 KB | 主打「画质/性能比」，配置项极细，默认就带阴影但可整档关掉。**当前已设为默认启用** |
| **Potato Shaders** | 1.0d / 383 KB | 名字即定位，极轻，风格接近原版微调，几乎不碰阴影 |
| **Vanilla Plus Shader** | 3.3 / 434 KB | 现代一点的观感，负载中等偏轻，适合想要「不像原版但也不花」 |
| **DrDestens Shaders** | 2.1.5 / 156 KB | **无阴影**路线（shadowless），靠 SSAO 撑立体感，CPU 压力最小，体积也最小 |

原来的两个 Complementary 仍在 `shaderpacks/` 里，随时可切回去对比。

### 8.3 不用下载也能提速：Complementary 自带 Potato 档

Complementary Reimagined 源码里 `DETAIL_QUALITY == 0` 的注释就是 **Potato**。游戏内 `选项 → 视频设置 → 光影包设置` 里把 `Detail Quality` 拉到 **Potato**，再关掉：

- `Volumetric Clouds`（体积云，最贵的一项）
- `Shadow Quality` 降到最低、`Shadow Distance` 调近
- `SSAO` / `Bloom` 关闭
- `Water Reflections` 关闭

同一套光影能从 20 帧提到 30+ 是常见结果，比换包更省事。

### 8.4 已经替你改掉的两项

`config/iris.properties`：

```properties
maxShadowRenderDistance=8    # 原 32，阴影只画 8 格内的
shaderPack=MakeUp-UltraFast-9.6b.zip
enableShaders=true
```

游戏内按 **K** 可随时开关光影（Iris 默认「Toggle Shaders」），不用退出。

### 8.5 剩下的三件事，收益从大到小

1. **内存提到 4096**（Prism 实例设置里改 `MaxMemAlloc`）。系统已用 6 GB、swap 吃掉 696 MB，3 GB 堆会让 GC 频繁停顿。**别一次拉到 6 GB**——物理内存只有 7.7 GB，反而更容易整机换页。
2. **渲染距离 12 → 8**，实体距离 1.0 → 0.7。CPU 侧每帧要处理的区块与实体直接减半。
3. **关垂直同步**（`enableVsync:false`）。20 帧时 vsync 只会把帧时间量化得更死，关掉手感更跟手；有撕裂但不影响建造。

### 8.6 回退

把 `iris.properties` 里的 `shaderPack` 改回 `ComplementaryReimagined_r5.10.1.zip`、`maxShadowRenderDistance=32` 即可；低配包不想要就直接从 `shaderpacks/` 删掉，不动任何存档。

---

## 九、附录：模组中英名速查

看 `logs/latest.log`、崩溃报告时只会出现英文 ID，对照这张表认人。

| 英文 ID | 中文名 | 一句话 |
| :--- | :--- | :--- |
| `fabric-api` | Fabric API | 基础接口，别的 mod 都靠它 |
| `cloth-config` | 布匹配置库 | 配置界面库 |
| `fabric-language-kotlin` | Fabric Kotlin 支持 | Kotlin 运行库 |
| `malilib` | MaliLib（玛莉） | masa 系总配置库 |
| `libIPN` | libIPN | IPN 的库 |
| `modmenu` | 模组菜单 | 看已装 mod 的列表界面 |
| `sodium` | 钠 | 渲染重写，提帧主力 |
| `iris` | 鸢尾花 | 光影加载器 |
| `indium` | 铟 | Sodium 补 Fabric 渲染 API |
| `lithium` | 锂 | 逻辑/tick 优化 |
| `krypton` | 氪 | 网络优化 |
| `ferritecore` | 铁氧体核心 | 省内存 |
| `moreculling` | 更多剔除 | 剔除更多面，提帧 |
| `litematica` | 投影 | 选区/投影盖房 |
| `litematica-printer` | 投影打印机 | 自动照投影放方块 |
| `minihud` | 迷你 HUD | 常驻坐标/区块边界等信息 |
| `tweakeroo` | 微调 | 灵魂出窍等一堆 tweak |
| `tweakermore` | 更多微调 | Tweakeroo 补充包 |
| `syncmatica` | 投影共享 | 多人共享投影 |
| `servux` | Servux | 服务端给投影供数据 |
| `itemscroller` | 物品滚轮 | 滚轮批量移物品 |
| `accurate-block-placement` | 精准方块放置 | 朝向跟视线走 |
| `carpet` | 地毯 | 假人、tick warp、规则开关 |
| `carpet-extra` | 地毯扩展 | Carpet 额外规则 |
| `xaerominimap` | Xaero 的小地图 | 小地图 + 实体雷达 |
| `xaeroworldmap` | Xaero 的世界地图 | 全屏大地图 |
| `jade` | 玉 | 看向方块显示信息 |
| `appleskin` | 苹果皮 | 饥饿/饱和度细节 |
| `shulkerboxtooltip` | 潜影盒提示 | 悬停预览盒内物品 |
| `inventory-profiles-next` | 一键整理（IPN） | 整理背包、交易锁定 |
| `gamma-utils` | 伽马工具 | 全亮/夜视 |
| `villager_ordinance` | 村民条例 | 预览交易 + 重刷交易 |
| `jei` | JEI 物品管理器 | 查配方/用途 |
| `mezz_config` | MezzConfig | JEI 的新前置 |
| `zoomify` | 缩放 | 望远镜式变焦 |
| `yet_another_config_lib_v3` | YACL（又一个配置库） | Zoomify 前置 |
| `imblocker` | 输入法屏蔽 | 不输入时关输入法 |
| `noexpensive` | 不昂贵 | 去掉铁砧"过于昂贵" |
| `expanded_bow_enchanting` | 弓附魔扩展 | 弓能上抢夺等 |
| `owo-lib` | owo 库 | EBE 的前置 |
| `trade-peek`（已移除） | 交易窥视 | 与刷新冲突，见 5.1 |
| `trade_cycling`（已移除） | 交易循环 | 与预览冲突，见 5.1 |
| `visible_traders`（未装） | 可见交易者 | Java 21 编译，见 5.1 |
