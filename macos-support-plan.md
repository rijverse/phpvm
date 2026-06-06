# macOS Support Plan

Adding macOS support to **phpvm** (currently v2.6.1, Linux-only) as an **in-repo platform backend**, not a separate repo.

Typography here follows the project rule: no em dashes, no smart quotes, no Unicode ellipses. ASCII only.

---

## 1. Decision: same repo, platform backend (not a `phpvm-mac` repo)

Windows got its own repo because it is a different language (PowerShell), different primitives (no symlinks/sudo, `.cmd` shim), and shares roughly 0% of the code. macOS is the opposite. It is POSIX and already shares almost everything phpvm needs:

- the CLI and TUI (`phpvm.sh`)
- the `php` shim and the bash/zsh/fish hooks (`shell/`)
- `.php-version` / `composer.json` detection and the constraint solver
- `--current`, `--auto`, `local`, `shell`, project pinning

Only three runtime concerns are genuinely Linux-specific: **discovery** (`update-alternatives`), **the global switch** (`update-alternatives --set` under sudo), and **`install`** (apt + the Sury repo). Everything else is portable. A separate repo would duplicate ~80% of identical bash and force every future fix to be ported by hand.

So: detect Darwin, add a thin platform layer, swap those three pieces. This is exactly what the README's *Current limits* already invites ("Adding a backend is welcome as a contribution").

---

## 2. The platform seam (core design)

The trick that keeps the change small: phpvm already identifies versions by a binary named `phpX.Y` and a global symlink. On Linux those are `/usr/bin/php8.2` and `/etc/alternatives/php`. Give macOS the **same shape** with a phpvm-owned directory of canonically-named symlinks, and most consumers (`find_version_by_query`, `cmd_list`, `cmd_auto`, `cmd_doctor`, the shim) keep working unchanged.

### 2.1 macOS layout

```
~/.phpvm/bin/php8.1   ->  /opt/homebrew/opt/php@8.1/bin/php
~/.phpvm/bin/php8.2   ->  /opt/homebrew/opt/php@8.2/bin/php
~/.phpvm/bin/php8.3   ->  /opt/homebrew/opt/php@8.3/bin/php
~/.phpvm/bin/php      ->  (the global default, repointed by `phpvm global`)
```

`~/.phpvm/bin/php` is the macOS analog of `/etc/alternatives/php`. No sudo: it is a user-owned symlink. `brew --prefix` resolves to `/opt/homebrew` (Apple Silicon) or `/usr/local` (Intel), so the real targets are computed at scan time.

### 2.2 The platform variables

Introduce a detection block near the top of `phpvm.sh`:

```bash
PHPVM_OS="$(uname -s)"          # Linux | Darwin
case "$PHPVM_OS" in
  Darwin)
    PHPVM_BIN_DIR="$HOME/.phpvm/bin"
    PHPVM_GLOBAL_LINK="$PHPVM_BIN_DIR/php"
    ;;
  *)
    PHPVM_BIN_DIR="/usr/bin"
    PHPVM_GLOBAL_LINK="/etc/alternatives/php"
    ;;
esac
```

Then the three Linux-specific functions branch on `$PHPVM_OS`:

| Function (line) | Linux now | macOS backend |
| --- | --- | --- |
| `get_php_versions` (26) | `update-alternatives --list php` | refresh `~/.phpvm/bin/phpX.Y` symlinks from a brew scan, then `ls "$PHPVM_BIN_DIR"/php[0-9]*` |
| `get_current_php` (30) | `readlink /etc/alternatives/php` | `readlink "$PHPVM_GLOBAL_LINK"` |
| `do_switch` (252) | `sudo update-alternatives --set php "$t"` | `ln -sfn "$t" "$PHPVM_GLOBAL_LINK"` (no sudo) |
| `require_update_alternatives` (34) | command check | on Darwin, require `brew` (or just the bin dir) instead |

Because `get_php_versions` still emits paths whose basename is `phpX.Y`, `find_version_by_query` (41), `cmd_list` (274), the `current_name == "php${ver}"` check in `cmd_auto` (500), and the doctor runtime list all keep working with no change.

### 2.3 macOS discovery

A `_macos_refresh_bin()` helper, called by `get_php_versions` on Darwin:

1. `brew_prefix="$(brew --prefix 2>/dev/null)"`.
2. Enumerate `"$brew_prefix"/opt/php@*` plus the unversioned `"$brew_prefix"/opt/php` (the "latest" formula).
3. For each, read the real `bin/php`, get `X.Y` via `php -r 'echo PHP_VERSION;'` (the code already has this pattern), and create/refresh `~/.phpvm/bin/phpX.Y -> <that bin/php>`.
4. Also honor an optional `PHPVM_SEARCH_PATHS`-style override and a plain dir scan (MAMP at `/Applications/MAMP/bin/php/php*/bin/php`, hand-built installs), mirroring how the Windows port scans beyond its package manager.
5. Prune stale symlinks whose target no longer exists.

This is the only genuinely new discovery code. It is small and self-contained.

