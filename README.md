<p align="center">
  <img src="docs/logo.png" width="128" alt="SilvaCode logo">
</p>

<h1 align="center">SilvaCode</h1>

<p align="center"><b>Navigate your code. Guide your AI.</b></p>

<p align="center">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-native%20app-1b6a49?logo=apple&logoColor=white">
  <img alt="Download" src="https://img.shields.io/github/v/release/jrots/silvacode?color=1b6a49&label=download">
  <img alt="License: FSL-1.1-MIT" src="https://img.shields.io/badge/license-FSL--1.1--MIT-1b6a49">
</p>

SilvaCode is a small macOS app for reviewing what an AI coding agent changed. You see the changes from the last AI run, ⌘-click through the code, leave comments next to the lines you want changed, and hand them back to the AI as one prompt.

*Silva* is Latin for forest: a place to find your way through a codebase that grows by itself.

![Changes since the last AI run, with a review comment](docs/screenshots/changes.png)

## Features

- **Changes since the last AI run.** SilvaCode takes a *checkpoint* (a snapshot of your working tree) before every prompt, so you can review exactly what one run changed, even with other uncommitted work around. You can also compare against `HEAD`, a branch or any commit. Diffs are side-by-side or inline, update live while the AI edits, and let you tick files off as *viewed*.
- **Comments in the margin.** Hover a line and click **+**, or select lines and press ⌘⇧M. Comments follow their code when lines above them move, and are flagged *outdated* once the code itself changes. **Copy for AI** turns all open comments into one prompt, with file, line, code and your note.
- **Click-through navigation.** ⌘-click, ⌘B or F12 jumps to a declaration. With several candidates you get a chooser, and ⌘-click on a declaration lists its usages. Hover shows docs. It uses real language servers when installed (gopls, jdtls, clangd…) and falls back to a declaration-aware text search otherwise.
- **History.** A commit graph with branches and merges, per-commit diffs, and *Compare working tree with this commit* for when the AI committed its work.
- **Quick open and search.** ⌘P opens a file and ⌘⇧F searches all files.
- **Syntax highlighting** for about 80 languages (via the open-source Monaco editor), in light and dark mode.

| Go to declaration | History |
|---|---|
| ![Choosing between two overloads](docs/screenshots/navigate.png) | ![Commit graph with branches](docs/screenshots/history.png) |

![Review comments turned into a prompt](docs/screenshots/review.png)

## Download

Get the latest `SilvaCode-<version>.dmg` from the [**Releases**](https://github.com/jrots/silvacode/releases) page, open it, and drag **SilvaCode** into **Applications**.

SilvaCode runs on macOS 13 or later, on both Apple Silicon and Intel Macs. The first time you open it, macOS may ask you to confirm; if so, right-click the app and choose **Open**, or allow it in **System Settings → Privacy & Security**.

A **14-day free trial** starts on first launch — no account needed. After that, a license keeps it going.

Open a repository from the app (⌘O), or from a terminal:

```bash
silvacode ~/code/my-project
```

## Review each Claude Code run on its own

Add this hook to `~/.claude/settings.json` (or a project's `.claude/settings.json`). It takes a checkpoint right before every prompt:

```json
{
  "hooks": {
    "UserPromptSubmit": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "/Applications/SilvaCode.app/Contents/MacOS/silvacode checkpoint --hook",
            "timeout": 15
          }
        ]
      }
    ]
  }
}
```

Each checkpoint is labeled with the first line of your prompt. The hook prints nothing, never blocks a prompt, and skips folders that aren't git repositories. In SilvaCode, click **Last AI run** to see only what the latest prompt changed.

Sending your comments back works either way:

1. Click **Copy for AI** (⌘⇧C) and paste into Claude Code, or
2. ask Claude to run `silvacode review --mark-sent`, which prints the open comments as a prompt.

Other agents work too. Run `silvacode checkpoint` before handing over, and use the copied prompt anywhere.

## Keyboard

| Keys | Action |
|---|---|
| ⌘O / ⌘P / ⌘⇧F | Open repository / go to file / find in files |
| ⌘1 – ⌘4 | Changes, History, Files, Comments |
| ⌘-click, ⌘B, F12 | Go to declaration (on a declaration: usages) |
| ⌥F7, ⇧F12 | Find usages |
| ⌘⌥B | Go to implementation |
| ⌘[ / ⌘] | Back / forward |
| F7 / ⇧F7 | Next / previous change |
| ⌘⇧M | Comment on the selected lines |
| ⌘⇧C | Copy open comments for the AI |
| ⌘⇧S | New checkpoint |
| ⌘⇧D / ⌘⇧U | Split or inline diff / collapse unchanged regions |

## Language servers

Navigation works out of the box through text search. For exact results, install the server for your language and SilvaCode starts it automatically. The editor header shows which one is in use.

| Language | Server | Install |
|---|---|---|
| Go | gopls | `go install golang.org/x/tools/gopls@latest` |
| Java | jdtls | `brew install openjdk jdtls` |
| TypeScript / JavaScript | typescript-language-server | `npm i -g typescript-language-server typescript` |
| Python | pyright | `npm i -g pyright` |
| Rust | rust-analyzer | `rustup component add rust-analyzer` |
| C / C++ / Objective-C | clangd | Xcode Command Line Tools |
| Swift | sourcekit-lsp | Xcode |
| Kotlin | kotlin-language-server | `brew install kotlin-language-server` |

SilvaCode picks up your login shell's `PATH`, so tools installed in your terminal are found when the app is opened from Finder too.

## How it works

- **SilvaCode only reads your project.** It never writes your working tree, and never writes your index either: diffs against the working tree are computed from a private copy of the index.
- **Checkpoints are commits in your repository** under `refs/worktree/silvacode/checkpoints/`, so each worktree has its own list (the newest 100 are kept). They are not branches and `git push` doesn't send them. `git log --all` does show them. Right-click one in the sidebar to delete it.
- **Comments live in `<git dir>/silvacode/comments.json`**, so they never show up as a change.
- **Built with** Go and [Wails](https://wails.io), with React and [Monaco](https://microsoft.github.io/monaco-editor/) for the UI. File changes are picked up through macOS FSEvents.

## Command line

```
silvacode [repo]                       open the app on a repository
silvacode checkpoint [-m label] [dir]  snapshot the working tree
silvacode checkpoint --hook            same, from a Claude Code hook (reads its JSON on stdin)
silvacode review [--mark-sent] [dir]   print open review comments as a prompt
```

## License

SilvaCode is licensed under the [Functional Source License 1.1, MIT Future License](LICENSE.md) (FSL-1.1-MIT). You can use, change and share it for any purpose, including at work, except to offer a competing commercial product or service. Two years after each version is published, that version also becomes available under the MIT license.
