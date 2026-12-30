# v1.0.0 · 兼容性与署名 / Compatibility and credits

Windows x64 · KSP 1.12.5.3190 · D3D11 · Sandbox

|组合 / Setup|要点 / Conditions|
|---|---|
|Stock|本体独立运行，无自定义 DLL。Core works alone without a custom DLL.|
|RSS|沿用无塔原版整箭或 ML-1 RSS。Use the regular stack or ML-1 RSS. Check descent-stage ElectricCharge on old craft.|
|RSS + FAR Continued|必选 FAR 整箭及内置 Lite。Use a fresh FAR craft with five RealChuteFAR modules.|
|RSS + FAR + RealHeat|同上，保持热倍率 1。Same craft, heating scale 1. Conditional CM ablation patch.|

历史参考版本 / Reference stack from Phase 07 — RSS 20.1.3.0, textures 16K 18.6.1, Kopernicus 1.12.1-231, ModuleManager 4.2.3, Harmony 2.2.1.0, MFI 1.2.10.0, KSPCommunityFixes 1.39.1, FAR Continued 0.16.1.2, KSPBurst, Lite 1.5.5.2, TweakScale Redist 2.4.8.6, RealHeat 5.1.

## 适用范围

- RSS、FAR、RealHeat、塔架和真实尾焰均可选。完整 RealChute、RO、RealFuels、DeadlyReentry、独立 FAR 或无 FAR 的 RealHeat 未验收。FAR 上升轴向阻力偏小，下降级局部暴露。RSS 月返独立工况峰值 12.21–15.34 g，高于历史约 6.51 g。未模拟完整跳跃制导。
- IVA 有三座 CM 和双工位 LM 内景及视角，仪表静态，无完整 AGC，LM 腿部姿态有局限。塔架四锁共用一件原生 LaunchClamp。可能穿过 VAB 屋顶，RSS 辅助地脚与场景局部重叠。使用原船对位。04–08 是切换动作，建议用零件菜单操作一次，避免长按 B 后松开使其反转。没有自动收臂保护。长时间待发和动画中读档未验收。
- 09B.1 保留 F-1 气压膨胀、动态烟迹、地面烟雾和照明，以及 J-2、SPS、DPS、APS、固体和姿控特效。原版在飞行时隐藏基础粒子，已有 ModuleManager 时补丁处理 15 种零件。近距离可能过曝，体积效果增加 GPU 负担，烟气为视觉近似。未验证其他图形后端。
- 历史 09B.1 前 21 秒，RTX 5070 Laptop GPU，1280×720，按上表顺序约 104 / 187 / 187 / 190 FPS。Stock 带逐帧探针，较 09B 历史低 5.12%。这些数字不能用于估计相对无特效的损耗，也不保证其他硬件表现。

## Limits

- RSS, FAR, RealHeat, ML-1 and plumes are optional. Full RealChute, RO, RealFuels, DeadlyReentry, standalone FAR and RealHeat without FAR are unverified. FAR axial drag was low in ascent and parts of the descent stage remain exposed. Isolated RSS lunar returns peaked at 12.21–15.34 g versus about 6.51 g historically. Full skip guidance is absent.
- Three CM seats and two LM stations have IVA views with static instruments. No full AGC simulation. LM crew leg placement is approximate. One stock LaunchClamp represents four locks. Roof clipping and RSS support overlap are possible. Keep supplied alignment. Toggle 04–08 once via the part menu. Holding and releasing B can reverse the motion. Arms have no automatic safety interlock. Long holds and mid-animation reloads remain unverified.
- 09B.1 includes pressure-dependent F-1 expansion, moving trails, ground smoke, illumination and effects for J-2, SPS, DPS, APS, solids and RCS. Stock hides base particles in flight. ModuleManager, when present, patches 15 part types. Close views may saturate. Volumetric rendering adds GPU load. Smoke is approximate. Other graphics backends are untested.
- Historical 09B.1 launch window, first 21 seconds at 1280×720 on an RTX 5070 Laptop GPU, yielded about 104 / 187 / 187 / 190 FPS in table order. Stock included a per-frame probe and ran 5.12% below historical 09B. This comparison does not measure the cost against Core alone or predict performance on other systems.

## 权利 / Rights

NatSel-IV · AS506 Project。沿用[公开项目声明](https://github.com/NatSel-IV/Saturn-V-AS506-KSP-Mod/blob/main/README.md)，原创资产版权保留。NASA Apollo 11 任务报告及飞行评估资料用于历史参考。游戏原有特效、声音通过路径引用。未附 NASA 影像、KSP 或 Unity 程序、第三方 MOD、开发工具或 Blender 源文件。

Original rights retained under the linked project notice. Historical references include NASA Apollo 11 mission and launch vehicle evaluation reports. Stock sounds and effects resolve from the game. NASA imagery, KSP and Unity binaries, external mods, tools and Blender sources are excluded. [ModuleManager](https://github.com/sarbian/ModuleManager) by Ialdabaoth, sarbian and contributors, and all listed third-party projects retain their own licenses. All marks belong to their owners.
