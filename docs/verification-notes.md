# alpha.2 验证记录

2026 年 11 月的功能改动对应 [ec1e933](https://github.com/Tsing-duan/brewdesk-homebrew/commit/ec1e9330229ca53025ddb95652406b81e3e56286)。发布提交另更新了文档和两张截图。两个提交的 CI 均在 macOS 26 上运行。[实现提交 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/42214098425) · [发布提交 CI](https://github.com/Tsing-duan/brewdesk-homebrew/actions/runs/42218921028)

| 检查 | 发布时的结果 |
| --- | --- |
| 前端和 Rust 测试 | 前端 35 项、Rust 43 项通过，无跳过、忽略或过滤的测试。 |
| 源码和构建 | TypeScript、Vite、Rust 格式、Clippy、shell 脚本和 CI 配置检查通过。构建产物和 Tauri 生成文件位于仓库外。 |
| Mac 应用 | 生成 arm64 应用，核对了 Info.plist、可执行文件架构和本机临时签名。 |
| 凭据扫描 | 先用测试样本确认扫描器能检出预期内容，再检查公开源码和完整 Git 历史。 |
| 依赖 | 当时的 npm 和 RustSec 审计均未列出已知漏洞。RustSec 另报两条警告，涉及停止维护的 `proc-macro-error` 1.0.4（RUSTSEC-2024-0370）和 `glib` 0.18.5 的内存安全问题（RUSTSEC-2024-0429）。[维护说明](MAINTENANCE_2026-11.md) |

## 界面与实际运行

- 浏览器预览用模拟数据检查了搜索、从详情返回列表和设置页，窗口宽度为 1053、1440 和 390 CSS 像素。
- 2026-11-06，在运行 macOS 27.0.1 的 Apple Silicon Mac 上启动了该提交构建的应用，截取搜索页和设置页。截图经检查和元数据清理后公开。[素材来源及哈希](ASSET_SOURCES.md) · [截图方法](screenshots/CAPTURE_GUIDE.md)
- 尚待实机验证的项目包括真实批量升级、升级后各应用能否启动、macOS 是否再次请求隐私权限，以及完整的 VoiceOver 操作、对比度和交互状态。公开安装包仍需完成许可整理、Developer ID 签名、公证和单独的发布批准。[第三方声明](../NOTICE.md)

## 早期版本

首版发布准备阶段采用的最低测试数是前端 16 项、Rust 30 项。alpha.1 发布时实际通过前端 18 项、Rust 34 项。[首版审计摘要](AUDIT_SUMMARY.md)
