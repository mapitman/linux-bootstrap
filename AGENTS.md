# AGENTS.md

Linux workstation bootstrap scripts for Debian, Ubuntu, Pop!_OS, Fedora, and Arch.

Also read `.agents/AGENTS.md` for general rules.

## Entrypoint

```sh
source <(curl -fsSL https://raw.githubusercontent.com/mapitman/linux-bootstrap/main/bootstrap)
```

The root `bootstrap` reads `ID` from `/etc/os-release` and sources `<distro>/bootstrap` from the `main` branch on GitHub. Each distro `bootstrap` then sources the other scripts the same way.

## Core rules

- Scripts are sourced into the current shell, not executed in a subshell. `exit` in a sourced script exits the caller shell, so use `return`.
- Keep the `source <(curl -fsSL ...)` pattern working. Every script is fetched from `main` by raw URL, so a new script is only reachable after it merges.
- Make every installer idempotent. Check for an existing install and skip it.
- Preserve distro-specific package manager flags and the update/upgrade flow.
- Reuse `generic/` helpers instead of duplicating logic.
- Do not add the Griffo apt repo. It is paywalled.
- Preserve interactive prompts unless you add an explicit non-interactive variant.
- On Debian-based distros, use `apt-get` in scripts, not `apt`.
- Share identical Debian-family scripts with symlinks. Today the only one is `ubuntu/install-makemkv`, which links to `debian/install-makemkv`.
- On Arch and Fedora, keep separate scripts without symlinks.

## Layout

| Path | Contents |
|---|---|
| `bootstrap` | Routes by distro. |
| `debian/` | `bootstrap`, `install-packages`, `install-dev-packages`, `install-desktop-packages`, `install-makemkv`, `install-zfs`, `install-3d-printing-packages`. |
| `ubuntu/` | `bootstrap`, `install-essential-packages`, `install-dev-packages`, `install-desktop-packages`, `install-media-cli-tools`, `install-optical-disc-packages`, and the `install-makemkv` symlink. |
| `pop_os/` | `bootstrap`, `install-packages`, `install-makemkv`, `install-optical-disc-packages`. |
| `fedora/` | `bootstrap`, `install-packages`, `set-hostname`. |
| `arch/` | `bootstrap`, `install-essential-packages`. Incomplete. |
| `generic/` | Shared helpers, listed below. |
| `test/` | Docker tests, QEMU scripts, and `test/README.md`. |
| `scripts/check.sh` | Runs `bash -n` and ShellCheck on all bash scripts. |

Helpers in `generic/`:

- Setup: `create-ssh-key`, `create-directories`, `add-user-to-groups`, `github-auth-login`, `github-auth-logout`, `install-zsh-customizations`.
- Themes: `install-eza-themes`, `install-tmux-catppuccin-theme`, `install-kitty-catppuccin-theme`.
- Tools: `homebrew`, `install-jetbrains-tools`, `install-claude-code`, `install-rtk`, `install-herdr`, `install-bitwarden-cli`, `install-mise-tools`.

## Debian bootstrap flow

`debian/bootstrap` runs these steps in order:

1. `generic/create-ssh-key`
2. `debian/install-packages`
3. Prompt "Install development tools?": `debian/install-dev-packages`, then `install-claude-code`, `install-rtk`, `install-herdr`, `install-mise-tools`.
4. `generic/install-bitwarden-cli`
5. `generic/install-eza-themes`
6. Prompt "Install ZFS?": `debian/install-zfs`.
7. Prompt "Install desktop apps?": `debian/install-desktop-packages`, optional prompts for makemkv and 3D printing tools, then `install-jetbrains-tools` and the kitty theme.
8. `install-zsh-customizations`, `create-directories`, `github-auth-login`, `add-user-to-groups`.

Where each kind of item goes:

- CLI tools and extra apt repos (Charm, Tailscale): `debian/install-packages`. It also downloads `.deb` and binary releases from GitHub (mdview, agg).
- Compilers, SDKs, mise, rustup: `debian/install-dev-packages`.
- GUI apps, GUI repos (VS Code, Chrome, Claude Desktop), kitty, flatpaks, GNOME extensions, Steam, libvirt: `debian/install-desktop-packages`.
- Tools with no apt package that install the same way on every distro: a new `generic/install-*` script.

## Validate changes

Run these before you commit:

```sh
bash scripts/check.sh   # bash -n, plus ShellCheck when installed
just test-syntax        # syntax checks through the test runner
just lint               # ShellCheck at error severity
just test-debian        # Docker test on Debian trixie
```

Other `just` recipes: `test` (Ubuntu 24.04), `test-all`, `test-debian-all`, `quick`, `ci`, `clean`. Run `just` to list them.

## Tests and CI

- `.github/workflows/ci.yml`: `bash -n` and ShellCheck (errors only).
- `.github/workflows/test-debian.yml`: Docker test on Debian trixie only. It runs on changes to `debian/`, `generic/`, `bootstrap`, and `test/`.
- `.github/workflows/test-ubuntu.yml`: Docker tests on Ubuntu 24.04 and 25.10.
- The Debian test runs only `debian/install-packages` and `debian/install-dev-packages`. It never runs the desktop script or the `generic/` installers.
- The Debian test then checks a fixed package list in `test/docker/run-tests-debian.sh`. When you add an apt package to either script, add it to that list.

## Commit messages

- Use the imperative mood in the subject line, for example `Add Debian desktop packages script`.
- Keep the subject specific to one change.
- Explain why in the body, especially for package additions and removals.
- Name the validation steps you ran.
