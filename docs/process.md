# <PROJECT NAME> — Development Process

<!-- TEMPLATE: this document is the generic process, with the project-specific parts removed. Sections marked "adapt" describe an MCP-server project and need rewriting for other kinds of project. Replace <PLACEHOLDERS> and delete these comments. -->

Status: **draft, to be approved at gate G0**; later changes come as PRs. This document is the design and its reasons, for maintainers. **The rules agents follow in every session are in `AGENTS.md`** (imported by `CLAUDE.md`), so they exist in one place; sections below point to them rather than repeat them. Recommendations marked *[judgment]* are the author's rather than taken from a source. Tracking issue: #<N>.

**Maintainers** are <WHO THE MAINTAINERS ARE>. Their GitHub logins are listed in `.claude/trusted-reviewers` (see Trust in `AGENTS.md`).

## 1. Goals

1. **Maintainers review intent at a few gates; the agent does everything else.**
2. **Evals are the executable form of the spec.**
3. **Mistakes and review feedback become durable improvements**, preferably tests or hooks, otherwise instructions.
4. **Everything the agent learns lives in the repo.** Cloud sessions don't share personal or auto memory, so the repo is the only place learning survives between sessions.

## 2. Artifacts

All of these live in the repo and change only through PRs.

| Artifact | What it is |
|---|---|
| `docs/spec.md` | What and why: users, scope, tools, and **numbered acceptance criteria** in EARS style ("WHEN <trigger> THE <SYSTEM> SHALL <response>"). Kept short. |
| `docs/plan.md` | How: architecture, milestones, tasks; each task references criterion IDs; the rollback for each release or deployment (§4). Kept short. |
| `evals/` | Eval tasks derived from the acceptance criteria, and the harness (§8). |
| `test/behavior/` | Committed snapshots of the server's tool list and of fixed tool calls on fixtures (§5). |
| `AGENTS.md` | Rules for any coding agent: commands, workflow, never-list, trust, API gotchas. |
| `CLAUDE.md` | Imports `AGENTS.md` and adds Claude Code specifics. Together, with any file they import with `@` and any `.claude/rules/*.md` that has no `paths:`, **under about 20 KB**: every request of every session carries them, so they are measured in bytes, a proxy for tokens, not lines (§9). |
| `.claude/rules/*.md` | Path-scoped rules (e.g. only for `src/tools/**`), loaded when the session opens a matching file (observed, not documented: §9); one without `paths:` loads in every session. How to write one: §9. |
| `.claude/skills/` | Procedures: `retro` and a `verify` skeleton now; `milestone` and `eval-run` with the first code (§7). |
| `.claude/agents/spec-reviewer.md` | Read-only reviewer subagent (§7). |
| `.claude/settings.json`, `.claude/hooks/` | PreToolUse guard (`guard.mjs`, with tests) and SessionStart sentinel now; Stop hook and dependency install with the first code (§5). |
| `.claude/trusted-reviewers` | Maintainers' GitHub logins (§6). A file, because the collaborator API is not readable from cloud sessions. |
| `REVIEW.md` | Review-only rules: what Important, Nit and Pre-existing mean here, what to skip, what to always check, and diff-triggered checks (§5, §7). |
| `.github/workflows/` | CI on every PR and the weekly live check (§5). |
| `.github/pull_request_template.md` | Linked issue; what and why; criteria covered; commands run with their results; eval report (§8); evidence for any claimed improvement; snapshot changes; changed expected answers; instruction changes; reviewer findings; assumptions; lessons (§7). |
| `docs/learnings/` | One entry per milestone retro: the lessons kept, each linked to the PR or comment that motivated it, and the signals table (§9). |

## 3. Issues and pull requests

The rules (ready issues, draft PRs, linked issues, merging) are under "How work flows", "Never" and "Trust" in `AGENTS.md`. Design choices behind them:

- **One tracking issue,** with one sub-issue per gate and per milestone in the plan.
- **Merging and publishing are a maintainer's call.** The agent does either only when a maintainer asks for that PR or release in the session, because a GitHub comment could be forged or injected.
- **No anonymous commit identities**, for provenance. Branch commits keep the session's configured identity with a co-author trailer; squash merges record the merging maintainer on `main`. The agent never sets a maintainer's email itself.
- **One long-lived branch (`main`).** No parallel release branches to keep in sync.
- **External contributors' PRs** are for maintainers to handle.