### 2.4 The shim

`shell/shim-php` currently hardcodes `/usr/bin/php$v` and `/usr/bin/php`. Parameterize it to the platform bin dir. Two options:

- **Template at install** (simplest): the installer writes the bin dir into the shim, or
- **Derive from the hook dir**: the shim lives at `<HOOK>/shims/php`, so on macOS the per-version links can live at `<HOOK>/bin/phpX.Y` and the shim resolves relative to itself.

Resulting shim logic (unchanged in spirit):

```sh
v="${PHPVM_SHELL_VERSION:-$PHPVM_AUTO_VERSION}"
if [ -n "$v" ] && [ -x "$PHPVM_BIN/php$v" ]; then exec "$PHPVM_BIN/php$v" "$@"; fi
exec "$PHPVM_BIN/php" "$@"
```

The three-layer resolution (shell pin, project, global) is identical to Linux. The hooks (`php-auto.bash/zsh/fish`), the `phpvm()` wrapper, `_phpvm_path_fix`, and `PHPVM_AUTO_VERSION` need **no change**: they are pure POSIX shell and already platform-neutral.

---

## 3. The bash version blocker

`phpvm.sh` guards on **bash 4.3+** (it uses `local -n` namerefs, for example `draw_menu` line 1566) and exits otherwise. Stock macOS ships **bash 3.2** at `/bin/bash`. So the script will refuse to run on a clean Mac.

Two ways to handle it:

- **Recommended: require Homebrew bash, change the shebang.** Change `#!/bin/bash` to `#!/usr/bin/env bash` so a Homebrew bash (4.4+/5.x) earlier on `PATH` is used, and document `brew install bash` as a macOS prerequisite. Since Homebrew is already required for discovery and `install`, this is one extra formula, not a new dependency class. The existing version guard then passes and prints a clear message if bash is still 3.2.
- **Stretch: drop the bash 4.3 requirement.** The only 4.3-only feature is the `local -n` nameref in the TUI array passing. Refactor `draw_menu` / `tui_main` to pass the array by a known global name instead, and the script runs on bash 3.2 with no Homebrew bash. More invasive, lower priority. Do it only if "works on stock bash" becomes a goal.

Note: macOS default interactive shell is zsh 5.x, which is fine for the hook. The blocker is only that `phpvm.sh` itself is a bash script.

---

## 4. `phpvm install` on macOS (brew backend)

`cmd_install` (698) and its helpers (`detect_distro_repo`, `ensure_php_repo`, `_assemble_packages`) are apt/PPA specific. Add a Darwin branch:

- Default: `brew install php@8.2` (and `brew install php` for `latest`).
- Older minors that Homebrew core has dropped come from the **`shivammathur/php`** tap (`brew tap shivammathur/php` then `brew install shivammathur/php/php@7.4`). This is the clean macOS parallel to Linux using Sury's PPA (ppa:ondrej/php) for the long tail.
- `--print` dry-run: show the formula/tap it would install, touch nothing (CI-safe), same as Linux.
- After install, run the discovery refresh so the new `~/.phpvm/bin/phpX.Y` link appears, then offer to switch (`--use`), mirroring the Linux flow.
- No sudoers logic on macOS (brew needs no sudo). The whole "About sudo" story collapses on macOS: every switch is sudo-free.

---

## 5. Doctor, installer, GUI

### Doctor (`cmd_doctor`, 1119)

Branch the Linux-only sections on `$PHPVM_OS`:

- Skip the `update-alternatives` and sudoers sections on Darwin; replace with a Homebrew section (`brew --prefix`, php formulae found, `~/.phpvm/bin` link health).
- FPM: Linux uses `systemctl`; macOS uses `brew services list`. Branch or mark not-applicable.
- Keep the per-shell / shim / hook / project sections as-is (portable).

### Installer (`install.sh`)

The Linux installer does apt GTK deps, `update-alternatives` registration, sudoers, `/etc/phpvm`, desktop/autostart entries. Add a macOS path that is **user-only**:

- Install to `~/.phpvm` and `~/.local/bin` (no `/etc`, no sudo).
- Create `~/.phpvm/bin`, run the first discovery refresh, set up the shim and the shell hook (zsh first on macOS).
- Skip sudoers, GTK deps, `.desktop`/autostart, systemd entirely.
- `curl ... | bash` (not `sudo bash`) is the macOS one-liner.

### GUI

The GTK tray/window (`phpvm-gui.py`) does not belong on macOS. Ship macOS as **CLI + TUI only** for the first release. A native menu-bar app (Swift, or a small `rumps`/Python helper) is a separate later milestone, not a parity blocker. `phpvm --window` should print a clean "GUI is Linux-only for now" on Darwin instead of trying GTK.

---

## 6. Phased rollout (same repo, Linux SemVer line)

### Phase 1 - Platform seam + switching (target 2.7.0)

The minimum for "phpvm switches PHP on macOS":

