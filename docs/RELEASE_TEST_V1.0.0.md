# v1.0.0 · 验收范围 / Validation scope

## Phase 10D · 本次整合 / Current integration

Windows KSP 1.12.5.3190。Full 四套隔离环境实机短飞。下表为释放前最大合推力、末采样垂直速度及 KSP.log 的 ERR 与 EXC 合计。Four isolated Full launches. Columns show maximum held thrust, final vertical speed and combined ERR/EXC counts.

|环境 / Setup|Run|kN|m/s|ERR + EXC|
|---|---|---:|---:|---:|
|Stock|TestRCstockFly20261230052725|34503.06|36.46|0|
|RSS|TestRCrssFly20261230052925|34495.78|35.79|5|
|RSS + FAR|TestRCfarFly20261230053126|34495.71|35.89|5|
|RSS + FAR + RealHeat|TestRCheatFly20261230053342|34495.78|35.89|5|

四组均加载 39 种 PART，VAB 装入并重载，发射台生成，亮灯、收臂、五机点火、松锁，46 件变 45 件，增强渲染器就绪，短飞后回退 VAB 再进航天中心，退出码 0。RSS 系列的五条记录与既有环境一致，分别为一次预期加载器终止及四个原版发射点缺失。未发现新增严重异常或 AS506 缺失资源。三套 ModuleManager 缓存均确认电池及粒子处理，FAR 五个 Lite 伞，RealHeat 仅在对应环境应用。

All four loaded 39 part types, loaded and reloaded in the VAB, spawned on the pad, operated lights and arms, ignited five engines, released from 46 to 45 parts and initialized the renderer. After short flight each reverted to the VAB, returned to the space center and exited with code 0. The five existing RSS diagnostics comprise one intentional loader interruption and four absent stock launch sites. No new severe errors or missing AS506 assets were identified. ModuleManager applied the RSS battery and particle changes, five Lite chutes with FAR and the CM patch only with RealHeat.

## 安装与升级 / Installation and migration

Core、加塔、加尾焰、Full 分别为 278、284、281、287 个游戏文件。四组合均解压比对，合装等于 Full。两种单增强组合本轮仅做文件核验。07 Beta + 09B 目录替换及逐个移除增强包均在临时目录比对。实机使用相同白名单资源，玩家文档在测试后加入。

TestRCstockBase20261230102039 在隔离 Stock 中只装 Core，读入 07C Parking07C，解析 15 艘和 38 个 AS506 零件实例。旧整箭 45 件、CSM 3 件、LM 7 件装入 VAB。重新加载当前整箭并起飞，基础粒子 826，推力 34505.68 kN，增强渲染器未启动，正常返回并退出，ERR/EXC 为零。没有续飞旧任务或测试跨环境迁移。

Extracted game files for Core, Core + ML-1, Core + plumes and Full numbered 278, 284, 281 and 287. Combined content matched Full. The two single-add-on setups were checked at file level only. A temporary install simulated replacing 07 Beta and 09B and removing each add-on. Player documentation was added after flights with identical game payloads.

The Stock Core run above parsed 15 vessels and resolved 38 AS506 instances in a 07C parking save. The old stack and standalone CSM and LM loaded with 45, 3 and 7 parts. The current stack launched with 826 active base particles, 34505.68 kN and no enhancement renderer. Return and exit succeeded with zero ERR/EXC. Resuming old missions and cross-environment migration were not tested.

## 历史分段证据 / Prior segment evidence

05.5–05.7 覆盖鹰号、近场对接、抽取和回收，06 覆盖 IVA，07C–E 覆盖原版入轨、RSS 地月转移能量、局部月面与独立再入，09A 与 09B.1 覆盖塔架和特效。未重跑这些长程项目。Prior trials covered Eagle, proximity docking, extraction, recovery, IVA, stock orbit, RSS transfer energy, local lunar scenarios, isolated entry, tower and visual checks. No continuous Apollo 11 mission has been validated.

Phase 08 — DEFERRED — Post-release continuous mission validation