## 4. Human gates

| Gate | Maintainers review | Signed off by |
|---|---|---|
| **G0 Process** | This document, then the scaffolding PR | merging each PR |
| **G1 Spec** | `docs/spec.md`: scope, users, tool contracts, acceptance criteria. The agent proposes wording; maintainers decide. | merging the spec PR |
| **G2 Evals + plan** | Eval questions and expected answers (domain review matters most here), plus the plan | merging the evals PR |
| **G3 Each implementation PR** | Intent and behaviour, with the evidence the PR template asks for | merging |
| **G4 Release or deployment** | Any npm publish or deployment, as the plan sequences them, with its rollback named in the plan and tried once before the first release (https://github.com/jjgao/agent-workflow-template/issues/39) | a maintainer's request in the session |

Rules for PRs at G3 (evidence before claims, small PRs, listing changed expected answers, instruction changes in their own PR) are in `AGENTS.md`. The reviewers also flag unlisted changes to expected answers (`REVIEW.md`, Always check). Changes to model-facing text the product ships (adapt: e.g. an MCP server's instructions and tool descriptions) count as behaviour changes and get the eval comparison (§8).

## 5. Guardrails

**What the agent never does** is listed under "Never" in `AGENTS.md`, which every session loads even when hooks don't. Because the token has admin rights, the guard and the ruleset back those rules up where they can.

**Guard (PreToolUse hook)**, an allowlist rather than a list of blocked commands. Allowed: read-only `gh api` calls; creating issues, PRs and comments, and editing or deleting its own (written from this account and carrying an agent footer); adding labels other than `ready`; marking its own PRs ready or draft; resolving review threads; re-running CI; non-force pushes to the agent's own `claude/*` branches. Merges, auto-merge, releases, tags and `npm publish` raise a permission prompt (§3, §12). Every other `gh` command, `gh api` write and `git push` is blocked. Pushes go only to `origin`; adding or changing git remotes, setting the config keys a bare `git push` takes its target from, renaming, removing or editing config sections, and the other ways to push (`git send-pack`, `git http-push`, `git subtree push`) are blocked. A push names `origin` and its branch (`git push origin claude/<branch>`): a bare `git push`, or one to `HEAD`, is denied, since an earlier part of the same command could change the branch or upstream it would use, and the hook reads before any of it runs (https://github.com/jjgao/agent-workflow-template/issues/29). That makes redirecting a push harder but not impossible: known gaps are a push run in another repository (`git -C`, `--git-dir` or a fresh clone), editing `.git/config` without `git config` (by shell redirection, or with the Write and Edit tools, which the hook doesn't see), other config keys that run a command (`core.pager`, `credential.helper`), a program run directly (`./switch.sh`, `make`) or a package.json script (`npm test`, `npm run x`), which may run git or a shell unseen, and variables or config a program reads (`PAGER`, `GIT_PAGER`) (https://github.com/jjgao/agent-workflow-template/issues/15). A program the guard doesn't model that names a shell, `eval`, `source`, `git`, `gh`, a package manager, `curl`, `wget` or `xargs` as an argument (`flock /tmp/l bash -c …`, `npx bash`, `script -qc "git push …"`, `ssh host git push`) raises a permission prompt instead of passing; `git` or `gh` named as a word of its own behind it still gets their checks. The ruleset on `main` is the backstop. The same allowlist covers GitHub MCP tools whose server name contains "github" in any case: reads (tools named `get_*`, `list_*` or `search_*`; other read tools are denied) pass; a merge asks; file and branch writes pass only to the agent's own `claude/*` branches in the `origin` repository (denied if the guard can't read `origin` as a GitHub repository); creating issues, PRs and comments passes (an issue without the `ready` label); editing an issue passes only for its own agent-written ones and without labels; everything else is denied. The guard's own lookups (`origin`, a post's author, its own login) share one 20-second budget per command, below the hook's 30-second timeout in `.claude/settings.json`, because a hook that times out gives no verdict and the whole command runs; each lookup runs once, and one that fails or runs out of time denies (https://github.com/jjgao/agent-workflow-template/issues/9). The whole decision, parsing included, runs in a worker thread with a 25-second deadline and denies when it passes, so a slow parsing path can't time the hook out either (https://github.com/jjgao/agent-workflow-template/issues/24). It matches command patterns, so it is a speed bump against mistakes and injection, not a security boundary.

**Ruleset on `main`**, set by maintainers before the scaffolding PR merges:
- require a pull request
- require status checks, once CI exists (with the first code)
- block force pushes and deletion
- **require no approvals:** the merge is the approval. Cloud-session PRs are authored under a maintainer's own account, and GitHub doesn't allow approving your own PR. CODEOWNERS waits until a second maintainer works on the repo.

The ruleset stops direct pushes but not merges: the agent acts as a maintainer's account, so the merge rule rests on the guard and `AGENTS.md`.

**Hooks (`.claude/settings.json`)**
- **PreToolUse guard:** as above.
- **Stop hook** (with the first code): runs `npm run check` when files under `src/` or `test/` changed since its last passing run. On failure it blocks finishing and feeds the output back to the agent. It respects the documented loop guard so it can't block forever (§12).
- **SessionStart hook:** prints a fixed sentinel line once it has loaded the guard; with the first code it also installs dependencies when the lockfile has changed.
- **Where hooks load:** repo hooks load only in a cloud session with **one** repository that is not a thread inside a Claude project. Development sessions therefore attach only this repo. If the sentinel is missing at session start, hooks are off: the agent follows the `AGENTS.md` rules, runs the checks by hand, and says so in the PR.

**Tests worth investing in** *[from Osmani, "How the Claude Code team thinks about verification", claude.dev/blog; adapt]*. Tests used to be expensive to write and are now cheap for an agent to generate, and once written they run without tokens. In order:
- **End to end first:** real user flows against the running product (*adapt, MCP servers:* Inspector CLI `tools/call` on fixtures, and the behaviour snapshots below). Hard to fool, and a failure says which step broke. `verify` runs them in the session; CI runs the snapshot and smoke steps (below).
- **Property tests** for code with an invariant: round trips (parse then format gives the input back), idempotency (normalizing twice equals once), equivalence (optimized code matches a simple version). fast-check for TypeScript, Hypothesis for Python. Generated inputs aren't shaped by the same assumptions as the code.
- **Differential tests** when replacing or rewriting something: run old and new on the same inputs (sampled real traffic, or generated), normalize what doesn't matter, and keep a list of approved differences.
- **Avoid flaky and slow tests:** a flaky test teaches the agent to re-run instead of fix, so find its cause rather than retry it, add a sleep or skip it; and a slow one gets run less. Keep heavy tests out of `npm run check`, which the Stop hook runs at the end of every turn that touched code; run them in `verify`, or in a CI job added for them.

**CI on every PR**
- Everything in `npm run check` (typecheck, lint, unit tests on recorded fixtures) plus the build. Evals run in the agent's session, not CI (§10).
- **Workflow security:** triggers use `pull_request`, never `pull_request_target`; default `permissions: contents: read`, widened per job only where needed (the weekly check needs `issues: write`).
- **No silent skips:** lint forbids `.skip` and `.only` in tests, and CI fails if the test runner reports any skipped test.
- *(adapt, MCP servers)* MCP Inspector CLI: `tools/list --strict` (schema portability) and a `tools/call` smoke test against fixtures.
- **Behaviour snapshots:** CI regenerates `test/behavior/` (tool names, descriptions and schemas, and the outputs of a fixed set of tool calls on fixtures) and fails on any difference from the committed files. A PR that changes behaviour on purpose updates the snapshots, so the PR diff is the behaviour report maintainers review.
- **Consistency tests**, so docs can't drift from code: every path named in `AGENTS.md`, `CLAUDE.md` and the skills exists; *(adapt)* prompts and tool descriptions name only tools that exist.
- **File size:** ESLint `max-lines` (about 400) on hand-written `src/**`; an exception is an inline disable comment with a reason.

**Guard tests** run in CI on every PR (`.github/workflows/guard-tests.yml`).

**Checks out of reach of the change they judge.** "If a change can modify the check that judges it, the check is broken." So the trust list is read from `main` (§6); `REVIEW.md` is read by `/code-review` and Code Review from the default branch, never from the PR; `spec-reviewer` reads the spec, `AGENTS.md`, `REVIEW.md` and the `.claude/rules/*.md` with no `paths:` or matching the diff from the base ref; and a PR that changes a check (`.claude/**`, including `settings.json` and `trusted-reviewers`; workflows; `REVIEW.md`, `AGENTS.md`, `CLAUDE.md`; expected eval answers; deleted or loosened tests) must list it, or the reviewers report it as Important. Gaps: the hooks load from the working tree, and CI runs the branch's copy of the guard tests, so a PR can change both a check and its test. A Team or Enterprise organization can close the first part by shipping the guard as a plugin force-enabled in server-managed settings, which reach cloud sessions and can't be overridden by the repo's settings (README, "Adopting into an existing repo"; [server-managed settings](https://code.claude.com/docs/en/server-managed-settings); https://github.com/jjgao/agent-workflow-template/issues/37). The subagent's own definition, and the `AGENTS.md` and `CLAUDE.md` it is given, are copies loaded earlier in the session, which can be older than the working tree even after a commit, and the `.claude/rules/` files it is given aren't the base's either. In genome-nexus-mcp one round got the base's copies although the branch had committed changes to them, and another got the previous commit's definition (genome-nexus/genome-nexus-mcp#116, genome-nexus/genome-nexus-mcp#118). Those are cases seen in one project, not a rule about how loading always works, so the reviewer judges only by the base copies it reads with `git show` (https://github.com/jjgao/agent-workflow-template/issues/9). That instruction is itself in the loaded definition, which a PR can change, so the definition stays a gap. Instruction changes come as their own small PR (`AGENTS.md`), and every check change is listed in the PR description, for a maintainer to read.

**Weekly live check** (scheduled workflow): a script calls the tools directly against the live API, with no model and no Anthropic key, and opens an issue on any drift.

## 6. Untrusted input

The repo is public, so anyone can comment on its issues and PRs, and comments can carry prompt injection. The agent also posts and labels under a maintainer's account, so its own actions would otherwise look trusted.

The rules are under "Trust" in `AGENTS.md`. The reasons:

- **Maintainers only:** anyone else's comment may carry injection, so it is quoted to maintainers, not acted on. Only maintainers' comments are distilled into instructions (§9).
- **Trust list read from `main` on GitHub:** so a PR can't change its own trust list, and a stale local copy can't keep a removed maintainer trusted. `author_association` is a cross-check because the collaborator list isn't readable from cloud sessions.
- **Before the file exists:** in-session instructions only. The scaffolding PR proposes the logins.
- **`ready` set only by a maintainer, and issue text from others is data:** because the agent can label under a maintainer's account, and an issue's author can edit it after labelling.
- **Footer marker:** agents post as a maintainer, so their text would otherwise look trusted. The marker is a line among the last few, because a session link may follow it. Quoted footers don't count, so a quote-reply stays the maintainer's. A maintainer who drafts a request with an agent elsewhere removes the footer.

This section covers the development workflow. How the product itself handles untrusted input (adapt: for an MCP server, tool arguments from calling agents and upstream API data that flows back into their context) is a product requirement and belongs in the spec's security section.

## 7. Skills and reviewer agent

**`milestone`** — the standard loop for each milestone:
1. Confirm the task came from the session or from a `ready` issue (`AGENTS.md`); plan tasks from criterion IDs.
2. Write tests and evals first.
3. Implement.
4. Run `npm run check`, then `verify`.
5. Run `eval-run`.
6. Run `/code-review` and `spec-reviewer` once, on the finished commit; re-run at most twice per PR, as `CLAUDE.md` says (https://github.com/jjgao/agent-workflow-template/issues/27).
7. Open a draft PR with the template's evidence.
8. Subscribe to PR activity; fix CI failures and act on maintainers' comments (§6).
9. **Lessons:** fill in the PR's "Lessons" section (`AGENTS.md`).

**`eval-run`** — runs the eval comparison and writes the report for the PR (§8).

**`verify`** — builds and starts the product, exercises the flows a change touches, and reports the steps and what was seen; "don't report success without them." A skeleton until the first code fills in the commands. It is the smoke-test harness, so it has to stay fast and reliable.

**`retro`** — the "compound" step, run at the retro points in `AGENTS.md`. Retros at each merge and each session end catch feedback while it is fresh, including in-session corrections GitHub never sees; the earned-rules bar keeps them from bloating the instructions. The full retro's checklist:
1. **Collect:** the milestone PRs' Lessons sections and retro comments, maintainers' comments, CI failures, and outcomes: reverts, fix-forwards, PRs closed without merging. **Replay escaped bugs:** for each bug that reached `main` whose introducing PR is known, check whether review flagged it on that PR; if not and that diff was within the small-PR limit, replay it blind (a fresh subagent reviews only its squash commit's diff against `REVIEW.md`, without being told the bug). A bug it still misses goes to step 2 as a candidate diff-triggered check.
2. **Classify each:** one-off; automate it (test, lint rule, hook — preferred); a diff-triggered check in `REVIEW.md`; or instruction (path-scoped rule first, then `AGENTS.md`, or `CLAUDE.md` if Claude-specific).
3. **Write it up:** a PR with the `docs/learnings/` entry, plus small, itemized instruction edits with provenance links for earned rules only. Never rewrite a whole file.
4. **Prune:** keep `AGENTS.md`, `CLAUDE.md`, their `@` imports and any rule file without `paths:` under about 20 KB together (`wc -c`); move a long paragraph, keeping its provenance link, to `REVIEW.md` if a reviewer can see it in a diff (tried against merged PRs first, §9), else, or if the check fails that test, to a path-scoped `.claude/rules/*.md` if it is about specific files, or to `docs/` if it is reasoning; remove duplicates, contradictions and stale rules in them, the rules, the skills and `REVIEW.md`'s diff-triggered checks. Accretion in the product's own prompts (adapt) is proposed as an implementation PR (§4).
5. **Spec drift:** compare the implementation with the acceptance criteria; propose spec amendments as a PR, never silently.
6. **Record the signals** (§9).

**`spec-reviewer` subagent** — read-only by instruction: its tools are Read, Grep, Glob and Bash, and Bash is meant only for `git diff`, `log` and `show`. It sees the diff and the base ref's `docs/spec.md`, `AGENTS.md`, `REVIEW.md` and the `.claude/rules/*.md` with no `paths:` or matching the diff, but not how the code was written, and reports correctness against the spec, any unlisted change to a check or an expected eval answer, and the commit it reviewed. It is told to skip style.

**`/code-review`** — the bug-finding reviewer, run before each PR; `spec-reviewer`, which checks the spec and the rules instead, joins it on spec PRs and once the spec exists (https://github.com/jjgao/agent-workflow-template/issues/29). It follows the root `REVIEW.md` from `main`. Findings use one scale across both: Important, Nit, Pre-existing (a bug the change didn't introduce, which the PR isn't held to). *[from Osmani, "How the Claude Code team thinks about verification"; see Sources]* Tune these two (`REVIEW.md`, the subagent's prompt) rather than stacking a third reviewer, and in later rounds review only the new commits without reopening resolved findings.

Evals for `retro` itself are deferred.

## 8. Evals *(adapt: written for an MCP server)*

- **Tasks:** 15–20 independent, read-only, realistic questions, including multi-step ones, modeled on Anthropic's `mcp-builder` evaluation format. Each has one answer checkable by string match.
- **Stability:** questions whose answers depend on live data that can change belong to the weekly live tier, not the per-PR tier. For example, an upstream service that fetches results live from a third party.
- **Harness:** headless Claude Code (`claude -p`) with only the server configured as an MCP server, run from an empty working directory with project settings off, so the eval agent doesn't load this repo's `AGENTS.md`, `CLAUDE.md`, skills or hooks (§12). A custom loop on the Messages API is the fallback; the API's MCP connector only reaches remote servers.
- **Metrics:** accuracy, tool calls per task, and tool errors (frequent invalid-parameter errors point to an unclear tool description).
- **Comparison:** each report runs the PR head's question set against the server built from `main` and from the PR head, with the same model in the same session. It records the model and hashes of the question set and of the tool descriptions and server instructions. New questions and questions with changed expected answers are reported separately.
- **Small model:** when a PR changes tool descriptions or server instructions, one run uses a small model, because unclear descriptions hurt weak models most.
- **v1 tiers:** every PR gets fixture-based tests in CI and the eval comparison from the agent's session. Multiple trials, a holdout set and "graduating" saturated tasks are deferred. A holdout can't be hidden in a public repo the agent reads.
- **Credentials:** none in the repo for now; evals run in the agent's session (§10). Running them in CI later needs an Anthropic API key or Claude OAuth token as a repo secret, and a spend ceiling.

## 9. Learning loop

- **Earned rules only:** a rule is added when a mistake repeats, a review catches something the agent should have known, a maintainer repeats a correction, or a bug reaches `main` and a blind re-run review still misses it on a small diff.
- **Order of preference:** automation (test, lint, hook), then a diff-triggered check in `REVIEW.md` for anything a reviewer can see in a diff, then a path-scoped rule, then `AGENTS.md` (or `CLAUDE.md` if Claude-specific). A review check is tried before it is proposed, cheapest first: does it already fire on `main`, can its trigger be read from a diff, and does a replay with the branch's `REVIEW.md` catch a merged PR it should and leave another alone. The PR adding it is judged by `main`'s `REVIEW.md`, so those results are its evidence, or (a) and (b) alone when no merged PR can be replayed (https://github.com/jjgao/agent-workflow-template/issues/12). Diff-triggered checks keep the instructions short: the reviewer applies the few whose trigger matches instead of everyone memorizing past incidents.
- **Path-scoped rules** (https://github.com/jjgao/agent-workflow-template/issues/13) are the cheapest way to shrink an always-loaded file, but what loads one is narrow. In one project a rule loaded when the session used Read, Edit or Write on a matching file, or viewed one with a plain `cat` or `head`, but not on a search hit or a shell edit such as `sed -i`; this isn't documented and may change. So:
  - keep a one-line headline for each rule in `AGENTS.md` or `CLAUDE.md` that names the rule file and says to read it before changing what it covers by any other route;
  - choose `paths:` by hand; if reviews keep finding files the list misses, add every file that names the rule's identifiers, and keep the `git grep` that finds them as a comment in the rule's frontmatter, excluding data files whose keys reuse the names (fixtures, for example), which would load the rule on every edit to them. A rule about a few known files, such as `.claude/rules/guard.md`, stays hand-picked;
  - a rule's `paths:` go stale silently when a listed file is renamed or a new file uses its identifiers, so check them in any PR that does either. A `REVIEW.md` check or a CI job that reruns each grep waits until a retro here earns it;
  - it isn't documented whether `/code-review` or Code Review loads path-scoped rules, so a reviewer brief that depends on one names the rule file.
- **Provenance:** every rule links to the PR or comment it came from, so it can be audited and pruned.
- **Signals**, recorded as a table in each milestone retro's learnings entry:
  - review comments per PR
  - CI fix rounds per PR
  - **review wait** *[from "The AI-native SDLC playbook": once agents write the code, review becomes the bottleneck]*: how long finished work waits for a maintainer, median and longest per PR: from the commit the first completion review ran on: the earliest-dated commit the PR names under "Reviewer findings" (`CLAUDE.md`: run once the work is complete), to the merge, or from the last commit if none is named. A fixed start point, so a fix after review doesn't reset the clock and a comment during the work doesn't start it. Not from ready-for-review, which in the template's own repo was often set seconds before merging (https://github.com/jjgao/agent-workflow-template/issues/39)
  - repeated mistakes (a learning hit twice)
  - eval pass rate
  - **outcomes** *[from Hegazy, "Our PRs doubled every 45 days": review comments are subjective, outcomes aren't]*: reverts and fix-forward PRs, PRs closed without merging, and reviewer recall (bugs that reached `main` which review flagged on the PR that introduced them). Bug-fix PRs name that PR so recall can be counted.
  - **the call** *[from "The path to an AI-native SDLC": one number for speed, one for quality]*: each milestone retro judges on two of these, review wait (median) and the escaped-bug rate, reverts plus fix-forwards over merged PRs, and acts on where they land in a two-by-two table in the `retro` skill; the rest are context. A fix-forward is any PR with a `Bug introduced by:` line, `unknown` included, since those bugs also reached `main` (https://github.com/jjgao/agent-workflow-template/issues/42)
  - `AGENTS.md` + `CLAUDE.md` + `@` imports + rule files without `paths:`, size in bytes (line count as a secondary signal: a paragraph-length bullet is one line), and the number of diff-triggered checks (https://github.com/jjgao/agent-workflow-template/issues/10)
- **Later:** once about 20 escaped bugs are known, `/eval-builder` can replay them automatically and also measure noise on healthy PRs; it needs a Claude subscription and a full clone.

## 10. Decisions

**Made**
- **Trusted reviewers:** all maintainers (§6).
- **Ruleset on `main`:** later; set before the scaffolding PR merges (§5).
- **Merging and publishing:** the agent does either only when a maintainer asks for that PR or release in the session (§3).
- **Instructions:** shared rules in `AGENTS.md`, imported by `CLAUDE.md`; the agent asks only at gates (see "How work flows" in `AGENTS.md`).
- **Spec location:** Markdown in the repo (`docs/spec.md`), discussed as PR line comments.
- **Eval credentials:** no repo secret for now; evals run in the agent's session and the report is attached to each PR. Revisit if in-session runs prove unreliable or before the first release (G4); a secret would also enable the `@claude` GitHub Action.

No open process decisions remain.

Product questions, such as the package name and whether and where to host it, are open questions for the spec (G1), not for this process.

## 11. Bootstrapping order

1. Any exploratory spike code is discarded; findings go in the tracking issue.
2. **G0:** this document; `AGENTS.md` and `CLAUDE.md` with what is knowable before code; then the scaffolding PR with the code-independent parts: `retro`, the `verify` skeleton, `spec-reviewer`, the guard and sentinel hooks, PR template, the trusted-reviewers file. Maintainers set the ruleset before it merges. CI, tooling (Node version, test runner, linter), the Stop hook and the `milestone` and `eval-run` skills come with the first code.
3. **G1:** `docs/spec.md` rewritten as acceptance criteria. The agent interviews maintainers one question at a time, then discussion continues in the PR.
4. **G2:** evals and plan.
5. Implementation milestones (G3), each followed by `retro`, and releases (G4) in the order the plan sets.

## 12. To confirm when building

- Confirmed: the Stop hook's loop-guard field is `stop_hook_active`, and Claude Code ends the turn after eight consecutive continuations (adjustable with `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`).
- Whether REST `performed_via_github_app` marks the agent's comments, labels and issues. If it does, it becomes the primary marker of the agent's own text, with the footer as backup.
- The `claude -p` flags that isolate eval runs from project settings (e.g. `--strict-mcp-config`, settings sources), that a nested `claude -p` can authenticate inside a cloud session, and that the session's network allows the hosts the evals call.
- Whether `/doctor prompt-audit` exists, for `retro`'s prune step.
- The MCP Inspector CLI flags and exit codes the `verify` skill uses (`--method`, `--tool-args-json`, `--format json`; 0, 5, 14), and pin its version in the skill.
- That a PreToolUse hook returning an `ask` decision still prompts in every permission mode, for merge and publish calls. The hooks docs confirm it for auto mode only.

## Sources

- Claude Code docs: memory/CLAUDE.md, skills, subagents, hooks, GitHub Actions, plugin evals, headless, cloud environments, best practices — code.claude.com/docs/en/{memory, skills, sub-agents, hooks, github-actions, plugin-evals, headless, cloud-environments, best-practices}
- Anthropic engineering: "Writing effective tools for agents"; "Demystifying evals for AI agents"; `mcp-builder` skill evaluation guide (github.com/anthropics/skills)
- MCP Inspector CLI (github.com/modelcontextprotocol/inspector); Claude API MCP connector (platform.claude.com)
- GitHub Spec Kit (github.blog); Kiro specs (kiro.dev); Böckeler, "Exploring SDD tools" (martinfowler.com)
- Every, "Compound engineering"; ACE (arXiv 2510.04618) on incremental context updates
- Willison, "The lethal trifecta" and the GitHub MCP exploit write-up
- Anthropic, "The AI-native SDLC playbook" (claude.com/resources/articles/the-ai-native-sdlc-playbook). Adopted in https://github.com/jjgao/agent-workflow-template/issues/39.
- Anthropic, "The path to an AI-native SDLC: where and how to start" (claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start). Adopted in https://github.com/jjgao/agent-workflow-template/issues/42.
- Claude blog: Osmani, "The work after you open a PR" and "How the Claude Code team thinks about verification"; Hegazy, "Our PRs doubled every 45 days" (claude.dev/blog); Code Review docs: code.claude.com/docs/en/{code-review-customize, code-review-local, eval-builder}. Adopted in https://github.com/jjgao/agent-workflow-template/issues/4.
