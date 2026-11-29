# BrewDesk

[English](README.en.md)

BrewDesk 给 Homebrew 加了一个中文桌面界面。想找一款软件时，可以直接搜中文名或用途；找到后，先看 Homebrew 会执行哪条命令，再决定要不要安装。

**目前只发布源码，需要在 Apple Silicon Mac 上自行构建。** [构建 BrewDesk.app](docs/development.md) · [下载 alpha.2 源码](https://github.com/Tsing-duan/brewdesk-homebrew/releases/tag/v0.1.0-alpha.2)

## 从搜索到安装

在搜索框里输入软件名，也可以试试「浏览器」「代码编辑器」这些关键词。点开结果就能看版本和依赖。Homebrew 把软件分为两类：Formula 通常是命令行工具或库，Cask 常见的是 Mac 图形应用。

![BrewDesk 搜索页，搜索框下方列出了可试用的中文关键词](docs/screenshots/brewdesk-search.png)

安装、卸载、升级和修复前都能预览命令。开始后可以查看进度和 Homebrew 的输出。如果目标位置已经有一个应用，而 BrewDesk 无法确认它由 Homebrew 管理，界面会提示可能的冲突。

想知道哪些软件可以升级，打开更新列表即可。多个操作会排队依次运行；从软件详情返回时，列表会停在刚才的位置。

## 下载线路

设置页可以查看 Homebrew 状态，选择自动、系统代理、直连或镜像。选择只影响 BrewDesk 发起的任务，系统和终端沿用原来的配置。遇到某个软件下载失败时，可以先查看任务输出，确认是哪个下载站连接失败。[下载线路说明](docs/NETWORK_ROUTING.md)

![BrewDesk 设置页，上方显示 Homebrew 状态和可选下载线路](docs/screenshots/brewdesk-settings.png)

## 运行环境与隐私

- alpha.2 在 Apple Silicon、macOS 26 环境完成构建与自动检查。上面两张图拍自运行 macOS 27.0.1 的 Apple Silicon Mac。真实批量升级和更新后的权限提示仍待验证。[已知限制](docs/KNOWN_LIMITATIONS.md)
- BrewDesk 无需账号，不收集使用统计，也不上传已安装的软件清单。安装 Homebrew 时如需输入管理员密码，会打开 macOS 终端，密码不会交给 BrewDesk。

## 反馈与参与

[报告故障或提建议](SUPPORT.md) · [私下报告安全问题](SECURITY.md) · [贡献指南](CONTRIBUTING.md) · [版本记录](CHANGELOG.md) · [后续计划](docs/ROADMAP.md)

BrewDesk 是独立项目，与 Homebrew 官方无隶属关系。源码采用 [MIT 许可证](LICENSE)。第三方依赖和项目图标的来源见[第三方声明](NOTICE.md)与[素材说明](docs/ASSET_SOURCES.md)。
