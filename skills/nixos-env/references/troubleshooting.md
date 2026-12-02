# Troubleshooting

| Symptom | Likely cause | First check |
| -- | -- | -- |
| `command not found` | Wrong context or tool not declared | `command -v`, project `devShell` |
| `file not found` inside a flake | Untracked file | `git status`, `git add` |
| Attribute missing | Wrong output name or system | `nix flake show`, `nix eval` |
| Lock mismatch | Inputs changed | `nix flake metadata`; do not update without asking |
| Hash mismatch | Source or hash changed | Inspect the source; never fake the hash |
| Unfree package | License configuration | Report the license and options |
| Build failure | Dependency, sandbox, or code error | `nix log`, build log, `-L` |
| Permission denied | Immutable store or wrong user | Inspect; use `sudo` only when required |
| Network or cache failure | Substituter or offline setting | `nix config show`, retry |
| direnv not loading | Not allowed or stale cache | `direnv status`, `direnv reload` |
