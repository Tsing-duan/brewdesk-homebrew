# BrewDesk v0.1.0-alpha.2 · 升级结果检查与列表导航

**此版本仅提供源码。** Assets 中的 ZIP 和 tar.gz 是源码压缩包，需要在 Apple Silicon Mac 上[自行构建 BrewDesk.app](https://github.com/Tsing-duan/brewdesk-homebrew/blob/main/docs/development.md)。下载源码不会替换已经安装的应用。

## 这次改了什么

- 升级命令结束后，BrewDesk 会读取 Homebrew 的安装记录。对于声明了应用目标的 Cask，还会检查目标应用和主程序是否存在。下载多个文件时，进度会随文件切换重新计数。
- 在窄窗口中打开软件详情，再返回时，原来的搜索结果和滚动位置都会保留。侧栏仍显示文字。打开设置就能看到 Homebrew 状态和下载线路，需要时再展开翻译和路径选项。
- 修正了镜像可用性的判断，并更新了 React、Tauri 和部分 Rust 依赖，包括 Tokio 的 I/O 安全修复。[依赖变更](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.2/docs/MAINTENANCE_2026-11.md)

## 测过哪些环境

实现提交 [ec1e933](https://github.com/Tsing-duan/brewdesk-homebrew/commit/ec1e9330229ca53025ddb95652406b81e3e56286) 通过 35 项前端测试和 43 项 Rust 测试。CI 在 macOS 26 上运行，检查了应用构建、临时签名结构和源码中的凭据。搜索和设置页截图拍自 macOS 27.0.1 上运行的 arm64 应用。[实现提交的 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/42214098425) · [发布提交 9093c27 的 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/42218921028)

发布时 npm 和 RustSec 的漏洞条目均为零。RustSec 另列有两条警告，分别涉及停止维护的 `proc-macro-error` 和 `glib` 的内存安全问题。实际批量升级、升级后应用能否正常启动、macOS 权限提示和完整的辅助功能操作仍待验证。Intel 与 macOS 14/15 也未验证。[完整记录](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.2/docs/verification-notes.md)

源码标签指向 [9093c27](https://github.com/Tsing-duan/brewdesk-homebrew/commit/9093c27e6bc4b6e5bbb910d1706564961afce912)，应用内部版本为 `0.1.0`（build `1`）。本版未发布经过 Developer ID 签名和 Apple 公证的安装包。

## English summary

After an upgrade, BrewDesk checks Homebrew’s installation records and looks for the app and its executable when the cask declares an app target. Returning from package details now keeps your search results and scroll position. This is a source-only release for Apple Silicon Macs. [Build instructions in English](https://github.com/Tsing-duan/brewdesk-homebrew/blob/main/docs/development.en.md)
