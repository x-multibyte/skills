# Agent Skills

A collection of skills for AI coding agents by `x-multibyte`. Skills are packaged instructions, references, and scripts that extend agent capabilities.

Skills follow the [Agent Skills](https://agentskills.io/) format.

[![skills.sh](https://skills.sh/b/x-multibyte/skills)](https://skills.sh/x-multibyte/skills)

## Installation

### As an Antigravity Plugin (All Skills)

Install this repository directly as an [Antigravity Plugin](https://antigravity.google/docs/build-plugins):

```bash
# Install from GitHub
agy plugin install https://github.com/x-multibyte/skills

# Or clone and install locally
git clone https://github.com/x-multibyte/skills.git
agy plugin install ./skills
```

### Individual Skills (`skills.sh` CLI)

Install all skills or a specific skill using the `skills` CLI:

```bash
# List available skills
npx skills add x-multibyte/skills --list

# Install a specific skill
npx skills add x-multibyte/skills --skill <skill-name>
```

### Manual Installation

**Antigravity (project-scoped or global):**

```bash
# Workspace-scoped (recommended for team repos)
cp -r skills/<skill-name> .agents/skills/

# Global (all projects)
cp -r skills/<skill-name> ~/.gemini/config/skills/
```

**Claude Code:**

```bash
cp -r skills/<skill-name> ~/.claude/skills/
```

## Available Skills

> Add new skills under `skills/<skill-name>/` and document them here.

## Repository Structure

```text
.
├── .antigravity-plugin/
│   └── plugin.json                 # Antigravity plugin manifest
├── .github/workflows/
│   └── agent-skills-discovery.yml  # Validates skills and publishes discovery releases
├── assets/
│   └── logo.svg                    # Plugin icon (1:1 square SVG)
├── scripts/
│   └── build-discovery-index.mjs   # Builds dist/index.json and skill archives
├── skills/                         # Individual skill directories
│   └── <skill-name>/
│       ├── SKILL.md                # Required: frontmatter metadata & instructions
│       ├── references/             # Optional: supporting docs loaded on demand
│       ├── scripts/                # Optional: executable .sh / .mjs helpers
│       ├── examples/               # Optional: reference implementations
│       ├── resources/              # Optional: templates, schemas, or data files
│       └── lib/                    # Optional: shared code for scripts
├── AGENTS.md                       # Guidelines for AI agents contributing to this repo
├── CLAUDE.md                       # Claude Code guidelines (mirrors AGENTS.md)
├── package.json
└── skills.sh.json                  # Skill groupings for skills.sh
```

## Contributing

See [AGENTS.md](./AGENTS.md) for naming conventions, `SKILL.md` format, context-efficiency best practices, and script requirements.
