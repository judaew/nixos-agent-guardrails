# Nix usage

## Running project commands

```sh
nix develop -c <command>
nix develop ".#<name>" -c <command>
nix-shell --run '<command>'
nix shell <installable> -c <command>
```

- If the project declares a `devShell`, use it; do not reconstruct it with ad-hoc packages.
- `-c` does not parse shell syntax. For pipes or `&&`, use `-c sh -c '<script>'`.
- Use `--inputs-from .` to take `nixpkgs` from the project's lock: `nix shell --inputs-from . "nixpkgs#<attr>"`.

## Flags that matter

- `nix run ... -- <args>`: everything after `--` goes to the application.
- `nix build ... --no-link --print-out-paths`: print the store path without leaving `result`; add `-L` for build logs.
- `nix build ".#<package>"` builds the Nix package, not the project's own build command.
- `nix flake check`: evaluates and builds checks; `--no-build` evaluates only.
- `nix fmt`: uses `formatter.<system>`; `nix fmt -- <flag>` forwards `<flag>`.
- `nix fmt -- --check .` checks read-only only when active formatter accepts `--check`; `nixfmt` does, `nixfmt-tree` does not.
- `nixfmt-tree` / `treefmt` `--fail-on-change` checks after formatting in place; check read-only in a disposable checkout.
- Raw `nixfmt FILE` formats in place; `nixfmt -c FILE` checks read-only.

## Evaluate one value

```sh
nix eval ".#nixosConfigurations.moonstone.config.programs.gnupg.agent.pinentryPackage" --no-write-lock-file
nix eval "nixpkgs#hello.name"
nix eval --expr '""'
```

- `nix eval` takes `installable`, `--expr`, or `--file`; bare `nix eval` targets current flake default package, not an empty expression.
- No `""` placeholder. `nix eval ""` is empty `installable`; `nix eval --expr '""'` evaluates empty string.
- `nix eval` prints evaluated value; derivation output doesn't mean package built. Use `nix build` or `nix flake check`.
- Keep stderr/status. Do not append `2>/dev/null`, `|| true`, `;`, or incomplete `nix eval`. Chain `&&`, separate calls, or run independent checks separately; `;` runs next command on failure.

## Flake lock and inputs

- `flake.lock` is the reproducibility boundary. Do not run `nix flake update`, edit the lock, or use `--recreate-lock-file` or `--update-input` unless asked.
- Inspect with `nix flake metadata`. Flake commands may write a missing lock; add `--no-write-lock-file` when the tree must stay untouched.
- If the lock is missing or inconsistent, report it and ask before refreshing.

## Git visibility

- In a Git repository, flakes see only tracked files. Untracked files are invisible: `git status --short`, then `git add <path>`.
- Modified tracked files are visible; do not commit unless asked.
- Without `.git`, the directory is copied as-is. Do not copy the project to `/tmp` to bypass Git behavior.

## Verify

- Run the narrowest check first, then broaden if the change crosses boundaries.
- Report the commands run and any skipped checks.
- Do not silently skip a failing check or narrow the test set.
