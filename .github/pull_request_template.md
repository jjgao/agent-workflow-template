<!-- Always fill in Linked issue, What and why, Commands run, Reviewer findings and Lessons. Fill in the others when
     they apply (Instruction changes whenever a check changes,
     Changed expected answers whenever an existing eval answer changes) and delete the rest rather than writing "n/a".
     Agents: end the description with your footer line (AGENTS.md, Trust); marking ready and editing your own PR depend on it. -->

## Linked issue

Closes #  <!-- or "Part of #N" -->

<!-- Bug fixes only: "Bug introduced by: #<PR>" (or "unknown"). The retro uses it to check whether review caught the bug. -->

## What and why

## Acceptance criteria covered

<!-- IDs from docs/spec.md, once it exists. -->

## Commands run

<!-- Each command with its result, e.g. `npm run check` → pass. -->

## Eval report

<!-- From eval-run: main vs this PR, same model and session; model and hashes; new or changed questions reported separately. -->

## Evidence for claimed improvements

## Behaviour snapshot changes

<!-- Changes under test/behavior/, and whether each was intended. -->

## Changed expected answers

<!-- Every change to an existing eval answer, with the reason. -->

## Instruction changes

<!-- Every change to a check: AGENTS.md, CLAUDE.md, REVIEW.md, .claude/**, .github/workflows/**, and tests deleted,
     skipped or loosened, each with the PR, comment or session it came from. Unlisted ones are reported as Important. -->

## Reviewer findings

<!-- /code-review output (and spec-reviewer's, when it runs), the commit each one reviewed, and what was done about each finding.
     Name any later commit they didn't review and why (CLAUDE.md says when to
     re-run). A PR that changes REVIEW.md is judged by main's copy, not its own.
     If it adds or changes a diff-triggered check, add the results of (a)-(c) of the retro skill's review-check test as its evidence. -->

## Assumptions

<!-- Routine choices made without asking (AGENTS.md: How work flows). -->

## Lessons

<!-- Mistakes of your own that GitHub doesn't show: wrong assumptions, dead ends, skipped checks. -->
