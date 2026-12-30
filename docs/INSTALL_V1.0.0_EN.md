# v1.0.0 installation, upgrades and removal

## First installation

1. Exit KSP and back up saves and matching files. Prefer a separate Windows x64 KSP 1.12.5 installation. Download a named ZIP and compare its hash with SHA256SUMS.txt using PowerShell, e.g. `Get-FileHash .\AS506-Apollo11-v1.0.0-Full.zip`. Skip source archives and Evidence.
2. Extract Full once beside KSP_x64.exe. For a custom setup extract Core first and add either or both add-ons. Merge folders. AS506-Docs is identical across the same version. Avoid nesting GameData twice.
3. Enable stock vessels in Sandbox and choose the VAB craft in the [flight manual](USER_MANUAL_V1.0.0_EN.md). If parts are missing, quit and check paths and versions.

|Component|Files and checks|
|---|---|
|Core|GameData/AS506, GameData/zzz_AS506_FAR and four tower-free craft in Ships/VAB. Keep the zzz prefix. Stock needs no ModuleManager. Modded setups use it for conditional patches.|
|ML1-Addon|Requires Core. GameData/AS506ML and three ML-1 craft in Ships/VAB. Load the matching stack, use U for lights, retract arms, then use Space separately for ignition and release.|
|Realistic-Plumes-Addon|Requires Core. Tower optional. Keep Plugins/AS506Visual.dll, PluginData/exhaust09.bundle and AS506Visual.cfg together under GameData/AS506VisualEnhancement. Look for `[AS506Visual] Flight renderer ready` in KSP.log after entering flight.|

## Upgrade from 07 Beta, 09A or 09B

With KSP closed, move the affected project folders outside the game. Use the old archive to identify and back up its supplied craft, including 07 test craft. Move those originals out. Preserve personal edits, other mods and saves. Install fresh folders as above. To upgrade only 09B, replace the complete enhancement directory with this 09B.1 build. Keep backups outside GameData. Try a copy of the save first. On missing parts, exit without saving and restore the matching backup set. PART names are unchanged. Prefer fresh craft for the same environment. When switching to FAR always use its dedicated craft because older parachute nodes may fail.

## Removal

- Remove just the entire enhancement directory and restart to restore base particles. Leave ModuleManager and craft in place. Avoid competing exhaust patches.
- With ML-1 installed, recover affected vessels and remaining ground towers first. Back up saves. Quit and move AS506ML and the three ML-1 craft out. Saves or designs still referencing the tower may fail to load.
- Before removing Core, retire missions using its parts. Remove add-ons, both Core folders and four supplied craft. Keep unrelated files intact. AS506-Docs can be archived separately.
