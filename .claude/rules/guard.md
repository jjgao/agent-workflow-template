---
paths:
  - ".claude/hooks/guard*.mjs"
---

# Changing the guard

Before the first review round of a change to `.claude/hooks/guard.mjs`, try to get around the change yourself: abbreviated options, config keys and other subcommands with the same effect. Close each gap you find and add a regression test, or list it as a known gap in the guard's header comment and in `docs/process.md` §5. Probing earlier doesn't end review findings (genome-nexus-mcp's first guard PR had an adversarial round after its first review and still got more), but it moves the obvious ones before the review. (Repeated in genome-nexus-mcp: guard bypasses came up in every review round of https://github.com/genome-nexus/genome-nexus-mcp/pull/4 and https://github.com/genome-nexus/genome-nexus-mcp/pull/9; https://github.com/genome-nexus/genome-nexus-mcp/pull/9#issuecomment-7573301123.)

Also probe new guard code for no verdict: inputs that crash it, hang it, or outlast the hook's timeout in `.claude/settings.json`, summed over every segment of one command. A hook that gives no verdict lets the whole command run. Bound each read and call, and deny when a bound is reached. (From genome-nexus-mcp, https://github.com/genome-nexus/genome-nexus-mcp/pull/103; ported in https://github.com/jjgao/agent-workflow-template/issues/9.)

When guard code adds a cache or a "couldn't tell" result, every reader of that value must deny on it, never fall back to a value that passes (an unread push remote is not `origin`). The deny message says what couldn't be read, not that the input was wrong. (From genome-nexus-mcp, https://github.com/genome-nexus/genome-nexus-mcp/pull/113; ported in https://github.com/jjgao/agent-workflow-template/issues/9.)
