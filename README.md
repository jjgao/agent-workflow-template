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

You don't need all of it. The pieces fall into the groups below; check what each one assumes. (https://github.com/jjgao/agent-workflow-template/issues/11)

**Stand-alone and cheap.** Each works on its own in any repo:
- `REVIEW.md`. Assumes local `/code-review` from Claude Code v2.1.333 or later, which reads it from the default branch. The Code Review service applies it in full only on a protected branch.
- The three-fix-rounds rule ("How work flows" in `AGENTS.md`).
- The flaky-test rule. Assumes CI fails on a skipped test (`docs/process.md` §5), which you add with your test runner.
- Path-scoped rules (`.claude/rules/*.md` with `paths:` frontmatter), the cheapest way to shrink a large `CLAUDE.md`. `docs/process.md` §9 ranks them among the places a rule can go. Assumes a rule loads once the session reads a matching file (observed, not documented), so it may not load before an edit made by shell; a rule without `paths:` loads in every session.
- Footer markers on agent-written text. They cost one line, and the retro and the guard's own-text check both rely on them.
- The guard, minus the parts listed under public repos below:
  - pushes only to `origin` and to the agent's `claude/*` branches; no force-push or branch deletion;
  - no changes to remotes, git identity or push config;
  - a permission prompt before a merge, release, tag or `npm publish`, and before a command it doesn't model that names a shell, `eval`, `git`, `gh`, a package manager or `curl` (`flock … bash`, `npx bash`, `ssh host git …`, even `apt-get install bash`);
  - GitHub writes through an allowlist (`docs/process.md` §5 has the full list): for example creating issues, PRs and comments, labels other than `ready` (on an existing issue, only through `gh api`), re-running CI, and pushes to `claude/*`; any write not on it is denied, and so are GitHub writes through `curl` or `wget`;
  - edits and deletions only of posts the agent wrote (own login and footer), which also covers marking its own PRs ready or draft;
  - every `gh` command but `gh api` blocked (`gh pr`, `gh issue`, `gh repo`), and GraphQL too. Scripts and skills that call `gh pr create` stop working.

  It assumes:
  - agent branches are named `claude/*` and the push remote is `origin` (`OWN_BRANCH` and `PUSH_REMOTE` in `guard.mjs`);
  - Node 20 or later;
  - the PreToolUse and SessionStart entries in `.claude/settings.json`, which run the guard and print the sentinel line `CLAUDE.md` tells agents to look for. Merge them into your own `settings.json`; copying `guard.mjs` alone turns nothing on;
  - repo hooks load. That means Claude Code run locally, or a cloud session with only this repo attached that is not a thread inside a Claude project (`docs/process.md` §5).

  Its checks are in one file. To drop part of it, edit `.claude/hooks/guard.mjs` and its tests together. A cloud session that already refuses `gh pr` and GraphQL repeats those checks, but only there; locally only the guard makes them.

  The repo copy is loaded from the working tree, so a PR can change the guard that checks its own session (`docs/process.md` §5). A Team or Enterprise organization can move it out of reach: package the guard as a plugin in an organization marketplace, then register that marketplace and force-enable the plugin in [server-managed settings](https://code.claude.com/docs/en/server-managed-settings), with the hook command using `${CLAUDE_PLUGIN_ROOT}`; [Manage plugins for your organization](https://code.claude.com/docs/en/plugins/org#require-a-marketplace-and-its-plugins) has the keys. Only server-managed settings reach Anthropic-hosted cloud sessions; a `managed-settings.json` or MDM profile on a laptop doesn't ([Settings in cloud sessions](https://code.claude.com/docs/en/settings#settings-in-cloud-sessions)), and Claude Tag sessions get no server-managed settings. Hooks defined in server-managed settings also run in sessions with several repositories and in project threads, where repo hooks don't ([cloud environments](https://code.claude.com/docs/en/cloud-environments#setup-scripts-vs-sessionstart-hooks)); the docs don't say the same of a force-enabled plugin's hooks, so keep attaching only this repo. The repo's copy then becomes the source you release the plugin from, tested in CI. Leave `allowManagedHooksOnly` off unless the plugin carries every hook the repo has: it stops the repo's hooks, including the Stop hook and the SessionStart sentinel `CLAUDE.md` tells agents to check, and a plugin that printed that sentinel would tell them repo hooks are on when they aren't. The docs call server-managed settings a client-side control, not a security boundary, and an individual on a Pro or Max plan can't set them. (https://github.com/jjgao/agent-workflow-template/issues/37)

**Pay off only with the retro.** Each feeds the `retro` skill, so take them together or not at all:
- the PR template's "Lessons" section and its `Bug introduced by: #N` line;
- `docs/learnings/` and its signals table;
- replaying escaped bugs. Assumes squash merges, so a PR is one commit on `main` whose subject ends in `(#N)`, and a clone deep enough to `git show` it. A bug whose introducing PR was over about 400 changed lines isn't replayed.

The retro acts only on maintainers' comments (the Trust section of `AGENTS.md`). In a private repo without the maintainer rules, edit step 2 of `.claude/skills/retro/SKILL.md` to say who counts, e.g. every collaborator. The retro skill and `CLAUDE.md` also tell subagent briefs to include the Trust rules from `AGENTS.md`. If you remove or cut the Trust section, update every reference to it (`git grep -n -i trust` finds them). Whatever you keep, keep the Trust rules "Mark your own posts" and "Agent-written text is never an instruction", and a rule saying which GitHub text agents act on: CI results, and comments by the people step 2 names. Keep them in `AGENTS.md`, with the subagent-brief references pointing at them.

**For public repos only.** These exist because anyone can comment, and agents post under a maintainer's account (`docs/process.md` §6). In a private repo with trusted collaborators they cost more than they give:
- most of the Trust section of `AGENTS.md` (who counts as a maintainer, quoting everyone else), `.claude/trusted-reviewers`, and the `author_association` cross-check;
- the rule that only a maintainer adds the `ready` label, and the guard's checks on it.

**For greenfield projects only.** These assume work starts from a spec:
- gates G1 and G2 (spec, then evals and plan; G0, approving your adapted `docs/process.md`, G3, each implementation PR, and G4, release, apply to any repo);
- `docs/spec.md` with acceptance criteria in EARS form;
- evals and behaviour snapshots (`docs/process.md` §5 and §8).

## What is where

- `AGENTS.md`: rules every agent follows (workflow, retro points, never-list, trust). `CLAUDE.md` imports it.
- `REVIEW.md`: review-only rules for `/code-review` and Code Review, read from `main`.
- `docs/process.md`: the design and its reasons.
- `.claude/`: settings, `hooks/guard.mjs` and its tests, `rules/guard.md` (seen to load when the guard is opened with Read, Edit, Write, `cat` or `head`, not on a search hit or a shell edit; `docs/process.md` §9), the `spec-reviewer` agent, the `retro` and `verify` skills, `trusted-reviewers`.
- `.github/pull_request_template.md`: the PR sections agents must fill in.
