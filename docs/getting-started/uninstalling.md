---
title: "Uninstalling"
description: "How to uninstall Nanocoder and clean up configuration files"
sidebar_order: 3
---

# Uninstalling Nanocoder

## Finding Your Installation

If you're unsure how Nanocoder was installed, locate the binary first:

```bash
# macOS / Linux
which nanocoder

# Windows (PowerShell or Command Prompt)
where nanocoder
# PowerShell only (shows every match on PATH)
Get-Command nanocoder -All
```

Use the reported path to determine the installation method:
- Paths under `/usr/local/bin` or `/usr/local/lib/node_modules` → installed with **npm**
- Paths under `/opt/homebrew/bin`, `/opt/homebrew/Cellar`, or `/usr/local/Cellar` → installed with **Homebrew**
- Paths under `/nix/store` → installed via **Nix**
- Windows paths under `%APPDATA%\npm` (e.g., `C:\Users\you\AppData\Roaming\npm\nanocoder.cmd`) → installed with **npm**

## NPM

```bash
npm uninstall -g @nanocollective/nanocoder
```

> **Windows:** Global npm binaries live under `%APPDATA%\npm`. After uninstalling, ensure `nanocoder.cmd` and `nanocoder.ps1` no longer exist in that directory. Delete them manually if they remain.

## Homebrew

```bash
brew uninstall nanocoder
```

## Nix

If installed via `nix run`, no uninstall is needed. If added to your system packages, remove it from your `configuration.nix` or `flake.nix` and rebuild.

## Troubleshooting

- **Shell cache:** If `nanocoder` still runs after uninstalling, your shell may have cached the old path.
  - Bash/Zsh: `hash -r`
  - Fish: `rehash`
  - PowerShell: `Remove-Item Function:\nanocoder` (if present) or restart the session
- **Multiple installations:** Run `which nanocoder` (macOS/Linux) or `where nanocoder` (Windows) again to verify there are no other installs on your PATH.

## Removing Configuration and Data

Remove Nanocoder's configuration, data directories, and project-level files if you want a clean slate:

```bash
# macOS
rm -rf ~/Library/Preferences/nanocoder/
rm -rf ~/Library/Application\ Support/nanocoder/

# Linux
rm -rf ~/.config/nanocoder/
rm -rf ~/.local/share/nanocoder/

# Windows (PowerShell)
Remove-Item -Recurse -Force "$Env:APPDATA\nanocoder"
Remove-Item -Recurse -Force "$Env:LOCALAPPDATA\nanocoder" -ErrorAction SilentlyContinue

# Per-project config (run inside each project directory)
rm -f .mcp.json
rm -rf .nanocoder/
```

If you previously created custom MCP templates or agents inside `.nanocoder/`, back them up before deleting the directory.
