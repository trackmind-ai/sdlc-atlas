# POC: sdlc-atlas 0.1.1

Type: Claude Code plugin. Owner: Trackmind (oss@trackmind.com). Status: tested on synthetic projects only; no pilot yet.

## A. Problem
- Who: teams that let AI agents write code in a real repository.
- What they do today: they ask an agent for a feature. The agent writes code. A person reads the diff at the end. Nothing stops the agent from coding before anyone has agreed what to build, and a skipped test tool can look like a pass.
- Evidence in the repo: `docs/GOVERNANCE.md` ("Why") describes the failure of agents changing their own rules after a casual "yes" (a described scenario, not a count). `CHANGELOG.md` 0.1.0 "Fixed" records that both edit hooks once failed open (they allowed the edits they should block); this was found and fixed before release.
- Field evidence: **no field evidence yet.** No ticket, delay or quote has been collected.

## B. Benefits
| Benefit | Before | After | Figure | Who |
|---|---|---|---|---|
| Fewer unapproved code edits | Nothing blocks an agent from editing code with no agreed spec | The edit hook blocks until a person runs `/approve-spec` | 3 of 3 test edits blocked, 3 of 3 allowed (measured, small sample). Rate in real use: estimated; pilot counts blocked edits per feature. | Tech lead |
| Honest quality gates | A missing tool can be skipped silently | Missing tool = FAIL; after the user declines = `SKIPPED (declined)`; never PASS | 0 wrong PASS rows in 9 of 9 gate checks (measured). | Reviewer |
| Time saved | Unknown | Unknown | **Estimated, not measured.** Pilot: time from request to merged PR with and without the plugin, 5 features each. | Developer |

## C. Idea and scope
Type: plugin. It adds 23 agents, 43 commands, 42 skills and 10 bundled stacks. A person approves a spec before agents may write production code (PreToolUse hook). `platform/scripts/run-gates.sh` runs quality gates in a fixed order and writes `gate_results.md`. Optional tools are installed only after asking.
Not in scope: judging whether the generated code or the spec is good; replacing human code review; any cloud service run by Trackmind.

## D. Success criteria
(Honest note: these were written after the repo's own tests had been run once, not before. For the pilot, fix the numbers before testing.)
1. Edit gate: blocks every code edit made with no approved spec, and allows every edit after approval. Target: 0 misses, 0 false alarms.
2. Gate runner: a missing tool gives FAIL until the user declines it, then `SKIPPED (declined)`. It must never give PASS for a tool that did not run. Target: 0 wrong rows.
3. Stack fetcher: without `--confirm` it makes no download and prints `NEEDS_CONFIRM`. Target: 0 files written, exit 0.

## E. Data and access
- Reads: the user's project files and `.claude/` state. Optional: Azure DevOps work items, read with the user's own token (`AZURE_DEVOPS_EXT_PAT`).
- Owner: the user or their employer. Writes only inside the project folder.
- AI service: the content Claude reads goes to Claude as part of the normal conversation. Check your own rules before using it on confidential code. See `DATA-HANDLING.md`.
- Personal or regulated data: none needed. Do not use it on patient or customer data unless approved.

## F. Risks
1. **A hook fails open** (allows edits it should block). It happened once (0.1.0). Handling: hooks fail closed if the payload cannot be read; `tools/test-approval-hook.sh` runs in CI.
2. **A person approves without reading.** The plugin cannot prevent this. Handling: limits section of the README; the pilot reviews approved specs.
3. **Wrong "pass" shown for an unrun check.** Handling: declined or missing tools are recorded as FAIL or `SKIPPED (declined)`, and the summary must say the check did not run (`tools/test-gates.sh`).

## G. Results (run on 2026-12-11, Windows 11, Git Bash, Python 3.14, plugin 0.1.1 files; all **measured**)
| Criterion | Result |
|---|---|
| 1. Edit gate (`tools/test-approval-hook.sh`) | 6 of 6 checks passed. Blocked: 3 of 3 expected blocks. Allowed: 3 of 3 expected allows. Misses 0, false alarms 0. |
| 1b. Same, my own run (examples 04, 05, 06) | Edit with no approval: blocked (exit 2). After approval: allowed (exit 0). Edit to an existing capability file: blocked. |
| 2. Gates (`tools/test-gates.sh`) | 9 of 9 checks passed. Examples 01 to 03: working test = PASS; missing tool = FAIL and exit 2; declined tool = `SKIPPED (declined)` and exit 0. |
| 3. Stack fetch (`tools/test-stack-fetch-consent.sh`) | 6 of 6 checks passed. Example 07: `NEEDS_CONFIRM`, exit 0, nothing written. |
| Package check (`tools/verify-package.sh`) | 116 checks passed, 0 failures. |

Total: 21 of 21 behaviour checks. Misses: 0. False alarms: 0.
Limits of this result:
- Only 6 edit cases and 9 gate cases. Not enough to estimate a real-world rate.
- One machine, one operating system. Not run on macOS or Linux.
- Observed noise: the second edit hook prints three `tr: warning: an unescaped backslash` lines on Git Bash. The decision (block or allow) was still correct.
- The Azure DevOps commands, live QA and the agents' own quality were not tested here.

**Comparison with a person: not done yet.** Pilot plan: 5 small features on a non-sensitive repository, each done once by a developer with the plugin and once without. Record time to merged PR, edits made before approval, defects a second reviewer finds. Success numbers for the pilot are to be set by the reviewer before it starts.

## H. Decision
Go / change / stop: to be decided at review.
Owner: ____________  Date: ____________  Next step: ____________
