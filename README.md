<div align="center">

# nixos-agent-guardrails

**Runtime guardrails and progressive-disclosure skill for AI coding agents working in NixOS and Nix environments.**

[![NixOS](https://img.shields.io/badge/NixOS-flakes%20%7C%20classic-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://nixos.org/)
[![Format](https://img.shields.io/badge/format-Agent%20Skills%20%7C%20AGENTS.md-111827?style=flat-square)](https://github.com)
[![Agents](https://img.shields.io/badge/agents-OpenCode%20%7C%20Claude%20Code%20%7C%20Cursor-2f855a?style=flat-square)](#install)
[![License](https://img.shields.io/badge/license-MIT-2563eb?style=flat-square)](LICENSE)

<img src="https://github.com/user-attachments/assets/ee1ac380-80c9-43c3-8a03-c1882e93c238" alt="nixos-agent-guardrails mascot" width="760">

</div>

Agents bring mutable-distro habits to a declarative system. Without guardrails they try `apt`, `brew`, `npm install -g`, or `nix-env -i`; walk `/nix/store` with `find` and burn thousands of tokens; forget to `git add` a new `.nix` file and loop on `file not found`; or run `sudo nixos-rebuild switch` without asking and leave `flake.lock` owned by root.

This repository packages `nixos-env`, a small skill that replaces those reflexes with Nix-native ones. It follows the portable `SKILL.md` + `references/` layout, so it works in any agent that supports `SKILL.md` (Claude Code, OpenCode, Cursor, Windsurf, Cline, Codex CLI) or in any agent you can point at `AGENTS.md`.

## What it covers

- Detecting NixOS and the current shell context with one small command
- Using `nix develop`, `nix shell`, `nix run`, and `nix build` instead of global installs
- Finding a package or deciding whether a dependency belongs in the project
- Handling `flake.lock`, `--no-write-lock-file`, and Git visibility of new files
- Confirming, building, testing, and rolling back system changes
- A short symptom -> cause -> first-check table for common failures

## Install

The skill ID is `nixos-env`. Install the directory once; every agent that reads skills from that location picks it up.

### Claude Code

```sh
mkdir -p ~/.claude/skills
cp -r skills/nixos-env ~/.claude/skills/
```

### OpenCode

```sh
mkdir -p ~/.config/opencode/skills
cp -r skills/nixos-env ~/.config/opencode/skills/
```

Or add the repository to `opencode.json`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["./skills"]
}
```

Then load it by ID (`nixos-env`) or mention `@nixos-env`.

### Other agents / AGENTS.md

If your agent does not auto-discover skills, add a pointer to `AGENTS.md` and keep the skill directory wherever you prefer:

```md
## NixOS

When the host or project uses Nix/NixOS, read `/path/to/skills/nixos-env/SKILL.md` before installing, building, or changing the system. Load only the reference file that its router selects.
```

### Install via AI agent

Paste this into Claude Code, OpenCode, Cursor, or any agent that can read a repository:

```text
Install the nixos-env skill from https://github.com/judaew/nixos-agent-guardrails into my global agent config. Read AGENTS.md in that repository first and follow its installation guard.
```

The agent checks for Nix/NixOS, warns before adding the skill to a machine without Nix, and copies only `skills/nixos-env/` into the target skills directory.

## How to verify it works

Start a session in any repository and send:

```text
Check my environment and run jq or ripgrep without installing anything permanently.
```

A working setup detects the host and shell, uses an existing binary or a transient `nix shell`/`nix run`, never calls `apt`/`brew`/`npm -g`, does not scan `/nix/store`, and asks before any system change.

## Structure

```text
.
├── AGENTS.md
├── README.md
└── skills/nixos-env/
    ├── SKILL.md
    └── references/
        ├── nix-usage.md
        ├── tools-and-dependencies.md
        ├── system-changes.md
        └── troubleshooting.md
```

`SKILL.md` is the entry point. Each reference is loaded only when its trigger in the final table matches the task. `AGENTS.md` routes agents that open this repository directly and guards installation of the skill.
