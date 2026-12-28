[English](README.md) | [简体中文](README.zh-CN.md)

# Worktree Workbench

**在一个 IntelliJ 工具窗口里查看 git worktree**：分支、路径、未提交改动数量和领先/落后提交数。Pro 还可以为某个 worktree 打开 Claude Code、Codex 等终端。

披露：本插件由作者发布。

[![Release](https://img.shields.io/github/v/release/hakuitachi/worktree-workbench?label=release&color=2E7D57)](https://github.com/hakuitachi/worktree-workbench/releases/latest)

![真实的 Worktree Workbench 工具窗口，列出三个 worktree、路径和未提交改动数量](https://raw.githubusercontent.com/hakuitachi/jetbrains-workbench/main/assets/tutorials/worktree-workbench-toolwindow-cropped.png)

适用于 IntelliJ IDEA、PyCharm 和其他 IntelliJ 平台 IDE，2024.2 及以上。插件读取本地 git 状态，没有遥测。当前版本 **0.2.1**。尚未上架 JetBrains Marketplace。本仓库包含 README 和发布文件，不包含源码。

上面的截图是真实 IDE 工具窗口。下面的 GIF 是流程示意，不是实时录屏。创建 worktree 和 agent 终端属于 Pro。

![Worktree Workbench 流程示意](assets/demo.gif)

IntelliJ IDEA 在仓库已有多个 worktree 时，Git 工具窗口里会有 Worktrees 标签。这个插件另外列出脏文件计数和领先/落后。

## 免费核心和 Pro

| 功能 | 免费核心 | Pro · 一次性 $29 |
|---|---|---|
| 列出分支、路径、未提交改动数量和领先/落后 | 包含 | 包含 |
| 在新的 IDE 窗口打开某个 worktree | 包含 | 包含 |
| 安全移除，显示未提交改动数量并要求确认 | 包含 | 包含 |
| 只读的状态和 diff 检查 | 包含 | 包含 |
| 创建 worktree | — | 包含 |
| 清理失效的 worktree 记录 | — | 包含 |
| 为 Claude Code、Codex、aider 或自定义命令打开终端 | — | 包含 |
| 批量刷新状态 | — | 包含 |
| 自定义命令预设 | — | 包含 |

Pro 是一次性许可证，不是订阅。[购买 Worktree Workbench Pro](https://www.creem.io/payment/prod_4NhPAhmVzo1Cr5J1MEPYFx)。

产品页：[https://jetbrains-workbench.vercel.app/worktree-workbench/](https://jetbrains-workbench.vercel.app/worktree-workbench/)

## 通过自定义插件仓库安装

1. 打开 **Settings**（macOS 上是 **Preferences**），进入 **Plugins**。
2. 点击齿轮图标，选择 **Manage Plugin Repositories…**。
3. 点击 **+**，添加 `https://jetbrains-workbench.vercel.app/updatePlugins.xml` 并确认。
4. 在 **Marketplace** 标签页搜索 Worktree Workbench，安装或更新。按提示重启 IDE。

插件不会自动添加这个仓库。

## 从磁盘安装

1. 从 [v0.2.1 release](https://github.com/hakuitachi/worktree-workbench/releases/tag/v0.2.1) 下载 [`worktree-workbench-0.2.1.zip`](https://github.com/hakuitachi/worktree-workbench/releases/download/v0.2.1/worktree-workbench-0.2.1.zip)。不要解压。
2. 打开 **Settings**（macOS 上是 **Preferences**），进入 **Plugins**。
3. 点击齿轮图标，选择 **Install Plugin from Disk…**，选中这个 zip。
4. 按提示重启 IDE。

Pro 在 **Settings → Tools → Worktree Workbench Pro License** 激活。

## 要求

- `git` 需要在 `PATH` 中。
- Claude Code、Codex、aider 等命令行工具是可选的，插件不捆绑它们。

## 隐私

Git 命令在本地执行。插件自身只在 Pro 许可证激活、校验和停用时访问网络。详见[隐私页](https://jetbrains-workbench.vercel.app/privacy/)。
