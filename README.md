# Agent scaffolding template

A GitHub template repository for projects worked on by coding agents (Claude Code and others) under human review. It carries the process that grew in genome-nexus-mcp: human gates, trust rules for a public repo, a PreToolUse guard that blocks risky `git`/`gh`/`npm`/`curl` commands and GitHub MCP writes, a read-only reviewer subagent, and retros that turn mistakes into tests, hooks and earned rules.

Versioned from the `scaffolding-1` tag of genome-nexus-mcp (commit de2c939). The guard (`.claude/hooks/`, `.claude/rules/guard.md`) has since taken genome-nexus-mcp's fixes up to its commit 2484938, plus fixes of its own for `git config` and for a bare `git push`.

## Using it

1. Create a repo from this template.
2. Replace every `<PLACEHOLDER>` and `TEMPLATE:` comment: `AGENTS.md` (overview, Commands, pitfalls), `docs/process.md`, `.claude/trusted-reviewers`, `.claude/skills/verify/SKILL.md`, `LICENSE`, and this `README.md` (replace it with your project's).
3. Adapt the sections marked *adapt* in `docs/process.md` (written for an MCP server) to your kind of project.
4. Check the guard: `node --test .claude/hooks/guard.test.mjs` (CI runs it too, in `.github/workflows/guard-tests.yml`). The guard needs Node 20 or later.
5. Before merging the first PR, set a ruleset on `main` (require a PR, block force pushes and deletion; Code Review applies `REVIEW.md` in full only on a protected branch), make sure `.claude/trusted-reviewers` lists real maintainers, and adapt `REVIEW.md` to your project.

## Adopting into an existing repo

You don't need all of it. The pieces fall into four groups; take a group's pieces together, and check what each assumes. (https://github.com/jjgao/agent-workflow-template/issues/11)

**Stand-alone and cheap.** Each works on its own in any repo:
- `REVIEW.md`. Assumes local `/code-review` from Claude Code v2.1.333 or later, which reads it from the default branch; the Code Review service applies it in full only on a protected branch.
- The three-fix-rounds and flaky-test rules ("How work flows" in `AGENTS.md`).
- Path-scoped rules (`.claude/rules/*.md`), the cheapest way to shrink a large `CLAUDE.md`. They load only when the session opens a matching file; `docs/process.md` §9 says how to keep them found and current.
- The guard's `git` and `npm` rules (no push to `main`, no force-push, no changes to remotes, identity or push config, prompts before a tag or publish). Assumes repo hooks load: Claude Code run locally, or a cloud session with only this repo attached (`CLAUDE.md`), and Node 20 or later.

**Pay off only with the retro.** Each feeds the `retro` skill, so take them together, or none:
- the PR template's "Lessons" section and its `Bug introduced by: #N` line;
- `docs/learnings/` and its signals table;
- replaying escaped bugs. Assumes squash merges, so a PR is one commit on `main`, and a clone deep enough to `git show` it.

**For public repos only.** These exist because anyone can comment, and agents post under a maintainer's account (`docs/process.md` §6). In a private repo with trusted collaborators they cost more than they give:
- the Trust section of `AGENTS.md`, `.claude/trusted-reviewers` and the `author_association` cross-check;
- footer markers on agent-written text;
- the rule that only a maintainer adds the `ready` label;
- the guard's `gh api` and GitHub MCP write allowlist, which limits edits to text the agent wrote. A cloud environment that already refuses `gh pr` and GraphQL covers part of it there, but not locally.

**For greenfield projects only.** They assume work starts from a spec:
- gates G0–G2;
- `docs/spec.md` with acceptance criteria in EARS form;
- evals and behaviour snapshots (`docs/process.md` §5 and §8).

## What is where

- `AGENTS.md`: rules every agent follows (workflow, retro points, never-list, trust). `CLAUDE.md` imports it.
- `REVIEW.md`: review-only rules for `/code-review` and Code Review, read from `main`.
- `docs/process.md`: the design and its reasons.
- `.claude/`: settings, `hooks/guard.mjs` and its tests, `rules/guard.md` (loaded when the guard is edited), the `spec-reviewer` agent, the `retro` and `verify` skills, `trusted-reviewers`.
- `.github/pull_request_template.md`: the PR sections agents must fill in.
