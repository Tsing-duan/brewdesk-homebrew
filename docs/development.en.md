# Build BrewDesk.app from source

[简体中文](development.md)

On an Apple Silicon Mac, install Node.js 24, npm 11, rustup, and Xcode developer tools with Swift and the macOS 26 SDK. In the project directory, rustup selects the toolchain and components listed in [rust-toolchain.toml](../rust-toolchain.toml). The project installs its own Tauri CLI.

Extract the [alpha.2 source archive](https://github.com/Tsing-duan/brewdesk-homebrew/releases/tag/v0.1.0-alpha.2) or clone the repository. In Terminal, go to the directory containing `package.json`. The following commands create a private build directory outside the checkout and build the Mac app.

```sh
export PUBLIC_BUILD_ROOT="$HOME/Library/Caches/BrewDesk-source-build"
install -d -m 700 "$PUBLIC_BUILD_ROOT"
npm ci && npm run app:build
```

The last line of a successful build starts with `SOURCE_BUILD_VERIFIED_APP=`. Copy the path after the equals sign. In Finder, press Shift–Command–G, paste the path, press Return, and open the app. To keep the build, copy it out of the cache directory.

The build script checks the bundle identifier, architecture, and local ad-hoc signature. There is no Developer ID–signed or notarized installer.

## Developer checks

Run the checks relevant to your change in the same terminal session. `npm run build` builds the web frontend. Use `npm run app:build` to build the desktop app.

```sh
export CARGO_TARGET_DIR="$PUBLIC_BUILD_ROOT/cargo-target"
npm test
npm run test:rust-output-boundary
cargo fmt --check --manifest-path src-tauri/Cargo.toml
cargo test --locked --manifest-path src-tauri/Cargo.toml --all-targets --all-features
cargo clippy --locked --manifest-path src-tauri/Cargo.toml --all-targets --all-features -- -D warnings
```

See the [contributing guide](../CONTRIBUTING.md) and [CI workflow](../.github/workflows/ci.yml) for the remaining checks.
