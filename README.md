# Worktree Workbench

Every git worktree in one IntelliJ tool window — branch, path, dirty counts, and ahead/behind — with a free core and a one-time Pro license.

![Worktree Workbench tool window listing a main worktree and linked worktrees](assets/01-workbench-overview.png)

Worktree Workbench is a plugin for IntelliJ IDEA, PyCharm, and other IntelliJ-based IDEs, version 2024.2 and newer. It reads local git state. It does not include telemetry.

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

1. Download `worktree-workbench-0.2.0.zip` from the [latest release](https://github.com/hakuitachi/worktree-workbench/releases/latest). Do not unpack the zip.
2. Open **Settings** (on macOS, **Preferences**) and go to **Plugins**.
3. Click the gear icon, choose **Install Plugin from Disk…**, and select the zip.
4. Restart the IDE when prompted.

Path: Settings → Plugins → Gear → Install Plugin from Disk.

Activate Pro under **Settings → Tools → Worktree Workbench Pro License**. You can activate, validate, or deactivate the key on this IDE.

## Requirements

- git on your `PATH`.
- AI agent CLIs (`claude`, `codex`, `aider`) are optional and not bundled. The plugin runs the command you configure.
- Agent tabs use the IDE Terminal plugin when it is available. If it is not, configure an external terminal command.

## Preview

![Strict validation, safe removal, and the read-only status inspector](assets/02-safety-and-workflow.png)

![Local git architecture of Worktree Workbench](assets/03-architecture-local-first.png)

Git commands stay local. In 0.2.0, the only network calls are Pro license activation, validation, and deactivation against `https://api.creem.io/v1/client/licenses/`. The license key is stored in the IntelliJ PasswordSafe. See the [privacy page](https://jetbrains-workbench.vercel.app/privacy/).

## Also

- [Sheet Bench](https://jetbrains-workbench.vercel.app/sheet-bench/) — Excel `.xlsx` and `.xlsm` workbooks in the IDE.
- [LabBench Index](https://labbench-index.vercel.app)
- [Draft & Ledger](https://draftledger.store)
