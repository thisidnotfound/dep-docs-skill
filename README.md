# dep-docs — Claude Code Skill

A Claude Code skill that fetches live API documentation for the exact package versions installed in your project before writing any code. Eliminates bugs caused by Claude coding against stale library knowledge from training data.

## The Problem It Solves

Claude's training data has a cutoff. Libraries evolve. When you're using `react@19`, `fastapi@0.110`, or `tokio@1.36`, Claude might be writing code against an older API — using methods that were renamed, removed, or changed.

`dep-docs` reads your lockfile, finds the exact installed version, and fetches current docs before touching a line of code.

## What It Does

1. **Reads the lockfile** (not the manifest) — gets the exact version that's actually running
2. **Fetches the changelog** for that version — surfaces breaking changes and deprecations
3. **Fetches the API docs** — actual method signatures, options shapes, current behavior
4. **Flags version gaps** — if you're far behind latest, notes security patches or major features you're missing

## Installation

```bash
mkdir -p ~/.claude/skills/dep-docs
cp SKILL.md ~/.claude/skills/dep-docs/SKILL.md
```

Or clone:

```bash
git clone https://github.com/thisidnotfound/dep-docs-skill ~/.claude/skills/dep-docs
```

## Usage

### Automatic
Triggers when Claude is about to use a third-party library in a coding task.

### Manual
```
/dep-docs
/dep-docs express
/dep-docs react react-router
/dep-docs sqlalchemy
```

## Supported Ecosystems

| Ecosystem | Manifest | Lockfile Used |
|-----------|----------|---------------|
| Node.js | `package.json` | `package-lock.json`, `yarn.lock`, `pnpm-lock.yaml` |
| Python | `requirements.txt`, `pyproject.toml` | `poetry.lock`, `uv.lock` |
| Rust | `Cargo.toml` | `Cargo.lock` |
| Go | `go.mod` | `go.sum` |
| Ruby | `Gemfile` | `Gemfile.lock` |

## Requirements

- [Claude Code](https://claude.ai/code) CLI

## License

MIT
