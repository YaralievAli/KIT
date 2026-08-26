# Codex Prompt - Scoped Implementation

```md
Task type / mode:
[PLAN MODE FIRST / IMPLEMENTATION ALLOWED NOW]

Goal:
[DESCRIBE THE REQUIRED OUTCOME]

Evidence / source of truth:
- [FILES, DIFF, SCREENSHOTS, OWNER-SUPPLIED FACTS]

Read first:
- `AGENTS.md`
- `docs/ai-workflows/codex-implementation-workflow.md`
- `docs/ai-prompts/codex-lean-task-template.md`
- [RELEVANT DOMAIN DOC]

Scope:
- Allowed: [FILES / AREAS / ACTIONS]
- Not allowed: [FILES / SYSTEMS / ACTIONS OUTSIDE SCOPE]

Non-goals:
- [OUTCOMES THIS TASK MUST NOT PURSUE]

Authorization / stop conditions:
- Local file edits are authorized only when `IMPLEMENTATION ALLOWED NOW` is selected. Plan Mode follows the approval lifecycle in the implementation workflow.
- Staging, commit, push, and deploy are not authorized unless this task explicitly grants each action. Production additionally requires the exact owner permission defined in `AGENTS.md`.
- Stop before material scope expansion or any destructive action, external write, permission expansion, or business-rule or integration change that is not already explicitly authorized and in scope. Approval for one action does not authorize any other action.

Implementation:
- Make the smallest safe in-scope change.
- Preserve unrelated user changes and follow the applicable repository and domain guardrails.

Acceptance / validation:
- [REQUIRED CHECKS AND SUCCESS CRITERIA]
- Report any check that could not run and why.

Final report:
- Summary and changed files.
- Validation results and any risks or limitations.
- Whether staging, commit, push, deploy, or external writes occurred.
```
