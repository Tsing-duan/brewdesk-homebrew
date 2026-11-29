# 版本记录

## [v0.1.0-alpha.2](https://github.com/Tsing-duan/brewdesk-homebrew/releases/tag/v0.1.0-alpha.2) · 2026-11-06

- 升级后核对 Homebrew 安装记录，对于安装 Mac 应用的 Cask，也检查目标应用和主程序。
- 修正镜像连通性判断和多文件下载进度。多个软件操作仍会排队依次执行。
- 窄窗口里，从软件详情返回时保留搜索结果和滚动位置。设置页把 Homebrew 状态和下载线路放在前面。
- 更新 React、Tauri 和部分 Rust 依赖，包含 Tokio I/O 安全修复。[依赖明细](docs/MAINTENANCE_2026-11.md)

## [v0.1.0-alpha.1](https://github.com/Tsing-duan/brewdesk-homebrew/releases/tag/v0.1.0-alpha.1) · 2026-08-28

- 首次公开 BrewDesk 源码。支持按中文名、英文名或本地别名查找 Formula 和 Cask，查看版本和依赖。
- 安装、卸载、升级或修复前可以预览 Homebrew 命令。已有应用可能发生冲突时会收到提醒。
- 支持为当前任务选用代理、直连或镜像。提供 Apple Silicon 上的本地构建脚本和[首版检查记录](docs/AUDIT_SUMMARY.md)。