- Add the `$PHPVM_OS` detection block and the `PHPVM_BIN_DIR` / `PHPVM_GLOBAL_LINK` vars.
- Branch `get_php_versions`, `get_current_php`, `do_switch`, `require_update_alternatives`.
- Add `_macos_refresh_bin` discovery.
- Parameterize the shim to `$PHPVM_BIN`.
- Shebang to `#!/usr/bin/env bash`; document `brew install bash`.
- macOS branch in `install.sh` (user-only) and a Darwin path for `cmd_doctor`.
- `phpvm --window` prints the Linux-only notice on Darwin.

Outcome: `phpvm`, `--list`, `--current`, `shell`, `local`, `global`, `--auto`, the TUI, and the cd-hook all work on macOS.

### Phase 2 - `install` (target 2.8.0)

- Darwin branch in `cmd_install` using `brew` + the `shivammathur/php` tap for older minors, with `--print` and `--use`.

### Phase 3 - Docs, tests, CI (fold into 2.7.0 / 2.8.0)

- README: update the tagline and badges (Linux + macOS), "What you need" (Homebrew, bash 4.3+ via brew), and "Current limits" (drop the implication macOS is unsupported; note GUI is Linux-only).
- CI: add a `macos-14` (Apple Silicon) and optionally `macos-13` (Intel) job to `.github/workflows/compat.yml` that installs a couple of php formulae and runs the CLI smoke tests.
- Tests: a `tests/test_macos.sh` (or branches in `test_cli.sh`) exercising discovery against a fake `~/.phpvm/bin`, the symlink-based `do_switch`, and shim resolution.

### Phase 4 - macOS menu-bar GUI (optional, later major)

Native menu-bar app. Out of scope for parity. Track separately.

---

## 7. Files to touch (quick index)

| File | Phase | Change |
| --- | --- | --- |
| `phpvm.sh` | 1, 2 | `$PHPVM_OS` seam, branch `get_php_versions` / `get_current_php` / `do_switch` / `require_*`, `_macos_refresh_bin`, Darwin `cmd_install`, doctor branches, `--window` notice, shebang |
| `shell/shim-php` | 1 | Parameterize `/usr/bin` to `$PHPVM_BIN` |
| `install.sh` | 1 | macOS user-only install branch (no sudo/GTK/systemd) |
| `tests/test_macos.sh` (new) | 3 | macOS discovery/switch/shim tests |
| `.github/workflows/compat.yml` | 3 | macOS runner job |
| `README.md` | 3 | Tagline, badges, requirements, limits |
| `phpvm-gui.py` | n/a | Untouched (Linux-only for now) |

---

## 8. macOS-specific gotchas

- **bash 3.2.** The headline blocker. Use `#!/usr/bin/env bash` + `brew install bash`, or refactor off `local -n`. Do not assume `/bin/bash` is 4.x.
- **Apple Silicon vs Intel prefix.** `brew --prefix` is `/opt/homebrew` vs `/usr/local`. Never hardcode; resolve at runtime.
- **Keg-only php.** Homebrew php formulae are keg-only and not symlinked into `bin` by default, which is exactly why phpvm owning `~/.phpvm/bin` is the right move. Do not rely on or fight `brew link`.
- **"Global" reach is shell-only on macOS.** There is no `update-alternatives`, and GUI apps / launchd do not read your shell `PATH`. macOS "global" means the default for phpvm-managed shells. Document this the way Linux documents cron/systemd seeing the system default.
- **python3 may be absent.** `detect_from_composer` prefers python3 and falls back to grep. On a clean Mac without Command Line Tools there is no python3, so the grep fallback carries composer parsing. It already exists; just verify it stays correct.
- **System Integrity Protection / paths.** Keep everything under `$HOME`. No writes to `/usr/bin`, `/etc`, or anywhere SIP-protected.
- **Older PHP from the tap.** homebrew/core only keeps a few recent php versions; `shivammathur/php` covers the long tail, the macOS analog of Sury's PPA.

---

## 9. Distribution

The `curl ... | bash` one-liner works on macOS (no sudo). The idiomatic macOS channel later is a Homebrew tap:

```
brew install rijverse/tap/phpvm
```

A formula can declare `depends_on "bash"` and place the CLI, shim, and hooks correctly. Worth doing once the backend is stable, but the installer is enough to ship Phase 1.

---

## 10. Suggested order of work

1. Phase 1 as one focused branch: seam + the four function branches + discovery + shim + installer + doctor. This is the bulk of the value and gets switching working end to end on macOS.
2. Phase 2 (`install`) next, small and independent.
3. Docs + CI alongside, so the macOS claim is backed by a green runner before the README advertises it.
4. GUI only if and when you want a menu-bar app.

Phases 1 and 2 bring macOS to full command-line parity with Linux phpvm. The only thing macOS does not get is the GTK GUI, which is Linux-specific by nature.

One cross-repo note: once macOS ships, the `phpvm-win` README's "Sister project to phpvm (Linux/macOS)" line and its "Homebrew + dir scan" comparison row finally become accurate. Until then they are aspirational and should say Linux-only.
