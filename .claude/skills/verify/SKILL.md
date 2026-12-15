---
name: verify
description: Run the project and exercise a change end to end, then report the steps and what you saw. Use after changing product code, before committing a fix, and before marking a PR ready or saying a change works.
---

# verify

<!-- TEMPLATE: replace the <PLACEHOLDERS> with your project's commands once it has code, and delete this comment.
     Keep this fast and reliable: it is the smoke-test harness, and verification that flakes gets ignored. Fix a
     flaky step here before adding another. Source: https://github.com/jjgao/agent-workflow-template/issues/4 -->

Verification means running the change, not only its unit tests. If the project has no product code yet, or the change doesn't touch it, there is nothing to run: write "verify: n/a" and why under "Commands run" in the PR.

1. **Build:** `<BUILD COMMAND>`.
2. **Start** the product the way a user does, and wait until it is ready (`<READY SIGNAL>`). *(adapt, MCP servers)* There is nothing to keep running: the Inspector CLI starts the stdio server for each call.
3. **Exercise each flow the change touches**, on fixtures, and compare what you get with what the spec or the PR says should happen. *(adapt, MCP servers)* For example, with the Inspector pinned to a version (`@modelcontextprotocol/inspector@<VERSION>`) rather than whatever npm serves today:

       npx @modelcontextprotocol/inspector --cli <SERVER COMMAND> --method tools/list --format json
       npx @modelcontextprotocol/inspector --cli <SERVER COMMAND> --method tools/call --tool-name <TOOL> --tool-args-json '<JSON ARGS>' --format json

   Exit code 0 is success; 5 means a server-side error, including a result with `isError: true`; 14 means the server didn't start (from the Inspector's CLI smoke-testing guide; confirm with the first code, `docs/process.md` §12). To check a field, save the CLI's output and exit code first, then run `jq -e` on the saved output, so a failed start isn't reported as a missing field.
4. **Stop** anything you started.
5. **Report** each command and an excerpt of what you saw, under "Commands run" in the PR (or in your answer, for a session task). Don't report success without them. If a step can't run here (a host the network blocks, a missing key), say which step and why, rather than skipping it silently.

If a step fails, fix the code and run verify again. After three rounds on the same failure (a fix and a re-run, pushed or not), stop and hand back as the fix-rounds rule in `AGENTS.md` says.
