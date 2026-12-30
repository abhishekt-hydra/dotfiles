# dotfiles

Cross-platform dotfiles for macOS and Linux, managed by **mise bootstrap**
(2026.9.2 or newer). Live files are regular files; mise automatically saves their
history locally, following [Dotfiles That Save Themselves](https://jdx.dev/posts/2026-09-07-dotfiles-that-save-themselves/).

## Layout

```txt
dotfiles/common/       Starter copies for shared live files
dotfiles/macos/        Optional macOS starter files
dotfiles/linux/        Optional Linux starter files
dotfiles/zellij/       Optional Zellij starter files
topics/common/**/*.zsh Shared shell modules auto-loaded by .zshrc
topics/macos/**/*.zsh  macOS shell modules auto-loaded on macOS
topics/linux/**/*.zsh  Linux shell modules auto-loaded on Linux
packages/macos/        Homebrew Brewfile for base tools/build prerequisites
packages/linux/apt.txt Ubuntu/apt base tools/build prerequisites
templates/mise/config.toml Initial global tool versions; existing config is preserved
os/macos/              Optional macOS defaults scripts
hosts/<hostname>/      Optional machine-specific shell snippets
secrets/               Notes/templates only; do not commit real secrets
```

## New machine

```sh
git clone <your-repo-url> ~/dotfiles
cd ~/dotfiles
./install.sh           # installs packages/mise, seeds files, enables history, installs tools
```

The migration helper requires Python 3 (installed by the Linux package list;
on macOS, use the Python 3 supplied by developer tools or install it first).
Existing regular files and global mise tool settings are preserved. Old symlinks
are copied into regular files, with standalone backups under
`~/.local/state/dotfiles/backups/`. GNU Stow is not used: the starter copies live
in `dotfiles/`, nothing is symlinked out of the checkout, and the package is not
installed. A machine still holding links into the old `stow/` directory must run
setup from a checkout at commit `bbb97ca` or earlier before pulling this change.

Force a profile:

```sh
./install.sh macos
./install.sh linux
./install.sh common --no-packages
./install.sh macos --with-k8s-tools   # optional: kubefwd, kubectl, grpcurl via mise
```

Mise only:

```sh
./script/mise                    # install mise, seed absent config, install devtools, run mise install
./script/mise --no-tools
./script/mise --no-devtools       # skip devtools like hurl
./script/mise --with-k8s-tools    # optional: mise use -g github:txn2/kubefwd kubectl grpcurl
```

Upgrading what mise already installed:

```sh
./script/mise-upgrade             # upgrade every tool tracked as "latest", then prune old versions
./script/mise-upgrade --dry-run   # show what would change, touch nothing
./script/mise-upgrade --no-prune  # upgrade only, keep superseded versions
./script/mise-upgrade helm go     # upgrade just these, whatever their pin says
```

`script/mise-upgrade` derives its work list from `mise outdated --json`, keeping
only tools the global config requests as `latest`. Exact pins are therefore left
alone (`hurl@8.0.1`, and `btop`, which is pinned because upstream dropped macOS
builds after 1.2.13). Each tool is upgraded in its own process so one failure
cannot abort the batch — the opposite of `mise upgrade a b c`, which stops at the
first error. It exits non-zero only with `--strict`.

SSH/GitHub account setup:

```sh
./script/ssh           # non-destructive: backs up config, creates missing keys, prints public keys
```

This uses the repo's git split:

```txt
github.com-personal -> ~/.ssh/id_ed25519_personal
github.com-hydra    -> ~/.ssh/id_ed25519_hydra
```

## Migrate this machine / manage dotfiles

```sh
./install.sh common --no-packages  # migrate without installing runtimes/base packages
./script/link common             # compatibility name: seed/track, no symlinks
./script/link zellij             # opt in to Zellij files too
mise bootstrap --only dotfiles,services
mise bootstrap dotfiles status
mise bootstrap dotfiles history --path ~/.zshrc
mise bootstrap dotfiles rollback ~/.zshrc --dry-run
```

`script/link` creates global declarations in `~/.config/mise/conf.d/dotfiles-*.toml`,
saves a baseline, and starts the `mise-history` user service through mise bootstrap.
Edit `~/.zshrc`, `~/.tmux.conf`, and other live files normally. Re-running setup
only seeds missing files; it does not overwrite live edits with starter copies.
The starter copies in this checkout are not automatically updated by history.
To change the defaults for future fresh installs, update the corresponding
`dotfiles/` starter explicitly as well.

Shell modules still load from this checkout. `~/.config/dotfiles/root` records its
location; rerun `script/link common` if you move the checkout. Topic files, host
snippets, `~/.secrets`, `~/.localrc`, and `~/.gitconfig.local` are not enrolled in
history. Keep the checkout for the topic modules and helper scripts.

History is local by default. To share it, connect a **separate private history
repository** with `mise bootstrap dotfiles origin set <private-git-url>`.
The existing dotfiles source repository is not automatically used as a history
origin. On another machine, clone this source checkout and install the base
packages/mise first, then restore the history with
`mise bootstrap --from-git <private-git-url>` and rerun `script/link common` to
record that machine's checkout path. Ongoing synchronization needs Git credentials.

## Tool strategy

- Package manager installs only base system tools and build prerequisites.
- Mise installs runtimes/dev CLIs from `templates/mise/config.toml`: node, python, ruby, go, rust, java, erlang/elixir, neovim, helm, eza, gh, ripgrep, lazygit, rclone, tuicr, etc.
- Devtools are installed through mise in a separate script section: `mise use -g hurl@8.0.1`.
- Optional k8s/gRPC CLIs are installed through mise, not Homebrew: `./script/mise --with-k8s-tools` runs `mise use -g github:txn2/kubefwd kubectl grpcurl`.

The tool categories live in `templates/mise/config.toml`. On a new macOS or
Debian/Ubuntu machine, seed the global config without installing tools:

```sh
./script/mise --no-tools
```

Choose a category to install:

| Category | Command |
| --- | --- |
| Runtimes | `mise run --skip-tools install-runtimes` |
| Development tools: uv, ast-grep, ruff, golangci-lint, hurl, plus Go | `mise run --skip-tools install-dev-tools` |
| Media tools: yt-dlp, mpv, ffmpeg | `mise run --skip-tools install-media-tools` |
| Native system libraries, build tools, and system CLIs | `mise run --skip-tools install-system` |
| Desktop apps on macOS | `mise run --skip-tools install-apps` |
| Development and media tools together | `mise run --skip-tools install-cli-tools` |

`--skip-tools` prevents the task runner from installing unrelated configured tools.
The selected task installs its category using the configured versions.
The system task uses Homebrew on macOS and apt on Debian/Ubuntu, plus Homebrew
on Linux when it is installed. Desktop apps are currently configured only for macOS.

Install all configured tools with `mise bootstrap --only tools`, or apply both
native packages and tools with `mise bootstrap --only packages,tools`.
`mpv` uses mise's conda backend for its native dependencies.

`./script/mise` preserves existing global configs. On an existing machine, merge
the tool entries and install tasks from the template into `~/.config/mise/config.toml`.

- Keeping mise current after the initial install is `./script/mise-upgrade`; it upgrades floating tools and prunes the versions they replace.
- Shell startup activates mise through `topics/common/system/mise.zsh`.

## Ideas borrowed from holman/dotfiles

- Topic-oriented shell snippets.
- `path.zsh` loads first, `completion.zsh` loads last.
- `bin/` is added to `$PATH`.
- `bin/dot` refreshes the repo and re-runs setup.
- Private config lives outside git in `~/.localrc` and `~/.gitconfig.local`.

To enroll another existing configuration file, run `mise bootstrap dotfiles track <path>`.

## Light and dark theme

`bin/theme` switches Ghostty and the herdr sessions inside it, live:

```sh
theme          # toggle
theme light    # or: dark, system (follow macOS), status
```

It rewrites `window-theme` in `~/.config/ghostty/config` and signals Ghostty to
reload. Ghostty picks the matching half of `theme = dark:...,light:...`; herdr
follows through `auto_switch`, `dark_name` and `light_name` in its `[theme]` table.

## macOS lid-closed caffeinate

`topics/macos/system/caffeinate-lid.zsh`, loaded by `.zshrc`, extends `caffeinate -d`: it prevents
the Mac itself from sleeping while the display-awake hold is active, restores
the former setting after the final concurrent holder exits, and reaps stale
holders at the next prompt. Other `caffeinate` invocations are unchanged.

The first `caffeinate -d` call prompts with `sudo -v`, then refreshes its sudo
timestamp while the hold runs so it can restore the setting on exit. If the
password is declined or authentication fails, it warns and runs standard
`caffeinate` without changing the sleep setting. An optional app at
`~/Library/Application Support/CaffeinateLid/CaffeinateLid.app` receives the
holder-directory path to show a menu-bar indicator. Optional `hotspot` and
`hotspot_leave` shell functions join a hotspot while a lid-safe hold is active
and restore the prior network once the last holder exits.

## macOS tiling: OmniWM

[OmniWM](https://github.com/OmniNull/OmniWM) (`cask "omniwm"`) replaces
yabai + skhd (archived in `archive/yabai-skhd/`). Its config is
`~/.config/omniwm/settings.toml`, live-reloaded on save and tracked by mise.

Setup it expects: grant Accessibility and Input Monitoring, keep "Displays
have separate Spaces" on, and keep **one macOS desktop per display**. Windows
on extra native desktops still hold a tile in their OmniWM workspace, which
leaves empty holes in the layout.

All workspaces use the `dwindle` (i3-style) layout: one window fills the
screen, each new one halves the focused tile. Workspaces 1-4 live on the main
display, 5-9 on the secondary. Focus follows the mouse, so new windows open on
the display under the pointer. Dragging a tiled window to another display
snaps it back; move it with the keyboard instead.

| Keys | Action |
|---|---|
| `Option+1-9` | Switch to workspace (on its own display) |
| `Option+Shift+1-9` | Move window to workspace |
| `Option+Arrows` | Focus window |
| `Option+Shift+Arrows` | Move window; crosses to the next display at the edge |
| `Option+Return` | Toggle fullscreen within OmniWM (temporary, snaps back) |
| `Option+Shift+Return` | Toggle native macOS fullscreen |
| `Option+E` / `Option+Shift+E` | Toggle split direction / swap split |
| `Option+Shift+B` | Balance sizes |
| `Option+Shift+L` | Toggle workspace layout (dwindle / niri) |
| `Option+Shift+O` | Overview (Option+drag a window onto a workspace) |
| `Control+Command+Tab` | Focus next display |

`omniwmctl` (IPC enabled) scripts and queries it, e.g.
`omniwmctl query workspaces --format table`.

## Linux caffeinate

The Linux profile seeds `~/.local/bin/caffeinate` and enrolls it in mise
bootstrap tracking. The Bash shim maps the macOS-compatible flags to
`systemd-inhibit`; it uses a direct blocker where permitted and otherwise
prompts for sudo only when lid or sleep inhibition requires it.
