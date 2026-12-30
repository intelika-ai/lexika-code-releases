# Lexika Code

Lexika Code is an app for running coding agents such as Claude Code and Codex on your own computer. You can use it from the desktop app, a browser, or the command line.

This repository is for downloads and bug reports. The source code is not public.

## Download

Get the [latest stable desktop release](https://github.com/intelika-ai/lexika-code-releases/releases/latest) and choose the installer for your computer.

| System | Download |
| --- | --- |
| macOS on Apple silicon | `.dmg` |
| Windows x64 | `.exe` |
| Linux x64 | `.AppImage` or `.deb` |

If you installed an earlier build without an update feed, install the latest stable release once. The desktop app checks for new stable versions automatically and asks before downloading and installing them. The `.yml` and `.blockmap` files are for the updater.

The standalone command-line installers require CLI archives, which are not included in these desktop releases.

The `t3` package on npm is T3 Code, a different app. Do not use `npx t3` to install Lexika Code.

## Report a bug

[Open a bug report](https://github.com/intelika-ai/lexika-code-releases/issues/new?template=bug_report.yml). Search the [existing issues](https://github.com/intelika-ai/lexika-code-releases/issues) first, in case someone has already reported it.

Issues are public. Remove passwords, API keys, private code, and personal details from anything you paste or attach.

## Credits

Lexika Code is built on [T3 Code](https://github.com/pingdotgg/t3code) by T3 Tools Inc. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md). T3 Tools Inc. does not support Lexika Code, so please report problems here and not in their repository.
