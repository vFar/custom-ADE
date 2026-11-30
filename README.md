# ADE — Agent Development Environment

A Windows desktop app for running coding agents (Claude Code, Codex, Gemini CLI, Cursor Agent, OpenCode, Amp)
side by side in split terminal panes. It shows what each agent is doing, warns you when two agents edit the same
file, checks their work when they finish, lets several agents race on one task, and includes a built-in git panel to
review and commit the result. Terminals keep running even if the app window closes or crashes.

**[⬇ Download the latest version](https://github.com/vFar/custom-ADE/releases/latest)**

This repository only hosts the installer and this guide.

## Install

**You need:** Windows 10 (version 1809 or newer) or Windows 11, 64-bit. Built and tested on Windows 11.

1. **Download the setup wizard.** Open the
   [latest release](https://github.com/vFar/custom-ADE/releases/latest) and download
   **`ade_<version>_x64-setup.exe`** under *Assets*.
2. **Run it.** The installer isn't code-signed yet, so Windows may show *"Windows protected your PC"*. Click
   **More info → Run anyway**. Then allow the admin prompt: ADE installs for all users in `C:\Program Files\ade`.
3. **Click through the wizard** (Next → Install → Finish). If your PC doesn't have Microsoft Edge WebView2 yet
   (Windows 11 always has it), the wizard downloads it for you, so stay online during setup.
4. **Open ADE** from the Start menu (search for **ade**) or the desktop shortcut.

That's it. On first start ADE opens a terminal in your home folder.

### Recommended extras

- **[Git for Windows](https://git-scm.com/download/win)**: needed for the Source control panel, the collision radar
  and bake-offs. Everything else works without it.
- **The agent CLIs you want to use.** Install them as usual; ADE finds them on your PATH. The **New ▾** menu shows
  which ones it found, and clicking a missing one shows how to install it. For example:
  - Claude Code: `irm https://claude.ai/install.ps1 | iex` (PowerShell)
  - Codex: `npm install -g @openai/codex`
  - Gemini CLI: `npm install -g @google/gemini-cli`

  Agents installed while ADE is open show up without a restart.

## First steps

| Do this | How |
|---|---|
| Open a project folder as a workspace | **Ctrl+Shift+N**, pick the folder and a layout |
| New terminal / split right / split down | **Ctrl+Shift+T** / **Ctrl+Shift+D** / **Ctrl+Shift+E** |
| Move between panes / resize them | **Alt+Arrow** / **Alt+Shift+Arrow** |
| Start an agent in a new pane | **New ▾** (next to *New terminal*) → pick an agent |
| New line in an agent prompt without sending | **Shift+Enter** |
| Review, stage and commit changes | **Ctrl+Shift+G** (Source control) |
| Give one task to several agents and keep the best result | **Bake-off…** in the top bar |
| Settings, themes, fonts, notifications | **Ctrl+,** |

## What it does

- **Workspaces and split panes.** Each tab is a project folder with up to 16 terminal panes. Tabs, layouts and
  panes come back after a restart, and new terminals open in the folder you're working in.
- **Agents with status.** Every agent pane shows whether the agent is working, needs you, or is done. You get a
  desktop notification when an agent needs you or finishes. Claude Code sessions resume exactly where they were
  after a restart.
- **Terminals that don't die.** Shells and agents run in a separate background process, so closing, updating or
  crashing the window doesn't stop them; they reattach with their full scrollback.
- **Source control.** A git panel like the one in VS Code: diffs, stage/unstage, commit, amend, branches,
  push/pull.
- **Collision radar.** See which agent changed which file. If two agents change the same uncommitted file, ADE
  warns you right away. An optional guard stops Claude Code from editing a file another agent is working on.
- **Verified "done".** When an agent finishes a turn that changed files, your project's checks (type check, lint,
  tests) run automatically and the pane shows ✓ or ✗. One click sends the failures back to the agent, or let it
  happen automatically.
- **Bake-off.** Give the same task to 2–4 agents at once. Each works in its own copy of your repository. Compare
  their changes and check results side by side, then keep the winner.
- **Comfort.** 12 themes plus a theme editor, Shift+Enter for multi-line prompts, drag files in to paste their
  paths, and a global shortcut (**Ctrl+Alt+`**) to bring ADE to the front.

## Update and uninstall

- **Update:** download the newer `setup.exe` from [Releases](https://github.com/vFar/custom-ADE/releases) and run
  it. It asks you to close ADE first. Shells and agents that are running keep running.
- **Uninstall:** Windows Settings → Apps → Installed apps → **ade** → Uninstall. Your settings and workspaces stay in
  `%APPDATA%\ade` and `%LOCALAPPDATA%\ade`; delete those folders if you want them gone too.

## If something goes wrong

- **ADE closed twice in a row unexpectedly?** It starts in *safe mode* (agent hooks, auto-resume and GPU rendering
  off) and says so in a banner, with a button to restart normally.
- **Logs** are in `%LOCALAPPDATA%\ade\logs` (Settings → About has a button that opens the folder). Please attach
  them when you report a problem in [Issues](https://github.com/vFar/custom-ADE/issues).
- **Windows Defender or SmartScreen blocks the download or the installer:** this is because it isn't signed yet.
  Use *More info → Run anyway*.

## Privacy

ADE runs entirely on your PC. It has no accounts and no telemetry: logs and data stay in your user folders. The
agents you run talk to their own services as usual.
