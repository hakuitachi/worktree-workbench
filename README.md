[English](README.md) | [简体中文](README.zh-CN.md)

# Worktree Workbench

**Every git worktree in one IntelliJ tool window** — branch, path, dirty counts, and ahead/behind — plus one-click Claude Code and Codex terminals scoped to a worktree (Pro).

[![Release](https://img.shields.io/github/v/release/hakuitachi/worktree-workbench?label=release&color=2E7D57)](https://github.com/hakuitachi/worktree-workbench/releases/latest)
[![IDEs](https://img.shields.io/badge/IntelliJ%20IDEA%20%C2%B7%20PyCharm-2024.2%2B-1F4A36)](https://jetbrains-workbench.vercel.app/worktree-workbench/)
[![Pro](https://img.shields.io/badge/Pro-%2429%20one--time-F0C14A)](https://www.creem.io/payment/prod_4NhPAhmVzo1Cr5J1MEPYFx)

![Worktree Workbench demo: worktree list with branch and dirty status, creating a feature worktree, a Claude Code terminal scoped to it, and the safe-remove check](assets/demo.gif)

<p align="center">
  <a href="https://github.com/hakuitachi/worktree-workbench/releases/download/v0.2.1/worktree-workbench-0.2.1.zip"><b>⬇ Download Free Core (v0.2.1 ZIP)</b></a>
  &nbsp;·&nbsp;
  <a href="https://www.creem.io/payment/prod_4NhPAhmVzo1Cr5J1MEPYFx"><b>★ Upgrade to Pro — $29 one-time</b></a>
  &nbsp;·&nbsp;
  <a href="https://jetbrains-workbench.vercel.app/"><b>🌐 Official Website</b></a>
</p>

Worktree Workbench is a plugin for IntelliJ IDEA, PyCharm, and other IntelliJ-based IDEs, version 2024.2 and newer. It reads local git state. It does not include telemetry.

The demo is an illustration of the workflow. Creating worktrees and agent terminals are Pro features; the list, opening a worktree, safe removal, and the read-only inspector are in the free core.

## Free core and Pro

| Feature | Free core | Pro · $29 one-time |
|---|---|---|
| List worktrees with branch, path, dirty counts, and ahead/behind | Included | Included |
| Open a worktree in a new IDE window | Included | Included |
| Safe remove, with dirty counts and confirmation | Included | Included |
| Read-only status and diff inspector | Included | Included |
| Create a worktree, with validation and default paths | — | Included |
| Prune stale worktree entries | — | Included |
| Agent terminals for Claude Code, Codex, aider, or a custom command | — | Included |
| Batch status refresh | — | Included |
| Custom command presets | — | Included |

Pro is a one-time license, not a subscription. [Buy Worktree Workbench Pro](https://www.creem.io/payment/prod_4NhPAhmVzo1Cr5J1MEPYFx).

Product page: [https://jetbrains-workbench.vercel.app/worktree-workbench/](https://jetbrains-workbench.vercel.app/worktree-workbench/)

## Install Plugin from Disk

1. Download [`worktree-workbench-0.2.1.zip`](https://github.com/hakuitachi/worktree-workbench/releases/download/v0.2.1/worktree-workbench-0.2.1.zip) from the [v0.2.1 release](https://github.com/hakuitachi/worktree-workbench/releases/tag/v0.2.1). Do not unpack the zip.
2. Open **Settings** (on macOS, **Preferences**) and go to **Plugins**.
3. Click the gear icon, choose **Install Plugin from Disk…**, and select the zip.
4. Restart the IDE when prompted.

Path: Settings → Plugins → Gear → Install Plugin from Disk.

Activate Pro under **Settings → Tools → Worktree Workbench Pro License**. You can activate, validate, or deactivate the key on this IDE.

## Install from the custom plugin repository

If you want the IDE to offer installs and updates, add the custom plugin repository yourself:

1. Open **Settings** (on macOS, **Preferences**) and go to **Plugins**.
2. Click the gear icon and choose **Manage Plugin Repositories…**.
3. Click **+**, add `https://jetbrains-workbench.vercel.app/updatePlugins.xml`, and confirm.
4. On the **Marketplace** tab, search for Worktree Workbench and install or update it. Restart the IDE when prompted.

Path: Settings → Plugins → Gear → Manage Plugin Repositories. The plugin does not add this repository for you.

## Requirements

- git on your `PATH`.
- AI agent CLIs (`claude`, `codex`, `aider`) are optional and not bundled. The plugin runs the command you configure.
- Agent tabs use the IDE Terminal plugin when it is available. If it is not, configure an external terminal command.

## Preview

![Worktree Workbench tool window listing a main worktree and linked worktrees](assets/01-workbench-overview.png)

![Strict validation, safe removal, and the read-only status inspector](assets/02-safety-and-workflow.png)

![Local git architecture of Worktree Workbench](assets/03-architecture-local-first.png)

Git commands stay local. The plugin itself makes network calls only for Pro license activation, validation, and deactivation against `https://api.creem.io/v1/client/licenses/`. The license key is stored in the IntelliJ PasswordSafe. The plugin does not check for updates and does not change IDE plugin-repository settings. If you add the custom plugin repository yourself, the IDE, not the plugin, requests `https://jetbrains-workbench.vercel.app/updatePlugins.xml` and may download the plugin zip from GitHub Releases. See the [privacy page](https://jetbrains-workbench.vercel.app/privacy/).

## Also

- [Sheet Bench](https://github.com/hakuitachi/sheet-bench) — Excel `.xlsx` and `.xlsm` workbooks in the IDE. [Product page](https://jetbrains-workbench.vercel.app/sheet-bench/).
- [Official Website](https://jetbrains-workbench.vercel.app/)
- [LabBench Index](https://labbench-index.vercel.app)
- [Draft & Ledger](https://draftledger.store)
