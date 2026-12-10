---
paths:
  - ".claude/hooks/guard*.mjs"
---

# Changing the guard

Before the first review round of a change to `.claude/hooks/guard.mjs`, try to get around the change yourself: abbreviated options, config keys and other subcommands with the same effect. Close each gap you find and add a regression test, or list it as a known gap in the guard's header comment and in `docs/process.md` §5. Probing earlier doesn't end review findings (genome-nexus-mcp's first guard PR had an adversarial round after its first review and still got more), but it moves the obvious ones before the review. (Repeated in genome-nexus-mcp: guard bypasses came up in every review round of https://github.com/genome-nexus/genome-nexus-mcp/pull/4 and https://github.com/genome-nexus/genome-nexus-mcp/pull/9; https://github.com/genome-nexus/genome-nexus-mcp/pull/9#issuecomment-7573301123.)
