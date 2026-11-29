# How BrewDesk works

BrewDesk runs on the Mac. React renders the interface in a Tauri 2 window, Rust talks to Homebrew, and two Swift helpers handle local translation and its setup.

## From a click to a Homebrew command

1. The interface requests an operation through the typed bridge in [brewApi.ts](../src/brewApi.ts). A browser preview uses mock data when the Tauri runtime is absent.
2. The Rust backend checks the action and package name, then builds the executable and its argument list. It chooses a download route and passes the corresponding environment to the child process.
3. A single worker runs installs, removals, upgrades, and repairs in order. Read-only requests such as searches can run concurrently. Cancelling queued work removes it from the queue. Cancelling active work targets the running process.
4. The interface receives progress events and command output. Package details and cached Homebrew metadata stay on the Mac.

For casks that install apps, BrewDesk checks the destination and available installation records before proceeding. Some installers leave too little information to identify an existing app’s origin. [Security model](SECURITY_MODEL.md)

## Desktop build

The build compiles the Swift helpers, web frontend, and Rust backend outside the checkout. It bundles them into the Mac app, then checks its Info.plist, executable architecture, and local signature. [Build instructions](development.en.md)
