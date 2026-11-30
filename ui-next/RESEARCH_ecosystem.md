# era 生态现状（2026-11-30）

2026-11-30｜珂｜主人指出：“现在最新最强大的eratw和一些其他era系列，都有各自的创新，其实算是在发展了，只是发展较慢”。本页盘点内容版本与引擎、工具两侧的近期动向，用来选重构底稿、避免重复造轮子。

## 内容版本（eraTW）

- **画蛇又添足（gitgud：中文 era 游戏全收录计划 / 东方世界观 / eraTW画蛇又添足）**：2026-11 仍在密集提交（版本号 20261126、口上模板批量同步、立绘槽位调整、社区合并请求）。来源：中文 era 游戏维基首页的更新流。基于迷子版 4.881 加笔改造（gitgud forks 页说明）。**这是当前最新的中文 eraTW**；本仓库此前拆解用的 GitHub `01BreadGuy10/eratw-with-llm` 只是 4.981 时的快照。
- **蛇版 4960**：BGM 补丁、玩家立绘补丁、口上生成支援 SHOP、服装系统重制、天之声排名、摆摊交易机制、料理对决等（贴吧更新帖）。
- **魔改版 9.15**：在 8.31 地图与剧本上新增决议系统（百度文库整理）。
- 本环境访问不了 gitgud，未读到画蛇又添足 develop 分支的源码。

## 引擎与运行时（GitHub，2026-06 以后仍有提交）

| 方向 | 项目 |
| --- | --- |
| 模块化／无头＋Web | LaoBro/era-core（本仓库底座，C#，HTTP/WebSocket 协议） |
| JVM／安卓 | Poboking/Kotera（Kotlin，ERB 字节码 VM、erbcc 编译器）＋ eratw-pocket（安卓壳） |
| Rust | Riey/erars、PrunusSerrulata/rustyera-core、shihou1115/emuera-rs、astartes-gaming/emuera-tty |
| 浏览器 | johnflux/emuera.ts、exinfi/emuera-web |
| 整体改写 | orangeships/eratw-reforge（完全基于 TS 运行时的 eraTW） |
| 其他 | Meistertech-JP/PyEmuera、xerysherry/uEmuera、trlaitioer/Emuera.EM |

## 开发工具与 AI

- 编辑与分析：Poboking/kojo-editor（结构化口上编辑器）、shiraicchi/erabasic-lsp、udonko777/erabasic-analyze、prepaser/erafmt、vinumsabbathi789/erabasic-compat（兼容性测试集）。
- AI 辅助开发：1438998005/era-harness（VS Code：CP932 安全读写、引擎日志诊断、指令手册、真实启动验证）、ChaosKo/eraDSH、ijwzac/eraTW-skill（写口上的 LLM skill）。
- AI 玩法：01BreadGuy10/eratw-with-llm（与角色自由聊天）、MYWnatepage/Era_AI。

## 讨论多、口碑好的 era 系列（2026-11-30 补查）

来源：百度贴吧 eraTW 吧、PTT H-GAME 板、知乎、豆瓣、中文 era 游戏索引目录、英文 Era Wiki、NamuWiki 搜索摘要。各条只记来源明确写到的评价。

| 系列 | 类型 | 社区评价（来源） | 近况 |
| --- | --- | --- | --- |
| eraTW | 日常／恋爱模拟 | 中文圈几乎等于 era 的代名词，少数仍频繁更新的作品（知乎）；恋爱做得最好、口上文本量巨大（贴吧）；更新频率很高（PTT） | 画蛇又添足 11 月仍在提交 |
| eraMegaten（ShinEraTensei） | RPG（真女神转生） | 玩过最丰富、最推荐（PTT）；“不输很多 RPG”（贴吧）；系统完整、剧情丰富但难上手（索引目录）；英文 wiki 入门四选一的 RPG 代表 | MegatenP 包 2026-11-27 有更新（Era Wiki 搜索摘要） |
| eratohoK / era4X | 战略 SLG | 入门四选一的战略代表、翻译最完整（英文 wiki）；K 系统常被别的 era 拿去用（PTT），但本体已少更新 | — |
| eraFL | 领地任务 | 基于 era4X（eratohoK 改版），2026 年持续开发（NamuWiki） | 持续开发 |
| eratohoYM AE M | 助手系列集大成 | 2026 年持续开发（NamuWiki） | 持续开发 |
| eraOCG2 | 卡牌对战（游戏王） | 牌组很多，主线未写完（PTT） | 持续开发（NamuWiki） |
| eraAkumaMaid（eraAM） | 原创世界观 | SQ 作者新作，口上极丰富，丰富度仅次 TW（索引目录） | 日方更新勤快（索引目录） |
| eratohoЯeverse（反R） | 被动方 | 品质颇高，口上丰富（索引目录）；贴吧 2026 仍有安利帖 | — |
| eraMaou、era恋姬 | SLG／三国 | 贴吧玩家推荐 | — |
| eraBA、era马娘、era游戏王 | 新 IP | 近期有人在更新（PTT） | — |

### 对 ERA_M 的含义

- 口碑最好的几部分属四种玩法：日常（TW）、RPG（Megaten）、战略地图（K／FL／4X）、卡牌（OCG2）。新界面不能只为日常模拟设计，要做成按玩法可换的模块：生活、战斗、战略地图、卡牌。
- 建议的验证顺序：eraTW（日常）→ eraMegaten（RPG／战斗）→ eraFL 或 eratohoK（战略地图）。
- 与主人偏好的对应（AI_Girl 审美记录）：男主中心、多女主纯爱后宫为主；反R 这类被动方、eraSumireTeru 这类百合作品、带 NTR 的作品不作为主要验证对象。

## 生态整体对 ERA_M 的含义

1. 发展集中在两头：内容在 ERB 里持续加系统（服装、交易、决议、BGM、立绘），引擎和工具在被多语言重写、加编辑器和 AI。**中间那层——逻辑与显示分离、给前端结构化数据——还没人做完**，这正是 ERA_M 的位置。
2. 底稿应换成 gitgud 画蛇又添足 develop 分支，需主人从本机提供（本环境连不上 gitgud）。
3. 可直接借鉴：Kotera 的编译器思路、kojo-editor 的口上结构化、era-harness 的“改动先出 diff、真实启动验证”流程、erabasic-compat 作回归。
4. 未核实：其他 era 系列（eraMegaten 等）的近期创新，本轮搜索结果噪音太多，没有可靠来源。
