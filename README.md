![Dynex Codespaces starter for computing on Dynex](assets/dynex-wallet-desktop-dnx-self-custody-app-banner.png)

# Dynex Codespaces

A ready GitHub Codespace for computing on the Dynex neuromorphic platform. The downloads below are the companion Dynex Wallet desktop app.

<p align="center"><a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.2.3

<p align="center"><a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-windows-v2.2.3.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-macos-v2.2.3.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-linux-x64-v2.2.3.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`dynex-wallet-windows-v2.2.3.exe`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-windows-v2.2.3.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`dynex-wallet-macos-v2.2.3.dmg`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-macos-v2.2.3.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`dynex-wallet-linux-x64-v2.2.3.zip`](https://github.com/Dynex-project/Dynex-Desktop-Wallet/releases/latest/download/dynex-wallet-linux-x64-v2.2.3.zip) |


## What this repository does

This repository is a template. Open it as a Codespace and you land in a configured environment with Python, the Dynex SDK and a notebook ready to run, so the first computation happens in a browser tab instead of after an afternoon of installing packages. There is no local setup step: the container definition in the repository installs what the notebook needs, and the notebook talks to the Dynex platform from inside the container.

The workspace is built around one idea, that the fastest way to understand a computing platform is to run something small on it. The starting notebook sends a first problem to Dynex and prints the result, with the imports and the client configuration already in place. From there the same notebook is the place to try a change: a different problem formulation, a larger variable count, a circuit instead of a model. The container is disposable, so a broken experiment costs nothing but a reload.

Because it runs on GitHub infrastructure, the Codespace works from machines that cannot install software at all: a managed laptop, a tablet, a machine that is not yours. That is the practical reason the template exists. It is also a good way to hand someone a working Dynex environment without asking them to trust a download. The environment matches the revision you opened, so two people running the same commit see the same package versions.

## Who uses it

New users use it to decide whether the platform does what they need before installing anything locally. Developers use it for quick experiments and for reproducing a problem that someone reported, since the environment is identical for everyone who opens the template.

Teachers and workshop organisers use it because it removes the setup step from the room. Everyone opens the same template, everyone sees the same notebook, and the first twenty minutes go to the material rather than to pip errors.

Teams use it as a starting point for their own prototypes. Fork the template, keep the container definition, replace the notebook, and the result is a reproducible environment for a Dynex workload that anyone on the team can open.

## Setup

Open the repository and choose to use it as a template, then open the new repository in a Codespace. Wait for the container to finish building, which happens once per Codespace and takes a few minutes the first time.

Then open the notebook in the `notebooks` folder and run the cells in order. The first cell imports the SDK and creates the client; the following cells build a small problem, send it, and print the result. If a cell fails on the first run, re-run it once, since the SDK client can take a moment to reach the platform.

To use your own Dynex account configuration, set it in the Codespace environment rather than in the notebook, so it never lands in a committed file. Codespaces secrets are the right place for anything private, and the notebook reads the configuration from the environment.

To stop the environment, shut the Codespace down. Nothing in the repository depends on state that survives a restart, which is why a fresh Codespace is always a clean starting point.

## Limits of the container

A Codespace is a development machine, not a wallet. It holds no wallet file, no chain data and no reason to keep a recovery seed, and none of those things belong in a container that can be rebuilt from scratch. Keep the wallet on your own computer and use the Codespace for computation on the platform.

The container is disposable by design, so anything uncommitted is lost when it stops. Commit the notebooks you want to keep to your fork, and put account configuration in Codespaces secrets rather than in a cell that might be shared. Free hours for Codespaces are limited, so stop the environment when you are done instead of leaving it idle, and the next session starts from the same clean state as the first one.

## Contents

- `.devcontainer`, the container definition that installs Python and the Dynex SDK, plus the icon shown for the template.
- `notebooks/Dynex_hello_world.ipynb`, the starting notebook that runs a first computation on Dynex.
- The README material that explains how to open the template and what to run first.

## Documentation and license

The [SDK getting started guide](https://github.com/Dynex-project/Dynex-Wallet-Docs/blob/HEAD/docs/dynexsdk-getting-started.md) covers the same workflow outside a Codespace, and the [DynexSDK repository](https://github.com/Dynex-project/DynexSDK) holds the reference package the notebook imports. Coins and wallet work belong in the desktop wallet published in the [main repository](https://github.com/Dynex-project/Dynex-Desktop-Wallet). This repository is released under the MIT license.
