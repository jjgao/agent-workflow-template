# Overview: what each file is for

A map of this repo for a new reader, person or agent: which file does what, who reads it, and when. It holds no rules. Each line points to the file that does, so read that file before acting on anything here. The reasons behind the design are in `docs/process.md`. If you drop a piece when adopting the template (`README.md`, "Adopting into an existing repo"), delete its line here too.

## 1. Files, by who reads them

**People**
- `README.md`: what the template is, how to set it up, and which pieces you can take on their own. Adopting projects replace it with their own.
- `docs/process.md`: the design and its reasons: gates, guardrails, evals, the learning loop. For maintainers.
- `docs/overview.md`: this map.

**Every agent session** (loaded at the start, on every request)
- `CLAUDE.md`: Claude Code specifics. It imports `AGENTS.md` with `@AGENTS.md`.
- `AGENTS.md`: the rules every coding agent follows: commands, how work flows, retro points, the never-list, trust.
- `.claude/rules/*.md` without `paths:` frontmatter: none yet.

**An agent session, when it opens matching files**
- `.claude/rules/guard.md`: how to change the guard. Path-scoped, so it loads only when a session opens the guard (`docs/process.md` §9 says which tools load it).

**The agent, at run time**
- `.claude/trusted-reviewers`: maintainers' GitHub logins, read from `main` on GitHub, never from a branch (`AGENTS.md`, Trust).
- `.github/pull_request_template.md`: the sections the agent fills in on every PR; its first comment says which are required. Maintainers read the result.

**Reviewers**
- `REVIEW.md`: what `/code-review` and the Code Review service check, and how they grade findings. Read from `main`, so a PR can't change what judges it.
- `.claude/agents/spec-reviewer.md`: a read-only subagent that checks a diff against `docs/spec.md` and the rules. `CLAUDE.md` says when it runs.

**The harness** (runs without anyone asking)
- `.claude/settings.json`: turns on the two hooks below. Without it, `guard.mjs` is just a file.
- `.claude/hooks/guard.mjs`: the PreToolUse guard. It runs before every shell command and GitHub MCP call and allows, asks or denies (`docs/process.md` §5).
- SessionStart sentinel (in `settings.json`): prints `repo hooks active (PreToolUse guard on)`. If a session doesn't show it, hooks are off; `CLAUDE.md` says what to do then.
- `.claude/hooks/guard.test.mjs` and `.github/workflows/guard-tests.yml`: the guard's tests, run in CI on every PR.

**Procedures the agent runs on request or at set points**
- `.claude/skills/verify/`: run the product and exercise a change before calling it done. A skeleton until the project has code.
- `.claude/skills/retro/`: turn review feedback, CI failures and corrections into tests, hooks or rules, at the retro points in `AGENTS.md`.

**Arriving later** (named in `docs/process.md` §2 and §11, not in the repo yet): `docs/spec.md` (G1), `docs/plan.md` and `evals/` (G2), `test/behavior/` and CI for the product with the first code, the `milestone` and `eval-run` skills, a Stop hook, and `docs/learnings/` with the first milestone retro.

## 2. How a piece of work flows

```mermaid
flowchart TD
    T["1 Task<br/>from the session or a ready issue<br/>AGENTS.md"] --> B["2 Branch and draft PR<br/>claude/* branch, PR template"]
    B --> W["3 Work<br/>AGENTS.md, CLAUDE.md, path-scoped rules"]
    W --> C["4 Checks<br/>CI, verify skill"]
    C -- "fail" --> W
    C -- "pass" --> R["5 Review<br/>/code-review with REVIEW.md, spec-reviewer"]
    R -- "findings to fix" --> W
    R --> M{"6 Gate and merge<br/>a maintainer decides<br/>process.md §4"}
    M -- "changes asked" --> W
    M -- "merged" --> RT["7 Retro<br/>retro skill"]
    RT -. "lessons: tests, hooks,<br/>REVIEW.md checks, rules" .-> W
    G[["Guard, guard.mjs"]] -. "checks every shell command<br/>and GitHub call" .-> W
```

The diagram is a picture of the list below. Each step names the file that governs it, and where the two differ, the list and the files it names are right.

1. **Task:** a maintainer gives it in the session, or labels an issue `ready`. Who counts and what counts: `AGENTS.md`, How work flows and Trust.
2. **Branch and draft PR:** a `claude/*` branch and a draft PR filled in from `.github/pull_request_template.md` (`AGENTS.md`, How work flows). The guard (`.claude/hooks/guard.mjs`) limits where pushes go and what reaches GitHub.
3. **Work:** `AGENTS.md` and `CLAUDE.md` apply throughout; a path-scoped rule joins when its files are opened; the guard checks every command.
4. **Checks:** CI on every PR (`.github/workflows/`); the `verify` skill before calling a change done.
5. **Review:** `/code-review`, following `REVIEW.md` from `main`, and `spec-reviewer` once a spec exists. When they run and how often: `CLAUDE.md`, "Before a PR is ready". Their findings go in the PR.
6. **Gate and merge:** a maintainer reviews and merges. The gates: `docs/process.md` §4. The agent merges only when asked in the session (`AGENTS.md`, Never).
7. **Retro:** after the merge, at session end and after each milestone, the `retro` skill (`AGENTS.md`, Retro points).

## 3. Where a lesson goes

The `retro` skill classifies each lesson. Anything past a one-off needs the earned-rules bar in `AGENTS.md`, Retro points. In order of preference (`docs/process.md` §9):

1. **One-off:** recorded in the PR's Lessons section or the retro, nothing changed.
2. **A test, lint rule or hook:** caught by machine, every time. A new test is always welcome.
3. **A check in `REVIEW.md`:** for what a reviewer can see in a diff, under "Diff-triggered checks".
4. **A path-scoped rule** in `.claude/rules/`: for what applies only to certain files.
5. **A line in `AGENTS.md`**, or `CLAUDE.md` if it is about Claude Code: for what every session needs. These load on every request, so they stay short (`docs/process.md` §9, Signals).

Reasoning that isn't a rule goes in `docs/`.
