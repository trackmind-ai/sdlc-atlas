# sdlc-atlas

A Claude Code plugin for development teams that want AI agents to build software through a governed pipeline: a person approves the spec before any agent may write production code.

Version 0.1.1. Licence MIT. Owner: Trackmind.

Demo video: [sdlc-atlas walkthrough (about 6 minutes, YouTube)](https://youtu.be/oRwy4BY-QHc). A storyboard for a shorter cut is in [`DEMO-SCRIPT.md`](../../docs/submission/DEMO-SCRIPT.md).

## What it does

- Takes a requirement to production-ready code through versioned specifications, human approval gates, and quality gates that run in a fixed order and stop at the first failure.
- Blocks agent edits to production code until a human has approved a spec. A hook enforces this, not an instruction an agent might ignore.
- Runs quality gates (test, security, lint, build, browser QA, review) through `platform/scripts/run-gates.sh` and records PASS, FAIL, PENDING or `SKIPPED (declined)` in `.claude/memory/gate_results.md`.
- Records a declined external tool honestly. It is never shown as a pass.
- Asks before it installs a tool or downloads anything.

## Benefits

Numbers come from [`POC.md`](../../docs/submission/POC.md). All below are **measured** on synthetic projects, one machine, small samples. Real-world rates and time saved are **estimated** and are not yet measured; the pilot will measure them.

- Edit gate: 3 of 3 test edits without an approved spec were blocked, and 3 of 3 allowed cases were allowed (misses 0, false alarms 0).
- Honest gates: in 9 of 9 gate checks, a missing tool gave FAIL until declined, then `SKIPPED (declined)`. No wrong PASS.
- Consent: the stack fetcher made 0 downloads without `--confirm` (6 of 6 checks).

## Install

You need Claude Code (tested with 2.1.325), `bash`, and `git`. Python 3 is needed for stack fetching and some gates. Node.js is needed for Node and frontend stacks.

```text
/plugin marketplace add trackmind-ai/marketplace
/plugin install sdlc-atlas@trackmind
```

The Trackmind marketplace follows the `main` branch of this repository, so it installs the current version (0.1.1 at the time of writing). Check with `/plugin` that it shows the version you expect. No step uses `@latest`.

Then, in the project you want to govern, run `/start`.

## Use

Three prompts to start with:

1. `/start`. Interviews you one question at a time about the project, then sets up the governed layer in that folder.
2. `/feature add a due date to todo items`, then `/approve-spec todo/add-due-date` once you have read the spec. Agents cannot write production code until you approve.
3. `/quality-check`. Runs the quality gates in order and writes the results to `.claude/memory/gate_results.md`.

Worked examples with real inputs and outputs are in [`examples/`](../../docs/submission/examples/README.md).

## What is included

| Part | Count | What it does |
|---|---|---|
| Agents | 23 | Orchestrator plus specialists for requirements, specs, architecture, bootstrap, security, review, QA, tests, docs, release, incidents and retros |
| Commands | 43 | `/start`, `/feature`, `/fix`, `/approve-spec`, `/quality-check`, `/qa`, `/raise-pr`, `/release` and more |
| Skills | 42 | Reusable procedures such as spec writing, citation discipline, retry policy and live QA |
| Stacks | 10 | Per-stack agents and settings for React, Next.js, Vue, Angular, Node, NestJS, Python, FastAPI, PostgreSQL, Docker, plus a stack fetcher for others |

The four capability layers (platform, stack, organization, project) are described in the repository's `ARCHITECTURE.md`. A lower layer may only tighten the rules of the layer above.

## What it runs, sends and fetches

Nothing here is hidden. This is the complete list.

| What | When | Where it goes | Asks first? |
|---|---|---|---|
| `PreToolUse` hook on `Edit` and `Write` (capability files) | Every edit in a set-up project | Local only. Reads the tool call and local files | No (it only blocks or allows) |
| `PreToolUse` hook on `Edit` and `Write` (approval marker) | Every edit in a set-up project | Local only | No (it only blocks or allows) |
| `Stop` hook | End of a turn, only when pipeline state looks unfinished | Prints a reminder. Local only | No |
| `platform/scripts/run-gates.sh` | `/quality-check` and the orchestrator | Runs the test, security, lint and build commands declared in your `.claude/CLAUDE.md` | Declared by you |
| `platform/settings.json` copied to `.claude/settings.json` | `/start` | Your project only. 80 allow rules, 6 deny rules. Your user-level settings are not changed | Part of `/start` |
| Chrome DevTools MCP (`npx -y chrome-devtools-mcp@1.11.0`), Maestro MCP | Optional, for browser or mobile QA | Downloads from npm; Maestro installer from `get.maestro.mobile.dev` | Yes |
| `caveman` plugin (pinned commit of `github.com/JuliusBrussee/caveman`) | Optional | Downloads from GitHub | Yes |
| `create-next-app@16.4.2`, `create vite@9.2.1` | When scaffolding a project | npm | Part of the scaffold request |
| `pip install -r requirements.txt`, `npm install`, missing test, lint or security tools | When your stack needs them | Package registries | Yes, for a missing declared tool |
| `stack_fetcher.py` | `/fetch-stack` or `/start` for a stack that is not bundled | Public pages (list below) | **Yes, every time, before any download** |
| Azure DevOps commands (`/feature` from a work item, `/raise-pr`) | Only when you give a work item or raise a PR | `dev.azure.com`, with the token in `AZURE_DEVOPS_EXT_PAT` | Needs your token; does nothing without it |
| SonarQube gate | Only if you configure `SONAR_HOST` | Your `SONAR_HOST` | Configured by you |
| QA gate | Live QA | Local dev servers on `127.0.0.1` | Yes, before live QA starts |

Telemetry: none. Content fetched from work items or pages is treated as data, not as instructions.

### Hooks in detail

Two `PreToolUse` hooks on `Edit` and `Write`, plus one `Stop` hook. Both edit hooks do nothing in a project until you have run `/start` there. They switch on once the project has pipeline state (`.claude/memory/orchestrator_state.md`) or governance settings in its `.claude/settings.json`. In a set-up project:

- Edits to production code are **blocked** until an approval marker exists at `.claude/memory/approvals/ACTIVE`. The marker is written by `/approve-spec`, an approved `/fix`, or a `/bootstrap` go-ahead. Creating `.claude/gate-off` switches the gate off for non-pipeline work, and it shows up in `git status`.
- Edits to *existing* files under `.claude/agents`, `.claude/skills` and `.claude/commands` are blocked; change them with `/approve-proposal`.
- The `Stop` hook only prints a reminder when pipeline state looks unfinished.

The hooks read the tool call and local files only. They make no network requests.

### Permission settings

The plugin ships `platform/settings.json`, which `/start` copies into a governed project's `.claude/settings.json`. It adds a project-level allow list (80 rules) and a deny list (force push, `rm -rf /` and `rm -rf ~`, editing `.env` files and secrets, editing approved proposals). The allow list names specific commands rather than wildcards: `npx` is limited to eslint, tsc, vue-tsc, prettier, vitest, jest, vite, next, prisma, typeorm and license-checker, `claude mcp add` to the two QA servers below, and `pip install` to `-r requirements` files and bandit. Anything else (for example `npx some-other-package`) prompts you as usual. The plugin does not edit your user-level Claude settings.

### Software it can install, only after asking you

Every item below is optional: you are asked, and if you say no, nothing is installed and setup continues. Nothing in `/start`, `/setup` or the agents stops because you declined.

- Chrome DevTools MCP (`claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@1.11.0`) for browser QA of web frontends, and Maestro (`claude mcp add maestro -- maestro mcp`, with the official installer from `get.maestro.mobile.dev` if the CLI is absent) for mobile. The browser and device QA gate runs for frontend stacks. If you decline the tooling, the gate is recorded as `SKIPPED (declined)` and the final report states that the UI was not verified. It is never recorded as a pass, and a static source review is never presented as QA.
- The third-party `caveman` terse-output plugin, via its install script pinned to a fixed commit of `github.com/JuliusBrussee/caveman`. Declining skips terse-output enforcement; `/start`, `/setup` and the agents all continue without it.
- Project scaffolders pinned to exact versions: `create-next-app@16.4.2` and `create vite@9.2.1`.
- Tools a stack needs, such as `pip install -r requirements.txt` and `npm install`, in your project. If a declared test, lint or security tool is missing, you are asked whether to install it. If you decline, the tool is listed in `.claude/memory/declined_tools.md` and its gate is recorded as `SKIPPED (declined)`.

### Network access

- `stack_fetcher.py` downloads public pages to author a stack that is not bundled: the framework's documentation (for example nodejs.org, react.dev, fastapi.tiangolo.com), skill files from skillsmp.com and GitHub (github.com/davila7/claude-code-templates, github.com/JhonMA82/awesome-clinerules), and an agentdepot.dev search read through r.jina.ai. The search sites receive only the stack name. **It asks you every time before downloading anything**, listing those sources; without your yes it makes no network request, and saying no continues without that stack.
- Azure DevOps commands (`/feature` from a work item, `/raise-pr`) call `dev.azure.com` with the `AZURE_DEVOPS_EXT_PAT` token you provide in your environment. Without that variable they do nothing. Agents never push to protected branches; a human reviews and merges.
- The SonarQube gate calls the `SONAR_HOST` you configure, and the QA gate checks local dev servers on `127.0.0.1`.
- No telemetry.

### Files it writes

Inside your project only: `.claude/` (agents, skills, commands, settings), `.claude/memory/` (pipeline state, gate results, approvals), `.claude/specs/`, and documents such as ADRs and designs in the repository. It never writes outside your project except the optional `install.sh --platform` route described in the repository README.

## Data handling

- It reads your project files and, if you ask, Azure DevOps work items with your own token.
- State and results stay in your project folder under `.claude/`. The text Claude reads goes to Claude as part of the normal conversation. Named outside hosts are contacted only after you say yes (see the table).
- Nothing is sent to Trackmind. No telemetry.
- **No personal or patient data unless approved.** Do not run it on such data without approval.
- Full detail: [`DATA-HANDLING.md`](../../docs/submission/DATA-HANDLING.md). Do not put real credentials in `.claude/`; `memory/` and `specs/` are meant to be committed.

## Limits

- It cannot tell whether a spec or the generated code is good. A person who approves without reading defeats the approval gate.
- A passing pipeline is not a security audit.
- The hooks only act in projects where `/start` has set up the governed layer, and `.claude/gate-off` switches the edit gate off.
- Tested so far on one Windows machine with Git Bash, on synthetic projects. Not tested on macOS or Linux. Azure DevOps commands, live QA and agent output quality were not tested for this submission.
- The second edit hook prints three harmless `tr: warning` lines on Git Bash. The block or allow decision is still correct.
- Do not use it on patient or customer data, or when you cannot send code to Claude.

## Troubleshooting

- **An edit is blocked before any code exists.** The approval hook is doing its job: run `/approve-spec <feature>/<change>` after reviewing the spec. Approval is recorded in `.claude/memory/approvals/`.
- **"capability files already exist".** Those files change only through `/approve-proposal`, not by direct edits.
- **A tool is not installed** (the caveman plugin, browser or device QA tooling, a linter). The plugin asks whether to install it. If you say no it continues, and the matching gate is recorded as `SKIPPED (declined)` in `gate_results.md`. Nothing is shown as passed.
- **Live QA hits a CAPTCHA or login wall.** It asks you to finish the step by hand and resume, or to skip live QA.
- **Hooks do nothing in another project.** They only act in projects where `/start` has set up the governed layer.

## Support and licence

- Owner: Trackmind (oss@trackmind.com).
- Report a problem: <https://github.com/trackmind-ai/sdlc-atlas/issues>. For a security issue, do not open a public issue: see `SECURITY.md`.
- Architecture, governance, walkthrough and capability matrix are in the [repository](https://github.com/trackmind-ai/sdlc-atlas).
- Licence: MIT (see `LICENSE`). Legal has not yet confirmed the choice.
