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

> **Note:** Unofficial fork of [Prism Launcher](https://github.com/PrismLauncher/PrismLauncher), not endorsed by or affiliated with the Prism Launcher project.

## Fork changes

- Tracks upstream **develop**, not stable.
- **Windows x64 MSVC only**, no Linux, macOS, MinGW or arm64; builds target x86-64-v3 (AVX2, roughly 2013 or newer CPUs).
- **Release builds only**: no Debug artifacts, no tests. LTO, aggressive inlining, fast math, control flow guard, dead-code elimination, hidden symbols, stripped binaries.
- **Qt 6.12.1**; CI runs on Windows Server 2022 with Visual Studio 2022, build actions pinned to commit shas, caches for sccache, vcpkg and Qt downloads.
- **Offline accounts** need only a username, with no Microsoft login anywhere, including game file downloads.
- **Daily upstream sync**: upstream develop is merged and pushed; conflicts abort the merge and open a tracking issue.
- **Nightly builds**: the rolling [nightly release](../../releases/tag/nightly) rebuilds on every push to develop and on demand, attaching the Windows installer and portable zip with SHA-256 hashes in the release notes.

## Installation

No stable releases: grab the latest from the rolling [nightly release](../../releases/tag/nightly), or per-commit artifacts from [GitHub Actions](../../actions).

## License [![License](https://img.shields.io/github/license/Mitra-88/PrismLauncher?label=License&logo=gnu&color=C4282D)](LICENSE)

Launcher code is GPL-3.0-only; the logo and related assets are CC BY-SA 4.0.
