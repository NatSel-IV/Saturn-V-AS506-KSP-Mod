# v1.0.0 安装、升级和卸载

## 首次安装

1. 退出游戏，备份存档和同名文件。建议使用独立 Windows x64 KSP 1.12.5 副本。下载具名 ZIP，核对 SHA256SUMS.txt，可用 PowerShell 的 `Get-FileHash .\AS506-Apollo11-v1.0.0-Full.zip`。不要装源码或 Evidence。
2. 在 KSP_x64.exe 所在目录直接解压 Full 一次。自选组件时先解压 Core，再解压需要的增强包。合并目录，AS506-Docs 中同版文档相同。避免 GameData/GameData。游戏根目录应有下列路径。
3. 启动沙盒，允许原版载具。在 VAB 按[飞行手册](USER_MANUAL_V1.0.0.md)选船。若缺件，先退出并检查文件夹层级和版本。

|组件|安装内容与检查|
|---|---|
|Core|GameData/AS506、GameData/zzz_AS506_FAR 及 Ships/VAB 中四艘无塔船。保持 zzz 前缀。纯原版无需 ModuleManager，已有兼容环境用它加载条件补丁。|
|ML1-Addon|需 Core。GameData/AS506ML 及 Ships/VAB 中三艘 ML-1 船。用对应带塔船，U 切灯，收臂后分两次空格点火、释放。|
|Realistic-Plumes-Addon|需 Core，可无塔。GameData/AS506VisualEnhancement 内保留 Plugins/AS506Visual.dll、PluginData/exhaust09.bundle 和 AS506Visual.cfg。进飞行后在 KSP.log 查找 `[AS506Visual] Flight renderer ready`。|

## 07 Beta、09A、09B 升级

关游戏后将待更新的自有目录整体移到游戏外，按旧包清单备份并移出其原装船，包括 07 的专项船。保留自改船、其他 MOD 和存档。再按上表安装，勿合并新旧目录。只升级尾焰时只换整个增强目录，09B 可直接换到本版 09B.1。不要把备份留在 GameData。先用副本读档，遇缺件退出且不要覆盖原档，恢复整套备份。PART 名不变，仍建议使用同环境新船。切换至 FAR 必须换 FAR 船，旧伞节点可能失效。

## 移除组件

- 尾焰可单独移出整个增强目录，重启恢复基础粒子，保留 ModuleManager 和载具。避免同时安装改写相同发动机的特效。
- 卸塔前先在装有塔架时回收带塔载具及残留地面塔件，备份存档。退出后移出 AS506ML 和三艘 ML-1 船。缺塔的存档或装配可能无法加载。
- 卸本体前处理所有使用相关零件的任务，再卸两个增强包并移出本体两个目录与四艘船。只移除本项目文件，AS506-Docs 可另存。
