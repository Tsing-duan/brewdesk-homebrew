# 已知限制 · Known limitations

| 项目 | 目前的情况 |
| --- | --- |
| 下载和安装 | 公开版本只提供源码。自行构建的应用使用本机临时签名，尚无 Developer ID 签名或 Apple 公证的安装包。 |
| 机器和系统 | alpha.2 在 Apple Silicon、macOS 26 上构建并运行自动检查。macOS 27.0.1 上确认了应用启动、搜索页和设置页。Intel 与 macOS 14/15 未验证，当前构建目标为 arm64，最低系统版本为 26.0。 |
| 升级后的应用 | BrewDesk 会检查安装记录和适用的应用文件。真实批量升级、更新后的应用启动和 macOS 隐私权限提示仍待验证。 |
| 安装来源 | 从 DMG 或 PKG 安装、手动拷贝、从备份恢复或由设备管理工具部署的应用，来源可能无法识别。遇到冲突提醒时，请先核对目标位置已有的应用。 |
| 下载 | 线路检查只测试部分站点。Homebrew 镜像可访问时，第三方应用的下载站仍可能连接失败。 |
| 语言和辅助功能 | 界面主要在中文环境下测试。完整的 VoiceOver 流程、不同状态的对比度和交互仍待检查。 |

For platform details in English, see the [English overview](../README.en.md). [版本验证记录](verification-notes.md) · [报告故障](../SUPPORT.md)
