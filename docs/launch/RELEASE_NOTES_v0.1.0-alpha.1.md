# BrewDesk v0.1.0-alpha.1 · 首个公开源码版

这是 BrewDesk 的首个公开版本。可以用中文搜索 Homebrew 软件，查看已安装的版本和依赖，在安装、卸载或升级前预览命令。目标位置已有其他来源的应用时，BrewDesk 会提示可能的冲突。下载时可为当前任务选择代理、直连或镜像。

**下载项只有源码。** Assets 里的 ZIP 和 tar.gz 都需要解压后自行构建。在 Apple Silicon Mac 上准备好[这个版本的构建环境](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.1/README.md#source-verification)，设置好 `PUBLIC_BUILD_ROOT` 并安装依赖后，运行 `npm run app:build` 生成桌面应用。

该版本在 Apple Silicon、macOS 26 上构建。发布时有 18 项前端测试、34 项 Rust 测试通过。Intel 和 macOS 14/15 未经验证，项目未提供经过 Developer ID 签名和 Apple 公证的安装包。[首版检查记录](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.1/docs/AUDIT_SUMMARY.md) · [首版已知限制](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.1/docs/KNOWN_LIMITATIONS.md)

BrewDesk 是独立项目，与 Homebrew 官方无隶属关系。源码采用 [MIT 许可证](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.1/LICENSE)，第三方依赖见[许可声明](https://github.com/Tsing-duan/brewdesk-homebrew/blob/v0.1.0-alpha.1/NOTICE.md)。
