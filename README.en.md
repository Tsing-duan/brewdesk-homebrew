# BrewDesk

[简体中文](README.md)

BrewDesk is a Mac app for people who use Homebrew in Chinese. Search for a tool or app by name or by a Chinese keyword, inspect its dependencies, and see the Homebrew command before you run it.

**BrewDesk is available as source only.** To try it on an Apple Silicon Mac, [build BrewDesk.app](docs/development.en.md) or [get the alpha.2 source archive](https://github.com/Tsing-duan/brewdesk-homebrew/releases/tag/v0.1.0-alpha.2).

## Find and manage software

Try a package name or a Chinese search term such as 浏览器 (browser). Open a result to see its version and dependencies. Results include both formulae, typically command-line tools and libraries, and casks, often Mac apps.

![BrewDesk search field with suggested Chinese search terms](docs/screenshots/brewdesk-search.png)

You can preview the command for an install, removal, upgrade, or repair and follow Homebrew’s output as it runs. If an app already occupies the destination and BrewDesk can’t confirm that Homebrew manages it, you’ll see a conflict warning.

The updates list shows which packages have newer versions. Operations run one at a time. When you return from a package’s details, the list remembers your place.

## Download settings

Settings shows your Homebrew installation and lets you choose automatic routing, the system proxy, a direct connection, or a mirror. Your choice applies only to tasks started by BrewDesk. If a download fails, the task output can help you identify the host involved. [How download routing works](docs/NETWORK_ROUTING.md)

![BrewDesk settings showing Homebrew status and download options](docs/screenshots/brewdesk-settings.png)

## Platform and privacy

- The alpha.2 build and automated checks ran on Apple Silicon with macOS 26. The screenshots above were taken on an Apple Silicon Mac running macOS 27.0.1. Bulk upgrades on a live installation and post-upgrade permission prompts still need testing. [Known limitations](docs/KNOWN_LIMITATIONS.md)
- BrewDesk has no account system or usage analytics and does not upload your software inventory. If installing Homebrew requires an administrator password, you enter it in macOS Terminal.

## Feedback and contributing

[Report a bug or suggest a feature](SUPPORT.md) · [Report a vulnerability privately](SECURITY.md) · [Contribute](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Roadmap](docs/ROADMAP.md)

BrewDesk is an independent project unaffiliated with Homebrew. The source is [MIT-licensed](LICENSE). See the [third-party notices](NOTICE.md) and [asset credits](docs/ASSET_SOURCES.md) for dependencies and artwork.
