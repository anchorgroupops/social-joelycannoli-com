# CLAUDE.md — social.joelycannoli

**North Star:** Build and deploy social.joelycannoli.com as the social automation layer for the AnchorGroup project.

## Project Description
This repository is a placeholder for `social.joelycannoli.com` — a social site or automation layer under the AnchorGroup umbrella. No stack, framework, or source files have been chosen or committed yet; all scaffolding decisions require explicit confirmation before proceeding.

## Operating Principles (Karpathy)
- **Data First**: define schemas and data contracts before writing code
- **Surgical Changes**: only touch what was explicitly asked — no unrequested cleanup
- **Simplicity First**: simplest working solution; no premature abstractions
- **Goal-Driven**: validate output against North Star before declaring done
- **One Task Per Message**: single clear purpose per prompt yields better results

## Stack
**Status: Undecided.** No source files exist. Do not assume or scaffold any framework without explicit user confirmation.

## Project Structure
```
social.joelycannoli.com/
└── .git/                   # Git repo metadata only — no source committed
    ├── config              # No remote configured; branch is 'main'
    └── FETCH_HEAD          # Exists but empty — no fetches performed
```
Nothing else exists on disk. Everything must be scaffolded from scratch.

## Working Rules
1. **Scaffold before coding** — no source files exist; agree on stack and structure before writing any code
2. **No remote configured** — set up `origin` before any `git push`; confirm target (GitHub/GitLab/etc.) with user first
3. **Secrets via master env** — load secrets from `~/.hermes/master.env`; never create or commit `.env` files in this repo
4. **GitOps discipline** — all changes committed; never push to `main` without explicit user confirmation
5. **AnchorGroup conventions** — follow patterns established in sibling Anchor projects under `H:\Workspace\01-REAL-ESTATE-CORE\` and `03-CRM-AUTOMATIONS\`

## What NOT to Do
- Do not push to `main` without confirmation — no remote is configured and none has been established
- Do not commit `.env` or any secrets files — use `~/.hermes/master.env`
- Do not commit `node_modules`, `.venv`, or build artifacts
- Do not assume any stack or framework — none has been chosen; confirm with user before scaffolding

## Available Skills (global `~/.claude/skills/`)
- `n8n-workflow-reviewer` — structured 5-category audit of n8n workflow JSON
- `n8n-code-javascript` / `n8n-code-python` — Code node patterns and gotchas
- `n8n-expression-syntax` — Expression syntax reference and common mistakes
- `n8n-mcp-tools-expert` / `n8n-node-configuration` / `n8n-validation-expert` / `n8n-workflow-patterns` — Full n8n toolkit
- `audit-website-skill` — Website quality audit
- `infinite-memory` — Pinecone vector memory for long-term recall
- `front-end-qa-auditor` — Frontend quality review

## Self-Improvement Rule
When you make a mistake that should not repeat, update this file immediately with a rule to prevent it. Keep this file under 200 lines.


## Available Skills
- **/grill-me** — checkpoint-to-disk interview: extract plan/design from your head before building. One question at a time, every answer saved immediately.
