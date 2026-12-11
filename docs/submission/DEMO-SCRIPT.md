# Demo video storyboard: sdlc-atlas (target 2:45, MP4, 1080p)

Status: the video is NOT recorded. This is the plan only. Use a throw-away demo project with synthetic data (a to-do app). No real keys, emails, tokens or internal URLs on screen.

| Time | On screen | Voice-over or caption |
|---|---|---|
| 0:00-0:20 | Slide, then a terminal showing an agent editing a file with no spec. | "AI agents can write code before anyone has agreed what to build. A skipped test tool can also look like a pass. Tech leads need a way to stop both." |
| 0:20-0:40 | Claude Code. Type `/plugin marketplace add trackmind-ai/marketplace` then `/plugin install sdlc-atlas@trackmind`. Show `/plugin` listing version 0.1.1. In the demo folder type `/start` and answer the questions. | "Install is two commands. `/start` sets up the governed layer in this folder only." |
| 0:40-1:10 | Type `/feature add a due date to todo items`. Show the spec it writes. | "The agent writes a spec first. It has not touched production code." |
| 1:10-1:30 | Ask the agent to edit `src/app.py` now. Show the hook message `BLOCKED: no approved spec` (same as `examples/04-output.txt`). | "The hook blocks the edit. This is a hook, not a polite request." |
| 1:30-1:50 | Read the spec on screen. Type `/approve-spec todo/add-due-date`. The edit now goes through (same as `examples/05-output.txt`). | "A person reads and approves. Only then can code be written." |
| 1:50-2:10 | Type `/quality-check`. Show the gate table. | "Gates run in a fixed order and stop at the first failure." |
| 2:10-2:30 | Show `examples/02-output.txt` (missing tool = FAIL), then `examples/03-output.txt` (declined = `SKIPPED (declined)`, never PASS). Point at `.claude/memory/gate_results.md`. Show the human approval step again (`/approve-spec`). | "Where the answer came from: the script, not the agent. A declined tool is recorded as not run. A person approves the spec." |
| 2:30-2:50 | Slide with the numbers from `POC.md`: 3 of 3 blocked, 3 of 3 allowed, 9 of 9 gate checks, 0 downloads without consent (all measured, small samples). Limits: needs Claude; not a security audit; one machine tested. Show the README. | "Time saved is not measured yet. The pilot will measure it. See the README for what runs, what it fetches and what it asks first." |

## Frame-by-frame check before publishing
Step through the whole video, not just a sample. Confirm in every frame:
- no API keys, tokens or `AZURE_DEVOPS_EXT_PAT` value (do not run `echo $AZURE_DEVOPS_EXT_PAT`);
- no personal or company email addresses, no real names in the terminal prompt or git config;
- no internal URLs, no home folder names that identify a person (use a clean demo folder);
- no real customer or patient data, only the to-do demo;
- text readable at 1080p; length 2 to 3 minutes; file under 50 MB (otherwise link it in the README).

Record the exact build you show (version 0.1.1). Record the date of the recording on the Trackmind Submission Standard checklist.
