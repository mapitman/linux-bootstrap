# AGENTS.md

Linux workstation bootstrap scripts for Ubuntu, Debian, Pop!_OS, Fedora, and Arch.

Also read `.agents/AGENTS.md` for general rules.

## Entrypoint

```sh
source <(curl -fsSL https://raw.githubusercontent.com/mapitman/linux-bootstrap/main/bootstrap)
```

The script reads `ID` from `/etc/os-release` and sources the matching `<distro>/bootstrap`.

## Core rules

- Scripts are sourced into the current shell, not executed in a subshell. `exit` in a sourced script exits the caller shell, so use `return`.
- Keep the `source <(curl -fsSL ...)` usage pattern working.
- Preserve distro-specific package manager flags and the update/upgrade flow.
- Reuse `generic/` helpers instead of duplicating logic.
- Preserve interactive prompts unless you add an explicit non-interactive variant.
- Make every installer idempotent. Check for an existing install and skip it.
- On Debian-based distros, use `apt-get` in scripts, not `apt`.
- On Debian-based distros, share identical scripts with symlinks (for example `ubuntu/install-makemkv` links to `debian/install-makemkv`).
- On Arch and Fedora, keep separate scripts without symlinks.

## Structure

- `bootstrap`: routes by distro.
- `ubuntu/`, `debian/`, `pop_os/`, `fedora/`, `arch/`: distro scripts, each with a `bootstrap` orchestrator.
- `generic/`: shared helpers.
  - Setup: ssh key, zsh customizations, directories, groups, GitHub auth.
  - Themes: eza, tmux, Ghostty.
  - Tools: Homebrew, JetBrains Toolbox, Claude Code, rtk, herdr, Bitwarden CLI, mise tools.
- `test/`: Docker and QEMU test infrastructure.
- `scripts/check.sh`: syntax and ShellCheck checks.

## Debian bootstrap layout

- `debian/install-packages`: CLI essentials, apt repos for Charm and Tailscale, and GitHub `.deb` downloads.
- `debian/install-dev-packages`: compilers, SDKs, mise, rustup, and cargo-deb.
- `debian/install-desktop-packages`: GUI apps, Chrome and Claude Desktop repos, flatpaks, GNOME extensions.
- `debian/install-makemkv` and `debian/install-3d-printing-packages`: optional, behind prompts.

## Validate changes

```sh
bash scripts/check.sh
just test-syntax
just lint
just test-debian
```

CI runs `.github/workflows/ci.yml` (syntax and ShellCheck) and the Docker tests for Ubuntu and Debian.

## Commit messages

- Use the imperative mood in the subject line, for example `Add Debian desktop packages script`.
- Keep the subject specific to one change.
- Explain why in the body, especially for package additions and removals.
- Name the validation steps you ran when relevant.
