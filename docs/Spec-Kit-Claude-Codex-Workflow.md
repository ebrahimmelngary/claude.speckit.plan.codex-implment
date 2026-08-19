# Spec Kit Workflow: Claude Plans, Codex Implements

This repository uses [GitHub Spec Kit](https://github.com/github/spec-kit) as the shared contract between Claude Code and Codex CLI.

Claude creates and maintains the feature documents. Codex implements the approved tasks from those documents. This avoids relying on a direct Claude-to-Codex bridge: both agents work from the same files in the repository.

## Current setup

Both integrations are already installed:

- Claude Code skills: `.claude/skills/`
- Codex skills: `.agents/skills/`
- Shared Spec Kit files: `.specify/` and `specs/`
- Default Spec Kit integration: Claude

Confirm this at any time:

```sh
specify integration list
```

Do not run `specify init --force` in this repository for routine work. It is only for initial setup or a deliberate template refresh.

## Roles

| Role                     | Tool        | Responsibility                                                                                 |
| ------------------------ | ----------- | ---------------------------------------------------------------------------------------------- |
| Product and architecture | Claude Code | Define requirements, clarify scope, create the technical plan, generate tasks, review changes. |
| Implementation           | Codex CLI   | Implement the selected task, run relevant checks, inspect the diff, and report results.        |
| Shared source of truth   | Spec Kit    | Stores the constitution, specification, plan, and task list for the feature.                   |

## Feature workflow

### 1. Create the feature documents with Claude

From the repository root, open Claude Code and run these commands in order:

```text
/speckit.constitution
/speckit.specify <feature request>
/speckit.clarify
/speckit.plan <technical constraints>
/speckit.tasks
```

`clarify` is optional, but recommended when requirements are uncertain. The resulting feature directory will normally contain:

```text
specs/<feature-id>/
├── spec.md
├── plan.md
├── tasks.md
├── research.md              # when needed
├── data-model.md            # when needed
├── contracts/               # when needed
└── checklists/              # when generated
```

Before moving to Codex, ask Claude to verify that the specification, plan, and tasks are complete and that each task has clear acceptance criteria and test requirements.

### 2. Implement one task with Codex

Open Codex in the same repository and give it a bounded instruction. Replace `T001` with the next unchecked task in the feature's `tasks.md`:

```text
Read the active feature's spec.md, plan.md, tasks.md, and relevant existing code.

Implement only T001. Do not start later tasks or make unrelated changes.

Run the relevant tests, typecheck, and lint checks. Inspect the git diff.
If the task is complete and the checks pass, mark only T001 as complete in tasks.md.
Report the files changed, checks run, and any remaining risk.
```

Repeat this for one task at a time. This produces smaller, reviewable changes and makes it easy to stop or change direction.

> Important: `$speckit-implement` is intended to process **all** tasks in the active feature. Use it only when the full task list is ready to run. For the task-by-task workflow above, give Codex the explicit task instruction instead.

### 3. Review with Claude

After Codex completes a task, return to Claude Code and ask it to review the implementation against the feature documents:

```text
Review the current diff for T001 against spec.md, plan.md, and tasks.md.

Check acceptance criteria, regressions, architecture fit, tests, TypeScript quality,
and unnecessary changes. Do not edit code. Return prioritized findings only.
```

If Claude finds issues, send those findings to Codex with a request to fix only the findings for the current task. Do not proceed to the next task until the review is satisfactory.

### 4. Finish the feature

When every task is complete:

1. Run the project's full required checks.
2. Ask Claude to compare the final implementation with `spec.md` and `plan.md`.
3. Review `git diff` and commit the feature.
4. Open a pull request for human review.

## Guardrails

- Keep one active feature directory at a time when using the Spec Kit commands.
- Treat `spec.md`, `plan.md`, and `tasks.md` as the contract. Update them when the intended scope changes.
- Do not let Codex start every task at once unless that is deliberate.
- Keep generated build output, coverage reports, and secrets out of commits.
- The repository's Spec Kit hooks may offer to create commits before or after workflow stages. Review the proposed commit before accepting it.
- A direct MCP setup (`codex mcp-server`) is optional. It can let Claude invoke Codex, but it does not replace the shared Spec Kit documents or the review loop.

## Useful commands

```sh
# See installed Spec Kit integrations
specify integration list

# Start Claude's planning session
claude

# Start Codex's implementation session
codex

# Check the repository state before review or commit
git status --short
git diff --check
```
