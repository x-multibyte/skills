# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Cursor, Copilot, etc.) when working with code in this repository.

## Repository Overview

A collection of skills for AI coding agents (`x-multibyte/skills`), distributed both via `skills.sh` and as an [Antigravity Plugin](https://antigravity.google/docs/build-plugins) (`.antigravity-plugin/plugin.json`). Skills follow the [Agent Skills](https://agentskills.io/) and [Antigravity Skills](https://antigravity.google/docs/skills) specifications.

> **Note:** Root `AGENTS.md` is contributor guidance for this repository and is intentionally ignored when installed as an Antigravity plugin. Plugin-scoped always-on rules belong in `rules/AGENTS.md`.

## Creating a New Skill

### Directory Structure

```text
skills/
  {skill-name}/           # kebab-case directory name
    SKILL.md              # Required: skill definition
    scripts/              # Optional: executable scripts (chmod +x)
      {script-name}.sh    # Bash scripts
      {script-name}.mjs   # Node scripts
    references/           # Optional: supporting docs loaded on demand
    examples/             # Optional: reference implementations
    resources/            # Optional: templates, schemas, or data files
    lib/                  # Optional: shared code for scripts
```

### Naming Conventions

- **Skill directory**: `kebab-case` (e.g., `code-review`, `release-helper`)
- **SKILL.md**: Always uppercase, always this exact filename
- **Scripts**: `kebab-case.sh` or `kebab-case.mjs` (e.g., `run.sh`, `collect-signals.mjs`)
- **Frontmatter `name`**: Must match `^[a-z0-9]+(?:-[a-z0-9]+)*$` (1–64 chars) and be unique across `skills/`
- **Frontmatter `description`**: 1–1024 chars

### SKILL.md Format

```markdown
---
name: {skill-name}
description: {One sentence describing when to use this skill. Include trigger phrases.}
---

# {Skill Title}

{Brief description of what the skill does.}

## How It Works

{Numbered list explaining the skill's workflow}

## Usage

{Commands, arguments, and 2-3 common usage examples}

## Output

{Show example output users will see}

## Troubleshooting

{Common issues and solutions}
```

### Best Practices for Context Efficiency

Skills are loaded on-demand — only the skill name and description are loaded at startup. The full `SKILL.md` loads into context only when the agent decides the skill is relevant. To minimize context usage and stay within Antigravity's runtime budgets:

- **Keep `SKILL.md` under 500 lines and 24 KB** — put detailed reference material in `references/` (Antigravity's per-read ceiling is 800 lines / 45 KiB, and preloaded body limit is 24 KB)
- **Write specific descriptions in third person** — helps the agent know exactly when to activate the skill
- **Use progressive disclosure** — reference supporting files that get read only when needed
- **Prefer scripts over inline code** — script execution doesn't consume context (only output does)
- **File references work one level deep** — link directly from `SKILL.md` to supporting files

### Script Requirements

- Bash scripts: use `#!/bin/bash` and `set -e`
- Node scripts: use `#!/usr/bin/env node` and `.mjs`
- Mark executable scripts with `chmod +x` (`0755`)
- Write status messages to stderr
- Write machine-readable output (JSON) to stdout
- Include a cleanup trap for temp files when scripts create them
- Reference scripts by relative path, for example `node scripts/{script}.mjs`

### Validation

After committing changes under `skills/`, validate both the discovery index and the Antigravity plugin manifest locally:

```bash
# Validate Agent Skills discovery index
node scripts/build-discovery-index.mjs https://example.com/skills

# Validate Antigravity plugin manifest and bundled skills
agy plugin validate .
```

### End-User Installation

**Antigravity Plugin (all skills):**

```bash
agy plugin install https://github.com/x-multibyte/skills
```

**`skills.sh` CLI (individual skill):**

```bash
npx skills add x-multibyte/skills --skill {skill-name}
```

**Manual installs:**

- **Antigravity (workspace):** `cp -r skills/{skill-name} .agents/skills/`
- **Antigravity (global):** `cp -r skills/{skill-name} ~/.gemini/config/skills/`
- **Claude Code:** `cp -r skills/{skill-name} ~/.claude/skills/`
