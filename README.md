# ADE — Agent Development Environment

A desktop app for Windows and macOS for running coding agents (Claude Code, Codex, Gemini CLI, Cursor Agent,
OpenCode, Amp) side by side in split terminal panes. It shows what each agent is doing, warns you when two agents
edit the same file, checks their work when they finish, lets several agents race on one task, and includes a built-in
git panel to review and commit the result. Closing the window stops your terminals, and the next launch offers to
resume them all. They survive a crash of the app, and can also keep running while the window is closed.

**[⬇ Download the latest version](https://github.com/vFar/custom-ADE/releases/latest)**: pick the file for your
system under *Assets*.

| Your computer | Download |
|---|---|
| Windows 10 / 11 (64-bit) | `ade_<version>_x64-setup.exe` |
| Mac with Apple Silicon (M1–M4), macOS 11 or newer | [`ade_0.1.1_aarch64.dmg`](https://github.com/vFar/custom-ADE/releases/download/v0.1.1/ade_0.1.1_aarch64.dmg) |

**On a Mac:** version 0.1.2 is only out for Windows so far, so use 0.1.1 for now. It doesn't have the to-do board,
quick commands, find in output, file links, pasted images, the usage meter, diff notes, AI buttons or sounds described
below, and closing its window keeps your terminals running.

This repository only hosts the installers and this guide.

## Install on Windows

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

**Recommended extras:**
- **[Git for Windows](https://git-scm.com/download/win)**: needed for the Source control panel, the collision radar
  and bake-offs. Everything else works without it.
- **The agent CLIs you want to use**, for example:
  - Claude Code: `irm https://claude.ai/install.ps1 | iex` (PowerShell)
  - Codex: `npm install -g @openai/codex`
  - Gemini CLI: `npm install -g @google/gemini-cli`

## Install on macOS

**You need:** a Mac with Apple Silicon (M1, M2, M3, M4) and macOS 11 Big Sur or newer. Intel Macs aren't supported
yet. The Mac version is new: it's built and tested automatically on a Mac, but hasn't had much hands-on use yet.
Please report anything odd in [Issues](https://github.com/vFar/custom-ADE/issues).

1. **Download** **[`ade_0.1.1_aarch64.dmg`](https://github.com/vFar/custom-ADE/releases/download/v0.1.1/ade_0.1.1_aarch64.dmg)**
   (the newest version for Mac).
2. **Open the .dmg** and drag **ade** into **Applications**.
3. **Open it the first time.** ADE isn't notarised by Apple yet, so macOS stops it the first time:
   1. Open **ade** from Applications. macOS says it can't verify the app: click **Done** (not *Move to Trash*).
   2. Open **System Settings → Privacy & Security**, scroll down to *"ade" was blocked…*, and click **Open Anyway**.
      Confirm with your password or Touch ID.

   You only do this once. (If you're comfortable in Terminal, `xattr -dr com.apple.quarantine /Applications/ade.app`
   does the same.)
4. **Open ADE** from Applications, Launchpad or Spotlight.

On first start ADE opens a terminal with your login shell (zsh by default) in your home folder.

**Recommended extras:**
- **Git**: run `xcode-select --install`, or `brew install git`. Needed for the Source control panel, the collision
  radar and bake-offs.
- **The agent CLIs you want to use**, for example:
  - Claude Code: `curl -fsSL https://claude.ai/install.sh | bash`
  - Codex: `npm install -g @openai/codex` (or `brew install codex`)
  - Gemini CLI: `npm install -g @google/gemini-cli`

  ADE reads your PATH from your login shell, so tools installed with Homebrew, npm or installers are found even
  though the app is started from the Dock.

**On both systems:** ADE finds agents on your PATH. The **New ▾** menu shows which ones it found, and clicking a
missing one shows how to install it. Agents installed while ADE is open show up without a restart.

## First steps

| Do this | How |
|---|---|
| Open a project folder as a workspace | **Ctrl+Shift+N**, pick the folder and a layout |
| Reopen a workspace (open, recently closed, recent folders) | **Ctrl+Shift+O**, or the **☰** button left of the tabs |
| New terminal / split right / split down | **Ctrl+Shift+T** / **Ctrl+Shift+D** / **Ctrl+Shift+E** |
| Move between panes / resize them | **Alt+Arrow** / **Alt+Shift+Arrow** |
| Start an agent in a new pane | **New ▾** (next to *New terminal*) → pick an agent |
| New line in an agent prompt without sending | **Shift+Enter** |
| Review, stage and commit changes | **Ctrl+Shift+G** (Source control) |
| Keep a to-do board for the project | **Ctrl+Shift+B** (Board) |
| Find text in a terminal's output | **Ctrl+Shift+F** |
| Run a saved command or send a saved prompt | **Ctrl+Shift+P** (Quick) |
| Open a file an agent mentions | Click its path in the terminal |
| Give one task to several agents and keep the best result | **Bake-off…** in the top bar |
| Settings, themes, fonts, notifications | **Ctrl+,** |

On a Mac, **⌘** works wherever the table says **Ctrl** (⌘⇧T, ⌘⇧G, ⌘, …). **Alt** is the **⌥ Option** key.

## What it does

- **Workspaces and split panes.** Each tab is a project folder with up to 16 terminal panes. Tabs, layouts and
  panes come back after a restart, and new terminals open in the folder you're working in. The default tab is named
  after the folder you're in and opens there next time. Closed workspaces can be reopened with their layout, and
  their agents pick up their conversations.
- **Agents with status.** Every agent pane shows whether the agent is working, needs you, or is done. You get a
  desktop notification when an agent needs you or finishes. Claude Code sessions resume exactly where they were
  after a restart.
- **Pick up where you left off.** Closing the window stops your shells and agents, and the next launch offers to
  resume them all in their folders. Prefer to keep them running? Set *When the window closes* under Settings →
  Behaviour. They run in a separate background process, so a crash of the window doesn't stop them either way, and
  they reattach with their scrollback.
- **Source control.** A git panel like the one in VS Code: diffs, stage/unstage, commit, amend, branches,
  push/pull. Add notes to diff lines and send them to an agent as one prompt. *Generate* writes the commit message
  with your own Claude Code, and *Fix with AI* hands a failed commit to an agent.
- **To-do board.** Tasks as cards in columns, saved as a Markdown file in your project (`.ade/board.md`), so agents
  can read it too. The ▶ on a card starts an agent on it.
- **File links.** Click a file path in a terminal to view the file, pictures included. Shift+click opens it in its
  default app.
- **Usage meter.** The top bar shows how much of Claude Code's 5-hour and weekly limits you've used.
- **Collision radar.** See which agent changed which file. If two agents change the same uncommitted file, ADE
  warns you right away. An optional guard stops Claude Code from editing a file another agent is working on.
- **Verified "done".** When an agent finishes a turn that changed files, your project's checks (type check, lint,
  tests) run automatically and the pane shows ✓ or ✗. One click sends the failures back to the agent, or let it
  happen automatically.
- **Bake-off.** Give the same task to 2–4 agents at once. Each works in its own copy of your repository. Compare
  their changes and check results side by side, then keep the winner.
- **Comfort.** 12 themes plus a theme editor, Shift+Enter for multi-line prompts, paste screenshots or drop files
  into a prompt, saved quick commands, a sound when an agent finishes or needs you, and a global shortcut
  (**Ctrl+Alt+`**) to bring ADE to the front.

## Update and uninstall

**Windows**
- **Update:** download the newer `setup.exe` from [Releases](https://github.com/vFar/custom-ADE/releases) and run
  it. It asks you to close ADE first. Closing it stops your shells and agents (unless you chose to keep them
  running), and the updated ADE offers to resume them.
- **Uninstall:** Windows Settings → Apps → Installed apps → **ade** → Uninstall. Your settings and workspaces stay in
  `%APPDATA%\ade` and `%LOCALAPPDATA%\ade`; delete those folders if you want them gone too.

**macOS**
- **Update:** quit ADE, download the newer `.dmg`, and drag **ade** into Applications again (replace the old one).
- **Uninstall:** drag **ade** from Applications to the Trash. Your settings and workspaces stay in
  `~/Library/Application Support/ade`; delete that folder if you want them gone too.

## If something goes wrong

- **ADE closed twice in a row unexpectedly?** It starts in *safe mode* (agent hooks, auto-resume and GPU rendering
  off) and says so in a banner, with a button to restart normally.
- **Logs** are in `%LOCALAPPDATA%\ade\logs` on Windows and `~/Library/Application Support/ade/logs` on macOS
  (Settings → About has a button that opens the folder). Please attach them when you report a problem in
  [Issues](https://github.com/vFar/custom-ADE/issues).
- **Windows Defender or SmartScreen blocks the download or the installer:** this is because it isn't signed yet.
  Use *More info → Run anyway*.
- **macOS says ADE "can't be opened" or "is damaged":** it isn't notarised by Apple yet. Use *System Settings →
  Privacy & Security → Open Anyway* (see [Install on macOS](#install-on-macos)).

## Privacy

ADE runs entirely on your computer. It has no accounts and no telemetry: logs and data stay in your user folders.
The agents you run talk to their own services as usual, and *Generate* sends your changes to Claude through your own
Claude Code, only when you click it.
