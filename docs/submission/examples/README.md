# Examples

All data is synthetic. Every output file was captured from a real run on 2026-12-11 (Windows 11, Git Bash, Python 3.14, plugin 0.1.1). Nothing was edited by hand except replacing the temporary folder path with `<TMP>` or `<PROJECT>`.

Each example is a temporary project built the way `tools/test-gates.sh` and `tools/test-approval-hook.sh` build theirs. `NN-input.txt` is what the project held. `NN-output.txt` is what the script printed.

| # | Case | Type | What it shows |
|---|---|---|---|
| 01 | Gates, working test | known-good | `run-gates.sh` runs the declared test command. Row 1 is PASS, exit 0. Rows not declared are `SKIPPED`. Row 5 (review) stays PENDING, so the run says "GATES INCOMPLETE": a green script is not a finished pipeline. The WARNING about a missing `.env.example` is real and does not stop the run. |
| 02 | Gates, missing tool | known-bad | The test command uses a tool that is not installed. Row 1 is FAIL, the pipeline stops, exit 2. It is never shown as PASS. |
| 03 | Gates, missing tool declined | known-bad, handled | Same project, but the tool is listed in `.claude/memory/declined_tools.md`. Row 1 is `SKIPPED (declined)`, exit 0, and the output says that check did NOT run. |
| 04 | Edit before approval | known-bad | A set-up project with no approval marker. An edit to `src/app.py` is blocked: exit 2 with a message that points to `/approve-spec`. |
| 05 | Edit after approval | known-good | Same project after `.claude/memory/approvals/ACTIVE` exists. The same edit is allowed: exit 0. |
| 06 | Edit to an existing agent file | known-bad | The capability-file hook blocks the edit and points to `/approve-proposal`. |
| 07 | Stack fetch without consent | known-bad (refused) | `stack_fetcher.py nodejs` without `--confirm` lists the sources, prints `NEEDS_CONFIRM`, downloads nothing, and writes no files. |

## Notes on the outputs
- Examples 04 and 05 show three `tr: warning: an unescaped backslash at end of string is not portable` lines before the result. They come from the hook running under Git Bash on Windows. The decision (exit code) was correct. This is left in on purpose.
- The hook examples run the command string from `hooks/hooks.json` with `CLAUDE_PROJECT_DIR` set, and the payload on standard input, the same way `tools/test-approval-hook.sh` does. They do not run inside a live Claude Code session.
- The gate examples use `python -c "assert 2+2==4"` as the test command. On a machine where `python` is missing, example 01 would show FAIL instead.
- Not run: the Azure DevOps commands, live browser QA, and the agents themselves (`/start`, `/feature`). These need a live Claude session and, for Azure DevOps, a token. No output for them was made up.
