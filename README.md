# Agent scaffolding template

A GitHub template repository for projects worked on by coding agents (Claude Code and others) under human review. It carries the process that grew in genome-nexus-mcp: human gates, trust rules for a public repo, a PreToolUse guard that blocks risky `git`/`gh`/`npm`/`curl` commands and GitHub MCP writes, a read-only reviewer subagent, and retros that turn mistakes into tests, hooks and earned rules.

Versioned from the `scaffolding-1` tag of genome-nexus-mcp (commit de2c939). The guard (`.claude/hooks/`, `.claude/rules/guard.md`) has since taken genome-nexus-mcp's fixes up to its commit 2484938, plus fixes of its own for `git config` and for a bare `git push`.

## Using it

1. Create a repo from this template.
2. Replace every `<PLACEHOLDER>` and `TEMPLATE:` comment: `AGENTS.md` (overview, Commands, pitfalls), `docs/process.md`, `.claude/trusted-reviewers`, `.claude/skills/verify/SKILL.md`, `LICENSE`, and this `README.md` (replace it with your project's).
3. Adapt the sections marked *adapt* in `docs/process.md` (written for an MCP server) to your kind of project.
4. Check the guard: `node --test .claude/hooks/guard.test.mjs` (CI runs it too, in `.github/workflows/guard-tests.yml`). The guard needs Node 20 or later.
5. Before merging the first PR, set a ruleset on `main` (require a PR, block force pushes and deletion; Code Review applies `REVIEW.md` in full only on a protected branch), make sure `.claude/trusted-reviewers` lists real maintainers, and adapt `REVIEW.md` to your project.

## What is where

- `AGENTS.md`: rules every agent follows (workflow, retro points, never-list, trust). `CLAUDE.md` imports it.
- `REVIEW.md`: review-only rules for `/code-review` and Code Review, read from `main`.
- `docs/process.md`: the design and its reasons.
- `.claude/`: settings, `hooks/guard.mjs` and its tests, `rules/guard.md` (seen to load when the guard is opened with Read, Edit, Write, `cat` or `head`, not on a search hit or a shell edit; `docs/process.md` §9), the `spec-reviewer` agent, the `retro` and `verify` skills, `trusted-reviewers`.
- `.github/pull_request_template.md`: the PR sections agents must fill in.
