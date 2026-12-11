# Data handling: sdlc-atlas 0.1.1

## What data it reads
- Your project files and the `.claude/` folder in the project you run it in.
- Optional: Azure DevOps work items (title, description, attachments, links), read with your own token in `AZURE_DEVOPS_EXT_PAT`. Without that variable nothing is read.
- Optional: the pages named in the README table, only when you say yes to a stack download.

## Where it goes
| Data | Goes to | When |
|---|---|---|
| Pipeline state, specs, approvals, gate results | Files in your project under `.claude/` (and ADRs or designs you ask for in the repository) | Always. Nothing is written outside the project, except the optional `install.sh --platform` route. |
| Anything Claude reads or writes during a run | Claude (the AI service you already use with Claude Code), as part of the normal conversation | Always. Plugin agents are prompts inside your Claude session; the plugin has no server of its own. |
| Stack name (only) | agentdepot.dev and skillsmp.com searches | Only after you say yes to `stack_fetcher.py --confirm`. |
| Your token and work item ID | `dev.azure.com` | Only when you use the Azure DevOps commands. |
| Gate commands you declared | Run on your machine. SonarQube results go to the `SONAR_HOST` you set | When you run `/quality-check`. |

No telemetry. Nothing is sent to Trackmind.

## Retention
- Files stay in your project until you delete them. `.claude/memory/` and `.claude/specs/` are meant to be committed, so they live in your git history.
- Trackmind keeps nothing, because it receives nothing.
- How long Claude keeps conversation content is set by your Claude plan and account settings, not by this plugin.

## Personal data
- The plugin is not designed to hold personal data, and no personal or patient data is needed to use it.
- If your code, work items or attachments contain personal data, an agent can read them and they go to Claude. Do not use the plugin on such data unless your organisation has approved it.
- Never put credentials in `.claude/`. Tokens belong in environment variables. `SECURITY.md` counts a token written into a spec, log, state file or PR body as a vulnerability: report it (see `SECURITY.md`).
- The `examples/` folder uses synthetic data only.

## Can it go through an AI service?
Yes, it must. It runs inside Claude Code, so project content that agents read is sent to Claude. If your data may not go to Claude, do not use this plugin on it.

## Review notes
- Fetched content (work items, web pages) is treated as data, not as instructions.
- Legal and data-protection confirmation: not yet done.
