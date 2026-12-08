---
name: mac-dev-disk-cleanup
description: >-
  Audit and safely free up disk space on macOS developer machines. Use when the
  user wants to free up storage, check what is taking up space on a Mac, clean
  developer caches, prune old VS Code extensions, audit bin/Homebrew CLIs,
  remove regenerable node_modules/venv/build artifacts, or investigate large
  "System Data" / "Documents" usage.
---
# macOS Developer Disk Cleanup
A structured, read-first workflow to locate and safely reclaim tens of gigabytes of disk space on macOS without deleting source code or personal data.
## Core Principles
1. **Audit before deleting**: Run read-only `df` and `du` scans first and present exact sizes grouped by category. Never delete files without the user's explicit confirmation (or explicitly requested cleanup scope).
2. **Measure `/System/Volumes/Data`**: On APFS macOS systems, `/` is the sealed system snapshot; user data and true free space live on `/System/Volumes/Data`. Always check `df -h /System/Volumes/Data`.
3. **Expect macOS TCC restrictions**: `~/Documents`, `~/Downloads`, `~/Desktop`, `~/.Trash`, and `~/Library/Application Support` may return `Operation not permitted` in restricted shells and require user-approved permissions.
4. **Protect active state**: Never delete `extensions.json`, active source code, `.git` history, browser profile data (`~/Library/Application Support/Google/Chrome`), or Apple system caches (`~/Library/Caches/com.apple.*`, `/Library/Updates`, `com.apple.os.update-*` snapshots) unless explicitly instructed.
---
## Phase 1: Baseline & Top-Level Discovery
Run these read-only checks to account for disk usage:
```bash
# 1. True APFS data volume usage
df -h /System/Volumes/Data
# 2. Local Time Machine / OS update snapshots
tmutil listlocalsnapshots /
# 3. Top-level home directories & hidden dotfiles
du -sh ~/* ~/.* 2>/dev/null | sort -hr | head -n 30
# 4. Applications & Homebrew
du -sh /Applications/* /opt/homebrew /usr/local 2>/dev/null | sort -hr | head -n 25
# 5. Library & system temp folders (watch for multi-GB code_sign_clone dirs!)
du -sh ~/Library/* 2>/dev/null | sort -hr | head -n 20
du -sh /private/var/folders/*/*/*/* 2>/dev/null | sort -hr | head -n 20
```
Drill into the largest hits:
* `~/Library/Caches/*`
* `~/Library/Application\ Support/*`
* `~/Library/Containers/*` (especially `com.docker.docker`)
* `~/.cache/*`, `~/.npm/*`, `~/.local/*`, `~/.nvm/versions/node/*`
* `~/Documents/*` and `~/Downloads/*`
---
## Phase 2: High-Impact Developer Cleanup Targets
Present findings with sizes and offer targeted cleanup commands for each applicable category:
### 1. `/private/var/folders` Code-Sign Clones (Often 10–80+ GB)
App updaters (especially Chrome and Electron apps) can leave dozens of orphaned `code_sign_clone.*` directories in `/private/var/folders/.../X/com.google.Chrome.code_sign_clone` (or `com.openai.codex.code_sign_clone`).
* **Rule**: Quit the app first, then delete the contents of the `*.code_sign_clone` folder.
### 2. Package Manager & Runtime Caches (Often 20–50+ GB)
