# System changes

Only act on an explicit, unambiguous request. Before running anything, confirm:

- what will change and on which host;
- the exact command;
- whether a reboot is required;
- how to roll back.

If the request is ambiguous, ask. Never rebuild to make a missing command appear.

## Flake-based rebuilds

| Command | Flake source | Host attribute |
| -- | -- | -- |
| `nixos-rebuild switch` | `/etc/nixos/flake.nix` if it exists, otherwise legacy configuration | — |
| `nixos-rebuild switch --flake` | current directory (`.`) | current hostname |
| `nixos-rebuild switch --flake ".#moonstone"` | current directory | `moonstone` |
| `nixos-rebuild switch --flake "/path/to/configuration#moonstone"` | explicit path | `moonstone` |

- On current NixOS (`nixos-rebuild-ng`), bare `--flake` resolves to `.`. Run it from the flake root; `sudo` preserves the working directory, but `sudo -i` and an explicit `cd` do not.
- The host attribute defaults to the current hostname and must exist under `nixosConfigurations`. Check `hostname` and `nix flake show`; use `".#<host>"` if they do not match.

## Safe sequence

```sh
sudo nixos-rebuild build --flake
sudo nixos-rebuild test --flake
sudo nixos-rebuild switch --flake
```

- Add an explicit attribute when needed: `--flake ".#<host>"`.
- Run only the step the user asked for; do not chain `build`, `test`, and `switch` automatically.
- Home-manager changes are separate: `home-manager switch --flake ".#<user>@<host>"`. Treat them as system changes.
- If the lock file is incomplete, a root rebuild can create or rewrite it with root ownership. Keep `flake.lock` owned by the user; use `--no-write-lock-file` for read-only checks.

## Rollback

```sh
sudo nixos-rebuild --rollback switch
nixos-rebuild list-generations
```

Do not run garbage collection or delete generations while a rollback may still be needed.
