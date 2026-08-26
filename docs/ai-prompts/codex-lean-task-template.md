# Codex Prompt - Lean Task Template

Use this schema for repo-bound Codex tasks. Keep only the fields relevant to the task; domain procedures belong in the referenced workflows.

```md
Task type / mode:
[REVIEW-ONLY / PLAN-ONLY / IMPLEMENTATION / VISUAL QA / COMMIT-ONLY]

Goal:
[DESCRIBE THE REQUIRED OUTCOME]

Target / environment:
[REPOSITORY / BRANCH / ROUTE / LOCAL OR EXTERNAL TARGET]

Evidence / source of truth:
- [FILES, DIFF, URL, SCREENSHOTS, OWNER-SUPPLIED FACTS]

Read first:
- `AGENTS.md`
- `docs/DECISIONS.md` when owner decisions are relevant
- [RELEVANT WORKFLOW OR DOMAIN DOC]

Scope:
- Allowed: [FILES, AREAS, ACTIONS]
- Not allowed: [SYSTEMS OR ACTIONS OUTSIDE SCOPE]

Non-goals:
- [RESULTS THIS TASK MUST NOT PURSUE]

Approval / stop conditions:
- [STATE WHETHER EDITING, STAGING, COMMIT, PUSH, DEPLOY, OR EXTERNAL WRITES ARE ALLOWED]
- These actions are not allowed by default. Stop before material scope expansion or any destructive action, external write, permission expansion, production action, business-rule change, or schema/API/Directus/analytics activation that is not already explicitly authorized and in scope. Production remains subject to the exact owner permission in `AGENTS.md`, even if the task otherwise claims to authorize it. Approval for one action does not authorize any other action.

Acceptance / validation:
- [REQUIRED CHECKS AND SUCCESS CRITERIA]

Final report:
- [RESULT, CHANGED FILES OR FINDINGS, VALIDATION, LIMITATIONS, ACTIONS PERFORMED]
```

Evidence and source facts describe what may be trusted; they do not authorize implementation or external action.

Detached Chat/Work prompts cannot assume repository instructions are available. Attach or summarize critical guardrails and source facts for detached tasks.
