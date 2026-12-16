# Lexika Code

Lexika Code is an app for running coding agents such as Claude Code and Codex on your own computer. You can use it from the desktop app, a browser, or the command line.

This repository is for downloads and bug reports. The source code is not public.

## Download

**There are no releases yet.** When the first one is out, you will find it on the [Releases page](https://github.com/intelika-ai/lexika-code-releases/releases), and the commands below will start working.

Install the `t3` command on macOS or Linux:

```sh
curl -fsSL https://raw.githubusercontent.com/intelika-ai/lexika-code-releases/main/install.sh | sh
```

On Windows, in PowerShell:

```powershell
irm https://raw.githubusercontent.com/intelika-ai/lexika-code-releases/main/install.ps1 | iex
```

Both scripts check the download against the checksums published with the release. Run `t3 update` to update later.

The `t3` package on npm is T3 Code, a different app. Do not use `npx t3` to install Lexika Code.

## Report a bug

[Open a bug report](https://github.com/intelika-ai/lexika-code-releases/issues/new?template=bug_report.yml). Search the [existing issues](https://github.com/intelika-ai/lexika-code-releases/issues) first, in case someone has already reported it.

Issues are public. Remove passwords, API keys, private code, and personal details from anything you paste or attach.

## Credits

Lexika Code is built on [T3 Code](https://github.com/pingdotgg/t3code) by T3 Tools Inc. See [THIRD_PARTY_NOTICES.md](./THIRD_PARTY_NOTICES.md). T3 Tools Inc. does not support Lexika Code, so please report problems here and not in their repository.
