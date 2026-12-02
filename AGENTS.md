# AGENTS.md

## Skill Routing (For Host / Target Projects)

If you are operating inside a NixOS host or a Nix-managed project, read `skills/nixos-env/SKILL.md` before running shell commands, installing tools, or editing Nix files.

* Follow the progressive disclosure rules inside `SKILL.md`: load files from `skills/nixos-env/references/` **only** when the current task matches their trigger condition.
* Never treat `skills/nixos-env/` as general documentation to read all at once.

## Installation Guard (When Asked to Install This Skill)

Before copying or linking `skills/nixos-env` into the user's global agent config (`~/.config/opencode/skills`, `~/.claude/skills`, etc.), verify that the host actually uses Nix:

```sh
test -e /etc/NIXOS || command -v nix >/dev/null 2>&1
```

* **If neither exists**: stop and warn the user that no Nix or NixOS was detected, so a global install would only add noise to their agent context. Ask for explicit confirmation before proceeding (for example, if they manage NixOS hosts remotely).
* **If Nix or NixOS is present**: proceed with installation into the requested agent's skill directory.

Copy only `skills/nixos-env/`. Do not copy this `AGENTS.md` or the rest of the repository into the user's config.

## Repository Conventions (When Editing This Repo)

When modifying skills or references in this repository:

* **Keep lines unwrapped:** Write one sentence or bullet point per line. Do not hard-wrap paragraphs at 80 columns.
* **Preserve progressive disclosure:** Keep `SKILL.md` focused on discovery, execution matrix, hard rules, and reference routing. Move deep flags, edge cases, and troubleshooting into `skills/nixos-env/references/`.
* **Zero duplication:** Do not repeat commands, tables, or rules across `SKILL.md` and `references/`.
* **Token density:** Write imperative, concise rules. Avoid tutorial explanations of basic Nix concepts.
