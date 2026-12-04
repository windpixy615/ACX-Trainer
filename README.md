# 皇牌空战 X 静态重编译版修改器

适用于 Windows x64 的独立修改器与 Cheat Engine 表。当前版本为 **1.1.0**，游戏为 PSP 美版 **ULUS-10176**。

[下载 v1.1.0](https://github.com/windpixy615/ACX-Trainer/releases/tag/v1.1.0)

## 依赖的重编译项目

需要运行 [sal063/Ace-Combat-X-Recompilation](https://github.com/sal063/Ace-Combat-X-Recompilation) 的 Windows 版及自己的游戏数据。已验证的游戏程序为 2026-10-28 23:25:50 构建的 pspreco-sdl3.exe，SHA-256 为 FE217104AE88C1588BBC33B9613C7560DFC98486DDA18623DC02DB0FEC7436C1。其他构建尚未验证。发布包不包含游戏程序、ISO 或存档。

## 使用

1. 解压发布包，启动 ACX 重编译版游戏。
2. 独立版运行 ACX-Trainer.exe，可使用 Ctrl+Alt+F1 切换弹药自动补充，Ctrl+Alt+F2 切换加快装填。存档类功能会先备份，再单次写入。
3. 使用 CT 时，在 Cheat Engine 7.7 x64 中打开 ACX-Recomp.CT。如果要使用 CT 的存档类功能，请解压到 E:\\ACX-Trainer，表会从这个目录调用 AcxBackup.exe。独立版可放在任意可写目录。

独立版的弹药补充、三类武器发射和加快装填已在隔离任务中验证。CT 的七组指令已通过语义测试，存档类功能已验证内存写入和回读。解锁项目的游戏内显示、保存重载效果，以及 CT 原始装填码对实战装填时间的影响尚未验证。

## 提交 CT 表

欢迎通过 [Issues](https://github.com/windpixy615/ACX-Trainer/issues/new/choose) 提交已验证有效的 CT 表，以进一步丰富独立修改器的功能。请注明支持的游戏版本或 EXE SHA-256、功能说明、复现步骤和实际测试结果，并附可公开分享的 CT。涉及存档的表项请说明备份和恢复方式。

## 致谢

本修改器由 **Codex 辅助开发**，包括 CT 移植、独立修改器实现和本地测试。向 ACX 重编译项目及其贡献者致谢。封面采用 ACX 美版 PSP 包装图，来源为 [Libretro 封面库](https://github.com/libretro-thumbnails/Sony_-_PlayStation_Portable)。
