---
name: nixos-env
description: Work safely in NixOS and Nix-managed environments. Use when the host or project uses Nix, NixOS, flakes, devShells, shell.nix, default.nix, devenv, or direnv; when a tool seems missing; or when asked to install packages, build, run, test, or change the system. Covers environment detection, project discovery, nix develop/nix shell/nix run, and confirmation before system rebuilds.
---

# NixOS development

The host is declarative: software comes from the Nix store, and system state is configured, not assembled with ad-hoc installs. Prefer the smallest change: use an available tool directly, then the project's environment, then a transient shell. Leave the host alone unless the user explicitly asks for a system change.

## Detect the environment

Run this once; do not repeat it or scan the filesystem:

```sh
test -e /etc/NIXOS && echo "host: NixOS"
printf 'in_nix_shell=%s\n' "${IN_NIX_SHELL:-unset}"
printf 'direnv_in_envrc=%s\n' "${DIRENV_IN_ENVRC:-unset}"
command -v nix nixos-rebuild direnv || true
nix --version 2>/dev/null || true
```

Then list the project root (not recursively) for Nix files: `flake.nix`, `flake.lock`, `shell.nix`, `default.nix`, `devenv.nix`, `devenv.yaml`, `.envrc`.

- `/etc/NIXOS` exists: NixOS host.
- `nix` exists without `/etc/NIXOS`: Nix tooling is available, but there is no NixOS system to rebuild.
- `IN_NIX_SHELL` is `pure` or `impure`: already inside `nix develop` or `nix-shell`; do not nest another project shell. `nix shell` does not set it.
- `DIRENV_IN_ENVRC` is set: an `.envrc` is being evaluated; do not run another direnv command.
- Use `--impure` only when the project requires it; prefer pure evaluation.
- If `nix` is not on `PATH`, check `/run/current-system/sw/bin/nix` and `/nix/var/nix/profiles/default/bin/nix` before concluding it is absent.

Do not run `find /nix/store`, walk `/nix`, or probe dozens of binaries.

## Choose the execution context

| Need | Use |
| -- | -- |
| Tool already on `PATH` and compatible | Run it directly |
| Project build environment (compiler, libraries, hooks) | `nix develop` |
| One or more tools for a few commands | `nix shell` |
| Run an application or package once | `nix run` |
| Build a Nix package or check | `nix build` |
| Legacy `shell.nix` project | `nix-shell` |

## Hard rules

- Quote flake references: `"nixpkgs#hello"`, not `nixpkgs#hello`; unquoted `#` can trigger zsh globbing.
- Never use `apt`, `dnf`, `pacman`, `zypper`, `apk`, `brew`, or `emerge`.
- Never run `nix profile install` or `nix-env -i` for a project task. Prefer `nix shell`, `nix run`, or the project's `devShell`.
- Never edit files under `/nix/store`, recursively search it, delete store paths, or run garbage collection without an explicit request.
- Do not run `nix flake update`, edit `flake.lock`, or change inputs unless the user asks.
- Flakes only see Git-tracked files. Stage new files with `git add`; do not commit unless asked.
- System changes (`nixos-rebuild`, `/etc/nixos`, home-manager, profiles, garbage collection) require an explicit request. Confirm the host and command first; never rebuild just to make a missing command appear.
- Bare `--flake` is valid: it uses the current directory and current hostname. Run it from the flake root; use `".#<host>"` when the hostname may not match.
- Do not disable the sandbox, fake a hash, or bypass a license check.

## References

Read only the row that matches the current task; do not load references preemptively.

| File | Read only when |
| -- | -- |
| [nix-usage.md](references/nix-usage.md) | About to pass flags/pipes to `nix develop`/`shell`/`run`/`build`, run `nix eval`, `nix flake check`, or `nix fmt`, or debug flake lock/Git visibility. |
| [tools-and-dependencies.md](references/tools-and-dependencies.md) | A command is missing, or a package/dependency must be added or changed.  |
| [system-changes.md](references/system-changes.md) | The user explicitly asks to change OS configuration, services, users, firewall, boot, home-manager, or to rebuild or roll back.  |
| [troubleshooting.md](references/troubleshooting.md) | A Nix command failed and the cause is not obvious.  |
