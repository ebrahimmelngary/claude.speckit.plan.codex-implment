# claude-speckit-setup

A ready-to-drop-in [Spec Kit](https://github.com/github/spec-kit) configuration (v0.8.7) for
spec-driven development with **Claude Code** and **Codex**.

Copy these directories into any project and you get a structured workflow that takes a feature from
a written spec, through a plan and a task breakdown, to implementation — with the agent following
the same steps every time instead of improvising.

## What's in here

| Path | What it is |
| --- | --- |
| `.specify/templates/` | Templates for the spec, plan, tasks, checklist, and constitution |
| `.specify/scripts/bash/` | Shell scripts the commands call to set up feature dirs and check prerequisites |
| `.specify/extensions/git/` | Optional git extension — branch creation, naming validation, auto-commit |
| `.specify/memory/constitution.md` | Your project's rules. **Ships blank** — you fill it in first |
| `.specify/workflows/` | The `specify → plan → tasks → implement` workflow definition |
| `.claude/skills/` | 14 slash commands for Claude Code |
| `.agents/skills/` | The same commands for Codex and other agent runners |
| `AGENTS.md`, `CLAUDE.md` | Context stubs that point the agent at the current plan |

## Setup

Clone this repo and copy the config into your project root:

```bash
git clone https://github.com/<your-username>/claude-speckit-setup.git
cd your-project
cp -R ../claude-speckit-setup/{.specify,.agents,AGENTS.md,CLAUDE.md} .
mkdir -p .claude && cp -R ../claude-speckit-setup/.claude/skills .claude/
```

If your project already has an `AGENTS.md` or `CLAUDE.md`, don't overwrite it — copy the
`<!-- SPECKIT START -->` block out of the shipped file and paste it into yours.

Then open the project in Claude Code and run `/speckit-constitution` first. Everything else assumes
a filled-in constitution.

## The workflow

For the two-agent setup this config was built around — Claude writes the spec, plan and tasks;
Codex implements them — see [docs/Spec-Kit-Claude-Codex-Workflow.md](docs/Spec-Kit-Claude-Codex-Workflow.md).

```
/speckit-constitution   →  define your project's rules (do this once, first)
/speckit-specify        →  write the feature spec
/speckit-clarify        →  resolve ambiguities in the spec
/speckit-plan           →  produce the technical plan and design docs
/speckit-tasks          →  break the plan into an ordered task list
/speckit-analyze        →  cross-check spec, plan, and tasks for inconsistencies
/speckit-implement      →  execute the tasks
```

`/speckit-checklist` generates a custom review checklist, and `/speckit-taskstoissues` turns the
task list into GitHub issues.

## The git extension

Enabled by default via `.specify/extensions.yml`. It hooks into the commands above and will
**create branches and commit on your behalf**:

| Command | What it does |
| --- | --- |
| `/speckit-git-initialize` | Initialize a repo with a starting commit |
| `/speckit-git-feature` | Create a feature branch (`001-feature-name` or timestamped) |
| `/speckit-git-validate` | Check the current branch follows the naming convention |
| `/speckit-git-remote` | Detect the remote URL for GitHub integration |
| `/speckit-git-commit` | Auto-commit after a command completes |

If you'd rather drive git yourself, set `enabled: false` on the hooks in
`.specify/extensions.yml` before you start.

## Notes

- **The constitution ships blank on purpose.** It's the one file that must be project-specific —
  it's where you write the rules the agent is expected to hold every change to. Rules that name
  the command or CI gate enforcing them work far better than aspirational ones.
- **One deviation from stock Spec Kit:** `.specify/templates/tasks-template.md` has been changed
  from "tests are OPTIONAL — only if explicitly requested" to expecting the smallest meaningful
  test for each behavior change. If you prefer the original behavior, edit that line.
- Scripts are bash (`"script": "sh"` in `.specify/init-options.json`). The git extension also
  ships PowerShell equivalents.

## Credit

Spec Kit is built by GitHub — <https://github.com/github/spec-kit>. This repo is a packaged
snapshot of its generated config plus the tweak noted above; the templates, scripts, and command
definitions are its work, not mine. Check the upstream repo for licensing before redistributing.
