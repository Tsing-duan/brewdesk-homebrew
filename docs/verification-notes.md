# BrewDesk 验证记录

## 2026-11-29 · Apple Silicon 构建的三条 RustSec 警告

修复 `cookie` 和 `url` 后，`cargo audit` 检查整个锁文件，报告 0 条已知漏洞和 3 条警告。按 BrewDesk 的发布目标 `aarch64-apple-darwin` 检查实际依赖后，默认配置和启用 BrewDesk 全部功能的配置都不编译这三个包。[检查的提交 19326ca](https://github.com/Tsing-duan/brewdesk-homebrew/commit/19326ca323555bb130baefaead3001ed2d59f1c5) · [该提交的 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/46256669976)

- **`glib 0.18.5`** 的字符串迭代器 `VariantStrIter` 存在未定义行为，可能因解引用空指针而崩溃。在 Linux 目标的依赖树里，GTK 和 WebKitGTK 会引入这个版本。Mac 应用使用系统 WebKit，构建时没有引入 `glib`，因此不受这处缺陷影响。[RUSTSEC-2024-0429](https://rustsec.org/advisories/RUSTSEC-2024-0429.html)
- **`proc-macro-error 1.0.4`** 已停止维护。Linux 目标的 `gtk3-macros` 和 `glib-macros` 在编译时使用它，Apple Silicon 构建没有使用这两个宏包。[RUSTSEC-2024-0370](https://rustsec.org/advisories/RUSTSEC-2024-0370.html)
- **`chrono 0.4.45`** 已停止维护。它是 `tauri-utils` 所用的 `serde_with` 的可选依赖。BrewDesk 没有启用相应的日期时间功能，因此 Cargo 保留了锁文件条目，构建应用时不会编译 `chrono`。[RUSTSEC-2026-0543](https://rustsec.org/advisories/RUSTSEC-2026-0543.html)

可在仓库根目录用以下命令复核发布目标的普通依赖和构建依赖。去掉 `--all-features` 可查看默认配置，将目标换为 `x86_64-unknown-linux-gnu` 可对照 GTK 依赖链。

```sh
cargo tree --locked --manifest-path src-tauri/Cargo.toml \
  --target aarch64-apple-darwin --all-features --edges normal,build
```

本次保留 Tauri 2.12.5。升级到 2.13 会同时更换 GTK、WebKitGTK 和窗口组件，适合随框架升级单独验证。如果新增 Linux 构建，或启用 `serde_with` 的 `chrono` 功能，需要重新评估对应警告。[Tauri 2.13 发布说明](https://github.com/tauri-apps/tauri/releases/tag/tauri-v2.13.0)

## alpha.2 验证记录

2026 年 11 月的功能改动对应 [ec1e933](https://github.com/Tsing-duan/brewdesk-homebrew/commit/ec1e9330229ca53025ddb95652406b81e3e56286)。发布提交另更新了文档和两张截图。两个提交的 CI 均在 macOS 26 上运行。[实现提交 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/42214098425) · [发布提交 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/42218921028)

| 检查 | 发布时的结果 |
| --- | --- |
| 前端和 Rust 测试 | 前端 35 项、Rust 43 项通过，无跳过、忽略或过滤的测试。 |
| 源码和构建 | TypeScript、Vite、Rust 格式、Clippy、shell 脚本和 CI 配置检查通过。构建产物和 Tauri 生成文件位于仓库外。 |
| Mac 应用 | 生成 arm64 应用，核对了 Info.plist、可执行文件架构和本机临时签名。 |
| 凭据扫描 | 先用测试样本确认扫描器能检出预期内容，再检查公开源码和完整 Git 历史。 |
| 依赖 | 当时的 npm 和 RustSec 审计均未列出已知漏洞。RustSec 另报两条警告，涉及停止维护的 `proc-macro-error` 1.0.4（RUSTSEC-2024-0370）和 `glib` 0.18.5 的内存安全问题（RUSTSEC-2024-0429）。[维护说明](MAINTENANCE_2026-11.md) |

### 界面与实际运行

- 浏览器预览用模拟数据检查了搜索、从详情返回列表和设置页，窗口宽度为 1053、1440 和 390 CSS 像素。
- 2026-11-06，在运行 macOS 27.0.1 的 Apple Silicon Mac 上启动了该提交构建的应用，截取搜索页和设置页。截图经检查和元数据清理后公开。[素材来源及哈希](ASSET_SOURCES.md) · [截图方法](screenshots/CAPTURE_GUIDE.md)
- 尚待实机验证的项目包括真实批量升级、升级后各应用能否启动、macOS 是否再次请求隐私权限，以及完整的 VoiceOver 操作、对比度和交互状态。公开安装包仍需完成许可整理、Developer ID 签名、公证和单独的发布批准。[第三方声明](../NOTICE.md)

## 早期版本

首版发布准备阶段采用的最低测试数是前端 16 项、Rust 30 项。alpha.1 发布时实际通过前端 18 项、Rust 34 项。[首版审计摘要](AUDIT_SUMMARY.md)
