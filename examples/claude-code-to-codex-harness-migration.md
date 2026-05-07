---
name: "Claude Code to Codex Harness Migration"
description: "Instructions for migrating an AI coding setup from Claude Code to Codex without treating CLAUDE.md and AGENTS.md as equivalent. The template keeps source code untouched, separates portable rules from tool-specific behavior, and asks the agent to record hooks, MCP servers, skills, and validation gaps before editing project files."
category: "DevOps"
author: "unitedideas"
authorUrl: "https://bringyour.ai/claude-code-to-codex"
tags: ["agents-md", "codex", "claude-code", "mcp", "migration"]
lastUpdated: "2026-05-07"
---

# Claude Code to Codex Harness Migration

## Project Overview

This template is for projects moving an existing Claude Code setup into Codex.
The goal is not file parity. The goal is behavioral parity where possible, and
explicit validation notes where behavior does not map cleanly.

Treat the application source as read-only until the migration audit is complete.
The first pass should inspect instructions, skills, hooks, MCP config, memory,
and validation commands. Only then should Codex edit product code.

## Tech Stack

- Claude Code source harness with `CLAUDE.md`, optional `.claude/agents/`, skills,
  hooks, MCP config, and session handoff files
- Codex target harness with `AGENTS.md`, Codex skills, MCP config, local memory,
  and project validation commands
- Git for tracked migration artifacts and reviewable diffs
- Optional local migration tool such as Bring Your AI for previewing and applying
  portable harness moves

## Project Structure

```text
project-root/
├── AGENTS.md
├── CLAUDE.md
├── .claude/
│   ├── agents/
│   ├── skills/
│   └── hooks/
├── .codex/
│   ├── skills/
│   └── migration-notes/
├── mcp.json
└── scripts/
    └── validate-migration.sh
```

## Development Guidelines

### Preserve Intent Before Syntax

Read `CLAUDE.md` and identify durable project intent before rewriting anything.
Move rules that describe repository behavior into `AGENTS.md`. Keep Claude-only
lifecycle behavior as notes unless Codex has an equivalent mechanism.

### Separate Portable And Non-Portable State

Portable state usually includes project conventions, commands, directory maps,
MCP server names, and validation expectations.

Non-portable state usually includes hook execution semantics, tool permission
models, per-agent lifecycle rules, desktop/browser assumptions, and any secret
lookup behavior tied to a specific local machine.

### Never Flatten Hooks Into Advice

If a Claude hook blocked unsafe behavior, do not convert it into a vague sentence.
Record the original hook, the risk it controlled, and the Codex replacement:

```markdown
## Migration Notes

- Claude hook: `pre_tool_check.py`
- Controlled risk: prevents commands that print secrets or process env
- Codex target behavior: keep as an external validation script until a native hook
  equivalent exists
- Required check before code edits: run `scripts/validate-migration.sh`
```

### Validate Before Editing Code

Before product code changes, run the migration validation command and record the
result in `migration-notes/validation.md`.

```bash
bringyour preview --from claude-code --to codex
bringyour migrate --from claude-code --to codex --policy merge
scripts/validate-migration.sh
```

### Keep Secrets Out Of Migration Artifacts

Do not copy API keys, OAuth tokens, SSH keys, cookies, browser profiles, or local
credential helper output into `AGENTS.md` or migration notes. Store only the
service name and the safe lookup pattern.

Good:

```text
Read the Stripe key from the local secret store at execution time.
```

Bad:

```text
STRIPE_SECRET_KEY=sk_live_...
```

## Example Code

Use a small validation script so Codex can prove the migrated setup is safe
before it starts changing application files.

```bash
#!/usr/bin/env bash
set -euo pipefail

test -f AGENTS.md
grep -q "Validation" AGENTS.md
test -d .codex/migration-notes

if grep -R "sk_live_\\|BEGIN .*PRIVATE KEY\\|ghp_" AGENTS.md .codex/migration-notes; then
  echo "secret-like content found in migrated instructions" >&2
  exit 1
fi

echo "migration instructions present and no obvious secret material found"
```

## Common Pitfalls

- Assuming `CLAUDE.md` and `AGENTS.md` have the same load order.
- Treating a missing hook equivalent as "ported" because the warning text was
  copied into the target file.
- Importing session transcripts as active instructions instead of archived
  context.
- Moving local MCP config without recording secret-helper dependencies.
- Starting product-code edits before validating the migrated harness.

## Out Of Scope

- Uploading harness files, memory, or secrets to a hosted migration service.
- Making Codex imitate Claude Code exactly.
- Replacing project-specific validation with generic prompt advice.
