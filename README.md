<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="/program_info/org.prismlauncher.PrismLauncher.logo-darkmode.svg">
  <source media="(prefers-color-scheme: light)" srcset="/program_info/org.prismlauncher.PrismLauncher.logo.svg">
  <img alt="Prism Launcher" src="/program_info/org.prismlauncher.PrismLauncher.logo.svg" width="40%">
</picture>
</p>

<p align="center">
  Prism Launcher is a custom launcher for Minecraft that allows you to easily manage multiple installations of Minecraft at once.<br />
</p>

> **Note:** This repository is an unofficial fork of [Prism Launcher](https://github.com/PrismLauncher/PrismLauncher) and is not endorsed by or affiliated with the Prism Launcher project.

## Changes in this fork

- Based on the latest **develop** branch changes, not the stable release.
- **Nightly builds**: the rolling [nightly release](../../releases/tag/nightly) is rebuilt on every push to develop (including the daily upstream merge) and on demand from the Actions tab, attaching the Windows installer and portable build with SHA-256 checksums in the release notes as soon as it finishes building.
- **Offline mode without a Microsoft account**: add an offline account with just a username and play, no Microsoft login needed anywhere, including downloading the game files.
- **Automated daily sync with upstream**: upstream develop is merged automatically and pushed; on conflict the merge is aborted and a tracking issue is opened for a human or an AI agent to fix.
- **Release builds only**: CI never produces Debug artifacts and never compiles tests.
- **Windows only**: CI builds Windows MSVC x64 only. Linux, macOS, MinGW-w64 and all arm64 builds are dropped.
- **x86-64-v3** on Windows, so builds need an AVX2-era CPU (roughly 2013 or newer).
- **Compiler optimization and binary size flags**: whole program optimization and LTO, aggressive inlining, fast floating point, control flow guard, dead code elimination, hidden symbol visibility and stripped release binaries.
- **Newest stable Qt**, currently **6.12.1**, pinned once.
- **Runner images**: Windows Server 2022 with Visual Studio 2022; the build workflow's GitHub Actions are pinned to exact commit shas.
- **CI caching** for compiler output (sccache), vcpkg dependencies and Qt downloads.
- Trimmed this README down to the essentials.

## Installation

This fork is built from develop, so there are no stable releases. Download the latest build from the rolling [nightly release](../../releases/tag/nightly), or grab per-commit artifacts from the [GitHub Actions](../../actions) tab.

## License [![License](https://img.shields.io/github/license/Mitra-88/PrismLauncher?label=License&logo=gnu&color=C4282D)](LICENSE)

All launcher code is available under the GPL-3.0-only license.

The logo and related assets are under the CC BY-SA 4.0 license.
