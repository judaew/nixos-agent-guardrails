# Tools and dependencies

## Find a tool

1. `command -v <tool>` in the current shell.
2. If missing, check whether the current shell is the project's `devShell`.
3. If not, check whether the project declares the tool; if it does, enter the project environment.
4. Otherwise locate a package: `nix-locate --bin <tool>` when a `nix-index` database exists, or `nix search nixpkgs <term>`.
5. Use `nix shell` or `nix run` for one-off use; add the tool to the project only when the task requires it.

- Do not search `/nix/store`; do not install globally.
- When the version matters, use the project's flake output or `nix shell --inputs-from . "nixpkgs#<attr>"`.

## Add a dependency

- Follow the existing style; add the smallest set of packages.
- `flake.nix` devShell `buildInputs`, `shell.nix` `buildInputs`, or `devenv.nix` `packages`.
- Do not update unrelated inputs or the lock without asking.

## Build-time vs runtime

- `nativeBuildInputs`: tools executed during the build (compilers, generators, `pkg-config`).
- `buildInputs`: libraries linked or used by the result.
- Runtime-only tools belong in a wrapper; a missing runtime library is not a reason to install it system-wide.
