# 从源码构建 BrewDesk.app

[English](development.en.md)

## 准备环境

在 Apple Silicon Mac 上准备 Node.js 24、npm 11、rustup，以及带 Swift 编译器和 macOS 26 SDK 的 Xcode 开发工具。项目使用的 Rust 版本和组件列在 [rust-toolchain.toml](../rust-toolchain.toml) 中，rustup 会在项目目录内选用它们。Tauri CLI 随项目依赖安装。

下载 [alpha.2 源码](https://github.com/Tsing-duan/brewdesk-homebrew/releases/tag/v0.1.0-alpha.2) 并解压，或克隆仓库。在终端进入含有 `package.json` 的目录。下面的命令会创建一个只有当前用户能访问的构建目录，位置在仓库外。

```sh
export PUBLIC_BUILD_ROOT="$HOME/Library/Caches/BrewDesk-source-build"
install -d -m 700 "$PUBLIC_BUILD_ROOT"
npm ci && npm run app:build
```

## 打开应用

构建成功后，最后一行以 `SOURCE_BUILD_VERIFIED_APP=` 开头，等号右侧是这次生成的 `BrewDesk.app` 的完整路径。在访达中按 ⇧⌘G，粘贴该路径并按回车，再打开应用。需要长期使用时，可先把它从缓存目录复制到自己选择的位置。

脚本会检查应用标识、处理器架构和本机临时签名。公开版本目前只有源码，尚未提供经过 Developer ID 签名和 Apple 公证的安装包。

## 修改代码后怎么检查

在同一个终端里按改动选择相应检查。单独运行 `npm run build` 只生成网页资源；需要检查桌面应用时，请运行上面的 `npm run app:build`。

```sh
export CARGO_TARGET_DIR="$PUBLIC_BUILD_ROOT/cargo-target"
npm test
npm run test:rust-output-boundary
cargo fmt --check --manifest-path src-tauri/Cargo.toml
cargo test --locked --manifest-path src-tauri/Cargo.toml --all-targets --all-features
cargo clippy --locked --manifest-path src-tauri/Cargo.toml --all-targets --all-features -- -D warnings
```

Rust、Swift 和 Tauri 的构建产物应留在仓库外。提交改动前可查看[贡献指南](../CONTRIBUTING.md)和[完整 CI 步骤](../.github/workflows/ci.yml)。
