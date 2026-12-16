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

- On current NixOS (`nixos-rebuild-ng`), bare `--flake` resolves to `.`. Run it from the flake root.
- The host attribute defaults to the current hostname and must exist under `nixosConfigurations`. Check `hostname` and `nix flake show`; use `".#<host>"` if they do not match.

## Safe sequence

```sh
nixos-rebuild build --flake ".#<host>"
nixos-rebuild test --flake ".#<host>" -S
nixos-rebuild switch --flake ".#<host>" -S
```

- Add an explicit attribute when needed: `--flake ".#<host>"`.
- `build` needs no elevation; `test` and `switch` take `-S` so only activation commands run elevated after an explicit password prompt.
- Run only the step the user asked for; do not chain `build`, `test`, and `switch` automatically.
- Keep `flake.lock` owned by the user: never prefix the rebuild with `sudo`; use `--no-write-lock-file` for read-only checks.
- Home-manager changes are separate: `home-manager switch --flake ".#<user>@<host>"`. Treat them as system changes.

## Rollback

```sh
nixos-rebuild switch --rollback -S
nixos-rebuild list-generations
```

Do not run garbage collection or delete generations while a rollback may still be needed.
