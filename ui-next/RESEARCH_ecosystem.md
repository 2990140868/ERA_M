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

## 对 ERA_M 的含义

1. 发展集中在两头：内容在 ERB 里持续加系统（服装、交易、决议、BGM、立绘），引擎和工具在被多语言重写、加编辑器和 AI。**中间那层——逻辑与显示分离、给前端结构化数据——还没人做完**，这正是 ERA_M 的位置。
2. 底稿应换成 gitgud 画蛇又添足 develop 分支，需主人从本机提供（本环境连不上 gitgud）。
3. 可直接借鉴：Kotera 的编译器思路、kojo-editor 的口上结构化、era-harness 的“改动先出 diff、真实启动验证”流程、erabasic-compat 作回归。
4. 未核实：其他 era 系列（eraMegaten 等）的近期创新，本轮搜索结果噪音太多，没有可靠来源。
