# BattleCity Lan

![C++](https://img.shields.io/badge/language-C++-blue)
![Windows](https://img.shields.io/badge/platform-Windows%20Win32-lightgrey)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![LAN](https://img.shields.io/badge/mode-2%20PC%20LAN-orange)

![Battle City Lan 标题画面](docs/screenshots/title-splash.png)

> 以红白机《坦克大决战》（Battle City）为蓝本复刻的 2D 坦克游戏，重点是**两台 PC 通过局域网联机**：一台当主机（Player 1），另一台加入当客户端（Player 2），共同守住老鹰基地、消灭每关的敌方坦克。

> **English:** A fan-made C++ remake of the NES classic *Battle City* for Windows, with the twist that two PCs play together over a LAN — one hosts, the other joins. Host-authoritative, deterministic simulation, 60 Hz.

本项目由作者一人开发（源码文件头署名 `Lyp`，首版代码始于 2003 年），仓库内源码与像素资源随仓库一并以 [MIT 许可证](LICENSE) 发布。与任天堂无关，未使用官方 ROM 或官方素材。

---

## 目录

- [特性](#特性)
- [画面与素材](#画面与素材)
- [玩法](#玩法)
- [操作](#操作)
- [双 PC 联机](#双-pc-联机)
- [运行与编译](#运行与编译)
- [项目结构](#项目结构)
- [技术实现](#技术实现)
- [已知限制](#已知限制)
- [许可证](#许可证)

## 特性

- **双机局域网对战**：主机 + 一台客户端，UDP 广播自动发现主机，无需手填 IP
- **主机权威同步**：服务端统一推进世界状态，客户端只上报按键，延迟 3 tick（约 50 ms）后合并执行
- **确定性模拟**：固定随机种子，主机与客户端按相同 tick 推进，加入时下发完整世界快照
- **19 个内嵌关卡**：每关 20 辆敌方坦克，通关后进入下一关，19 关后回到第 1 关
- **原作式规则**：砖墙 / 钢墙 / 树丛 / 河流地形，老鹰基地、六种道具、坦克四级升级
- **60 Hz 固定步进**：`QueryPerformanceCounter` 定时主循环，窗口 640×480

## 画面与素材

以下图片均来自仓库自带资源（`resource/graphics/*.bmp`、`resource/terrain/*.map`），按引擎逻辑转换或渲染，不是运行截屏。

### 第 1 关地形（由 `level1.map` + `tile.bmp` 按 `CPlane::Render` 逻辑渲染）

![第 1 关地形](docs/screenshots/level1-terrain.png)

左下角至右下角中央的老鹰即基地，周围三面砖墙；上部砖柱、中央钢墙、左右边缘砖/钢墙与原作关卡布局一致。

### 精灵图（原样转换，最近邻放大）

| 资源 | 文件 | 说明 |
|---|---|---|
| 玩家 1 | ![player1](docs/screenshots/player1-sprites.png) | `player1.bmp`（224×112） |
| 玩家 2 | ![player2](docs/screenshots/player2-sprites.png) | `player2.bmp`（224×112） |
| 敌方坦克 | ![enemy](docs/screenshots/enemy-sprites.png) | `enemy.bmp`（224×224），含三类外观 |
| 道具 | ![bonus](docs/screenshots/bonus-sprites.png) | `bonus.bmp`（180×28），六种道具 |
| 地形瓦片 | ![tile](docs/screenshots/tile-sprites.png) | `tile.bmp`（224×32），砖 / 钢 / 树 / 河 / 老鹰 / 石块 |

## 玩法

- **目标**：保护底部中央的老鹰基地。每关消灭全部 **20 辆**敌方坦克即通关；老鹰被击毁或两名玩家同时出局即失败。
- **每位玩家**初始 3 条生命。被击毁后重生于出生点并恢复初始等级（带短暂护盾）；子弹命中玩家但有护盾时仅击毁子弹。
- **敌方坦克**每 3 秒刷新一辆，最多同时在场 4 辆（池 6 辆），从五处入口出现，随机走位并开火。

| 敌方类型 | 速度 | 占比 | 特点 | 得分 |
|---|---|---|---|---|
| 0 普通 | 1 | 50% | 一击毁灭 | 100 |
| 1 快速 | 2 | 30% | 一击毁灭 | 200 |
| 2 装甲 | 1 | 20% | 需连续 2 击 | 300 |

- **玩家升级**：每拾取一颗星升一级（0→3，上限 3 级）。子弹速度依次为 6 / 7 / 8 / 8；2 级以上可同时发射 2 发；仅 3 级能击毁钢墙。
- **地形**：砖墙可被任何子弹击毁；钢墙只能被 3 级玩家击毁；树丛不阻挡坦克与子弹（绘制在坦克之上）；河流阻挡坦克；击毁的老鹰会变成石块。
- **道具**：被击毁的指定敌车（每关剩余 18、11、4 辆时刷出的红闪敌车）会掉落道具，掉落后随机出现在战场上。玩家与敌方都可拾取，效果相反：

| 道具 | 玩家拾取 | 敌方拾取 |
|---|---|---|
| 生命（Life） | +1 条生命 | 额外生成 5 辆敌车 |
| 时钟（Clock） | 敌方全体冻结 10 秒 | 两名玩家锁定（无法操作） |
| 铲子（Shovel） | 老鹰护墙变钢墙，20 秒后恢复砖墙 | 老鹰护墙被铲平 |
| 炸弹（Bomb） | 炸毁场上所有已出场的敌车 | 击毁两名玩家一次 |
| 星星（Star） | 坦克升一级 | 该敌车变装甲型（2 击） |
| 头盔（Helmet） | 10 秒无敌护盾 | 该敌车获得 10 秒护盾 |

道具随机权重：生命 10%、时钟 20%、铲子 20%、炸弹 15%、星星 20%、头盔 15%。

## 操作

两台电脑使用**相同的按键**，各自控制自己的坦克（主机 = Player 1，客户端 = Player 2）。

### 标题画面

| 按键 | 作用 |
|---|---|
| ↑ / ↓ | 切换 `CreateServer`（主机）与 `JoinAsClient`（客户端），默认主机 |
| Enter | 开始游戏（主机等待客户端连接后世界才开始推进） |
| Esc | 退出 |

### 游戏中

| 按键 | 作用 |
|---|---|
| ↑ ↓ ← → | 移动坦克（一次只认一个方向） |
| **Z** | 开火（可与方向键同时按） |
| F4 | 全屏 / 窗口切换 |
| F5 | 显示调试信息（FPS、GameTick、消息缓冲、随机数状态） |
| Esc | 发送断线消息，双方返回标题画面 |

## 双 PC 联机

需要两台电脑在**同一局域网**（同一路由器 / 交换机下，UDP 广播可达）。不支持公网联机，也不支持在标题画面手动输入 IP。

```mermaid
sequenceDiagram
    participant H as 主机 PC<br/>CreateServer
    participant C as 客户端 PC<br/>JoinAsClient
    H->>H: 按 Enter，监听 TCP 6222<br/>每秒 UDP 广播一次（端口 6222）
    C->>C: 按 Enter，监听 UDP 6222 发现主机
    C->>H: TCP 连接 6222
    H->>C: 下发世界快照 + 已缓存的 tick 消息
    loop 每个游戏 tick（60 Hz）
        H->>H: 采集本机按键
        C->>H: 上报本机按键
        H->>H: 延迟 3 tick 后合并两端输入
        H->>C: 广播该 tick 的合并输入
    end
```

1. **主机先启动**：选择 `CreateServer`（默认），按 Enter。主机进入等待状态，游戏世界不会推进。
2. **客户端加入**：在另一台电脑选择 `JoinAsClient`，按 Enter。客户端通过 UDP 广播在局域网内发现主机并自动 TCP 连接。
3. 客户端连入后，主机下发当前世界快照，约 10 tick 后客户端的 Player 2 正式激活，双方开始共同推进同一局。
4. 任意一方按 Esc，都会向对方发送断线消息并返回标题画面。

**防火墙**：两台电脑都需放行本程序的 **UDP 6222**（广播发现）与 **TCP 6222**（游戏数据）入站/出站；Windows 防火墙首次运行时请允许。端口硬编码在 `gdefine.h`（`BC_PORT 6222`），改端口需两端一致重新编译。

> `BC_SYNC_PORT 7000` 在代码中预留，但同步通道 `m_pSync` 当前未实例化，实际联机只使用 6222。

## 运行与编译

### 直接运行（预编译版）

仓库根目录附带预编译的 Win32 可执行文件 `BattleCity.exe`（PE32 / x86，约 380 KB）。在 Windows 上双击即可尝试运行；位图与关卡地图已嵌入可执行文件（`.rc` 资源）。若在较新的系统上 DirectDraw 初始化失败，请从源码编译或在 [Issues](https://github.com/ctcrst/BattleCity/issues) 反馈。

### 从源码编译

- 工程为老式 Visual Studio 工程：`BattleCity.sln` + `BattleCity.vcxproj`（Win32，`MultiByte` 字符集，无 MFC，无 CMake）。
- 用 Visual Studio 打开 `BattleCity.sln`，选择 `Debug|Win32` 或 `Release|Win32`，生成解决方案。
- 工程源自 VC6 时代（`ToolsVersion="4.0"`、`UpgradeFromVC60.props`），在现代 Visual Studio 中可能需要少量兼容性修复。
- 运行时依赖：DirectDraw / DirectInput / DirectSound（遗留 DirectX 7 时代 API）、WinSock 2.2。

## 项目结构

```text
BattleCity/
├── BattleCity.sln / .vcxproj   # Visual Studio 工程（Win32）
├── BattleCity.exe              # 预编译版
├── gapp.*        # 程序入口、主循环、窗口消息（标题/全屏/调试开关）
├── ggame.*       # 游戏核心：关卡、敌人刷新、道具、胜负判定
├── gplane.*      # 地形：13×13 瓦片地图、碰撞、老鹰护墙
├── gsprite.*     # 坦克 / 子弹 / 爆炸 / 道具精灵与 AI
├── gtitle.*      # 标题画面
├── netsession.*  # 联机会话：主机权威、输入延迟 3 tick、世界快照
├── resmgr.*      # 位图资源管理
├── engine/
│   ├── render2d/ # DirectDraw 显示
│   ├── input/    # DirectInput 键盘
│   ├── audio/    # DirectSound + WAV 读取
│   ├── net/      # WinSock TCP 服务端/客户端、UDP 广播发现、消息队列
│   ├── util/     # 世界对象快照（序列化同步）、工具
│   ├── mem/ debug/ # 内存管理 / 日志
└── resource/
    ├── graphics/ # 15 张位图（标题、坦克、瓦片、道具……）
    ├── terrain/  # level1.map … level20.map
    └── sound/    # 5 个 WAV（当前源码中静音，见“已知限制”）
```

## 技术实现

- **固定步进**：`CApp::MainLoop` 以 60 Hz 节奏推进（`m_dwGameFreq = 60`），`CGame` 只处理由网络会话按 tick 喂入的输入，渲染与逻辑分离。
- **主机权威 + 输入延迟**：主机把本机与客户端的按键按 `dwTick` 存入未合并队列，每 tick 只合并并广播 `当前 tick + 3` 的输入；客户端收到消息后按 tick 顺序执行。客户端队列过少时自动减速、过多时加速，形成“同步弹簧”。
- **世界快照**：`CZoneObjSnapshot` 注册并序列化游戏全部变量（随机数状态、坦克、子弹、地形掩码等），客户端加入时主机下发快照，之后只同步输入。
- **确定性**：`RAND_SEED = 90100891`，两端使用同一线性同余随机数发生器，因此同一输入序列在两端产生相同结果。
- **发现与传输**：主机 `ThreadBroadcast` 每秒向 `INADDR_BROADCAST:6222` 发送 UDP 标识；客户端 `ThreadSearchServer` 收到后 TCP 连接主机（同机调试时退化为连接本机地址）。消息为定长 `GameMsg` 结构（`#pragma pack(1)`），命令包括 `PLAYER` / `TICK` / `REQ_WORLD_INFO` / `WORLD_INFO` / `CUT_LINE`。

## 已知限制

- **仅 Windows / Win32**，依赖 DirectDraw、DirectInput、DirectSound 等遗留 API；无 macOS / Linux 版本。
- **双机联机**：单机运行世界不会推进（主机等客户端连接，客户端等连接成功），无单人模式、无 AI 队友。
- **局域网内**：依赖 UDP 广播发现，不支持互联网联机或手动填 IP。
- **声音当前静音**：`gapp.cpp` 中 `DirectSound->Init` 被注释，`CDirectSound::Play` 直接 `return false`，`resource/sound/` 的 WAV 目前不会播放。
- **关卡**：`.rc` 仅内嵌 `level1`–`level19`（`IDR_MAP1`–`IDR_MAP19`），通关第 19 关后回到第 1 关；`resource/terrain/level20.map` 文件存在但未链接进资源。
- **仅 2 名玩家**：`BC_MAX_PLAYER 2`，一台客户端加入后主机不再广播。

## 许可证

[MIT](LICENSE) © 2003–2026 ctcrst（CTCRST Entertainment）

> 本项目为个人复刻练习，与任天堂（Nintendo）无关。原作《坦克大决战 / Battle City》版权归其权利人所有；本仓库中的代码与像素资源由作者自制并以 MIT 方式发布。
