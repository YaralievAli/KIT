# Codex Prompt - Expert Board Review

```md
Task type:
review-only / audit-only.

Mode:
- Do not edit or stage files, commit, push, deploy, touch production, or perform external writes.
- Review-only and audit-only mean no file changes.

Subject to review:
[INSERT PAGE / URL / ROUTE / PR / DIFF / FEATURE]

Evidence / source of truth:
- [FILES, DIFF, URL, SCREENSHOTS, OWNER-SUPPLIED FACTS]

Read first:
- `AGENTS.md`
- `docs/ai-workflows/ai-expert-board-workflow.md`
- `docs/ai-prompts/codex-lean-task-template.md`
- [RELEVANT DOMAIN DOC]

Role selection:
- The orchestrator selects only roles relevant to the subject and explains the selection.
- Requested roles: [OPTIONAL ROLE LIST]
- Use the full board only for broad, high-risk, genuinely cross-functional work.
- Follow the role definitions, merging rules, and project guardrails in the expert-board workflow.

Task-specific checks:
- [QUESTIONS OR RISKS THIS REVIEW MUST COVER]

Acceptance / validation:
- Every finding has severity, evidence, impact, and a specific recommendation.
- Distinguish blockers from optional improvements and identify verification gaps.

Output:
1. Verdict: accept / accept with notes / needs fixes / block.
2. Selected roles and role findings.
3. Conflicts/tradeoffs.
4. Top prioritized actions.
5. Verification gaps.
6. Exact follow-up prompt if implementation is needed.
7. Confirm no files changed.
```
