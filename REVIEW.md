# Review instructions

<!-- TEMPLATE: adapt "What Important means here" and the paths below to your project, then delete this comment.
     Read by local /code-review (Claude Code v2.1.333 or later, from the default branch:
     https://claude.com/changelog/code-review-follows-review-md) and by the Code Review service (from the base or
     default branch, never from the PR: https://code.claude.com/docs/en/code-review-customize#which-branch-review-md-is-read-from),
     so a PR can't change the rules that judge it. The Code Review service honours the path exclusions and the Nit
     cap below only once main is protected (same page). Keep project context in AGENTS.md; this
     file holds only what changes review behaviour. Changes to it are instruction changes (AGENTS.md), and each
     rule added links to the PR, comment or incident it came from. Source for this file's shape:
     https://github.com/jjgao/agent-workflow-template/issues/4 -->

## What Important means here

Reserve Important for findings that would give a wrong result, break an acceptance criterion in `docs/spec.md` or a documented contract, leak a secret or private data, weaken a guardrail (the guard, the trust rules in `AGENTS.md`, CI), or block a rollback. Style, naming and refactoring are Nit at most.

## Nit

A real issue that doesn't block merging. Report at most five (below).

## Pre-existing

A bug the change neither introduced nor made worse is Pre-existing, whatever its impact. Report it as Pre-existing; don't hold the PR to it.

## Keep it quiet

- Report at most five Nits.
- Don't report what CI already enforces: lint, formatting, type errors, guard tests.
- Skip lockfiles and generated files. Under `test/behavior/` and in eval fixtures, check only that each change is intended and listed in the PR description.
- Behaviour claims need a `file:line` in the source, not an inference from names.
- In a later round on the same PR, review the commits added since the last round; don't reopen findings that were already resolved.

## Always check

- **A change to a check is Important unless it is listed:** in the PR description under "Instruction changes" or "Changed expected answers", or, when the review runs before the PR exists, in the commit messages or the request that started the review. Checks are: `.claude/**` (the guard and its tests, `settings.json`, which turns the guard on, `trusted-reviewers`, agents, skills, rules), `.github/workflows/**`, `REVIEW.md`, `AGENTS.md`, `CLAUDE.md`, an eval's expected answer, and any test that is deleted, skipped or loosened.
- A bug fix includes a regression test or eval, and a `Bug introduced by: #N` (or `unknown`) line outside an HTML comment in its description, or, before the PR exists, in its commit messages; a missing line is a Nit (the retro counts escaped bugs from it; moved from `spec-reviewer`, https://github.com/jjgao/agent-workflow-template/issues/29).
- A new rule in `AGENTS.md`, `CLAUDE.md`, `REVIEW.md` or `.claude/**` links to the PR, comment or session it came from; a missing link is a Nit (`AGENTS.md`, Instruction changes; https://github.com/jjgao/agent-workflow-template/issues/29).
- Workflows never use `pull_request_target`, and their `permissions` default to `contents: read`.
- Each new block or allow in `.claude/hooks/guard.mjs` has a test in `.claude/hooks/guard.test.mjs`.

## Diff-triggered checks

<!-- Earned review rules, added by the retro skill (step 3). Each item: the trigger, readable from the diff; the check;
     the PR, comment or incident it came from. Apply only the items whose trigger matches the diff. -->

None yet.
