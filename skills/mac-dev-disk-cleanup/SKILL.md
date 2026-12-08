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
Safe to clear; tools re-fetch packages on demand:
* **npm**: `npm cache clean --force && rm -rf ~/.npm/_cacache ~/.npm/_npx`
* **uv**: `uv cache clean` (or `rm -rf ~/.cache/uv`)
* **Homebrew**: `brew cleanup --prune=all && rm -rf ~/Library/Caches/Homebrew`
* **Playwright / Puppeteer / pip / deno / pnpm / node-gyp**:
  * `~/Library/Caches/ms-playwright`, `~/Library/Caches/ms-playwright-go`, `~/.cache/puppeteer`
  * `~/Library/Caches/pip`, `~/Library/Caches/deno`, `~/Library/Caches/pnpm`, `~/Library/Caches/node-gyp`
* **Browser & app updater caches** (quit apps first):
  * `~/Library/Caches/Google/Chrome/*`, `~/Library/Caches/<AppName>/*`
  * `~/Library/Caches/*-updater`
### 3. VS Code Extensions & Caches (Often 5–12+ GB)
* **Caches**: `~/Library/Application Support/Code/CachedExtensionVSIXs/*`, `Cache/*`, `CachedData/*`.
* **Duplicate older extension versions** in `~/.vscode/extensions`:
  * **Never** use plain lexicographic sort to pick the newest version (e.g., `2026.10.0` is newer than `2026.4.0`, and `2026.11.1317` is newer than `2026.11.517`). Compare version segments numerically.
  * Keep `extensions.json` intact and quit VS Code before deleting old version folders.
* **Uninstalling unwanted extensions**: Always use `code --uninstall-extension <publisher.name>` (or VS Code UI) rather than `rm -rf` on the active folder, otherwise **Settings Sync** will automatically re-download them on next launch. Note that `code --uninstall-extension` exits non-zero on the first missing ID if chained in one call, so loop over IDs individually.
### 4. Regenerable Project Dependencies & Build Outputs
Scan the user's dev root (e.g. `~/Documents`, `~/Projects`, `~/Developer`, `~/code`) for `node_modules`, `.venv`, `venv`, `.next`, `dist`, `target`, `__pycache__`:
```bash
# Preview & total size first
find <dev-root> -maxdepth 5 \( -name node_modules -o -name .venv -o -name venv -o -name .next -o -name dist -o -name target -o -name __pycache__ \) -prune -exec du -sh {} + 2>/dev/null | sort -hr | head -n 30
```
Only run `-exec rm -rf {} +` after the user confirms they are okay re-installing dependencies in inactive projects.
### 5. Docker, Node Versions, Xcode & AI VM Bundles
* **Docker**: `docker system prune -a --volumes` (or reset Docker Desktop disk if unused; check `~/Library/Containers/com.docker.docker`).
* **nvm**: `nvm ls` → `nvm uninstall <version>` for unused Node versions.
* **Xcode**: `~/Library/Developer/Xcode/DerivedData`, `~/Library/Developer/CoreSimulator`.
* **AI Desktop VMs**: e.g. `~/Library/Application Support/Claude/vm_bundles`.

### 6. `bin` & CLI Tool Audit
Check for unused binaries, stale update backups (`*.old`), and heavy toolchains:
* `~/.local/bin/*`, `~/bin/*`, `/usr/local/bin/*`
* `~/.local/share/*`, `~/.local/pipx/venvs/*`, `~/.local/share/uv/tools/*`
* `/opt/homebrew/Cellar/*` and `/opt/homebrew/Caskroom/*` (run `brew uses --installed <formula>` before uninstalling compilers/runtimes like `llvm`, `gcc`, `pytorch`)
* Global npm packages: `~/.nvm/versions/node/*/lib/node_modules/*`

### 7. Downloads & Applications
* Check `~/Downloads` for old `.dmg`, `.pkg`, and `Installers` folders.
* Check `/Applications` for large unused media/IDE/productivity apps.

---

## Phase 3: Verification & "System Data" Caveats

1. Re-run `df -h /System/Volumes/Data` to confirm exact space reclaimed.
2. **If macOS System Settings → Storage still shows stale numbers** (e.g., "Documents" or "System Data" looks unchanged after deleting gigabytes):
   * Verify the real on-disk size with `du -sh ~/Documents` (and other folders).
   * Explain that macOS Storage UI relies on a cached Spotlight index that lags behind `rm -rf` deletions; a **reboot** (which also clears `/private/var/vm` swap) or waiting for Spotlight to re-index will update the UI.

