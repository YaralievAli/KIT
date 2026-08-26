# Safe AI Command Workflow

Use this workflow for command and action authorization boundaries and shell safety. General task structure belongs in `docs/ai-prompts/codex-lean-task-template.md`; the repository implementation lifecycle belongs in `docs/ai-workflows/codex-implementation-workflow.md`.

## Action Authorization

Treat these actions as independent permissions:
- file edits;
- staging;
- commit;
- push;
- merge;
- deploy;
- destructive commands;
- secret or environment mutation;
- external writes;
- permission expansion;
- scope expansion.

An action may proceed only when it is explicitly authorized and in scope. If it is not, stop before performing it. Authorization for one action does not authorize any other action.

Review-only and audit-only do not authorize file edits or Git mutations. File-edit authorization does not authorize staging. Staging does not authorize commit, commit does not authorize push, and push does not authorize merge.

Use selective staging only when staging is authorized. Never use `git add .`.

Production remains independently governed by the exact owner phrase in `AGENTS.md`; no other approval substitutes for it.

## Destructive Actions

- Require explicit authorization appropriate to the exact destructive action and target.
- Verify the resolved target before recursive delete, move, database mutation, migration, reset, or replacement.
- Do not conceal destructive behavior inside broad shell commands, scripts, generated command strings, or unrelated operations.
- Stop when the target, impact, rollback path, or authorization is ambiguous.

## External Writes And Permissions

- Read access does not imply write access.
- Sending or publishing, and creating, changing, or deleting external records, require explicit task-specific authorization.
- Installing apps/plugins, expanding permissions, or granting access requires separate explicit authorization.
- Preparing or previewing an external action does not authorize executing it.

## Safe Authorization Examples

```md
Review the listed files. Do not edit or perform Git mutations.
```

```md
Edit only the listed files. Do not stage, commit, or push.
```

```md
Stage only the listed files. Do not commit or push.
```

```md
Prepare the external change and stop before sending or publishing it.
```

## Shell Safety

Prefer:

```bash
git --no-pager status --short
git --no-pager diff --stat
git --no-pager diff --name-status
git --no-pager log -1 --oneline
```

If a pager opens, press `q`.

Prefer non-destructive inspection before mutation. Keep risky operations visible and separate rather than embedding them in a long compound command.

## Manual-First

The choice between owner/manual action and AI assistance is governed by `docs/ai-workflows/ai-routing-and-economy.md` and `docs/DECISIONS.md`. AI assistance does not change authorization boundaries.
