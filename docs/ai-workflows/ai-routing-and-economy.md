# AI Routing And Economy

Use this guide to choose a capable model, work surface, and tool path without overspending or weakening KIT safeguards.

This guidance is advisory. It does not override `AGENTS.md`, `docs/DECISIONS.md`, task-specific scope, or production/deploy guardrails.

## Selection Principle

Choose based on:
- task ambiguity;
- risk and cost of error;
- amount of evidence and context;
- expected benefit from deeper reasoning;
- model availability in the current product/account.

Model names and product capabilities can change. They are operational guidance, not permanent architecture.

## Current Model Routing

### Sol

Use when deeper reasoning materially improves a high-stakes result, such as:
- critical architecture or difficult diagnostics;
- security, privacy, or production planning;
- contradictory or high-stakes audits;
- serious disagreements and cross-domain tradeoffs.

Sol is not required for every audit.

### Terra

Use as the practical default for most repository work:
- ordinary implementation and PR review;
- scoped Next.js or TypeScript work;
- UI and SEO polish;
- medium-complexity planning.

### Luna

Use for bounded mechanical work:
- inventory and file search;
- extraction, classification, and line/file mapping;
- diff summaries and structured cleanup.

Do not choose Luna for ambiguous research or synthesis merely because the task includes search.

## Reasoning Effort

Reasoning effort is separate from model choice:
- Low: narrow, simple tasks;
- Medium: default baseline;
- High or Extra High: use when complexity or risk justifies deeper reasoning;
- Maximum effort: reserve for rare tasks where additional reasoning is likely to improve an outcome with a high cost of error.

Pro mode, where available, is a separate model/product mode rather than a reasoning-effort level; choose it independently when its capabilities justify the additional cost or latency.

Maximum effort is not automatically better. Evaluate quality, completeness, time, and retries on representative work.

## Economy

- Use the least expensive and simplest capable setup that meets the task.
- Do not automatically use the strongest model.
- Manual owner action is appropriate for simple approval-sensitive Git or admin operations.
- AI remains useful for Git or admin work when it materially reduces error risk.

Advisory shorthand: `Sol decides when stakes justify it. Terra handles most work. Luna handles bounded mechanical work.`

## Surface Routing

Keep model selection separate from the work surface.

- **Normal Chat:** strategy, business decisions, prompt preparation, and lightweight review without direct local repository work.
- **ChatGPT Work:** deeper external or competitor research and document-heavy work across multiple sources, files, or apps when repository editing is not required.
- **Codex Desktop:** local repository inspection, implementation, Git, commands, tests, builds, diffs, and local browser QA.
- **Codex Cloud:** asynchronous isolated repository tasks that do not require localhost, local-only files, local resources, or the current interactive browser session.
- **Desktop browser:** supervised visual QA, localhost, exact viewports and screenshots, console/network inspection, and authorized browser sessions when appropriate.
- **Cloud Browser:** external web research and remote browser work, not localhost or local-machine QA.

## Skills, Apps, Plugins, And Browser

- **Skills:** stable, repeatable procedures after the workflow is proven in practice.
- **Apps/connectors:** structured access to external services, data, and supported service actions.
- **Plugins:** capability packages that may include skills, apps, or integrations.
- **Browser:** visual interaction or fallback when structured access is unavailable, or when visual verification is the task.

Use: `Need -> capability gap -> structured app/connector check -> permission review -> browser/plugin fallback where appropriate`.

Do not maintain a permanent vendor list; availability and permissions can change.

## External Approval Boundary

Reading an explicitly scoped connected source may be allowed when the task permits it.

Require explicit owner approval before:
- installing a plugin or app;
- expanding permissions;
- sending messages or publishing;
- creating or changing external records;
- performing any other external write or action.

## Prompt Context

- **Repo-bound Codex task:** reference `AGENTS.md` and relevant repository docs as the source of truth.
- **Detached Chat/Work task:** do not assume repository context is available; attach or summarize important task-specific guardrails and source facts.

## Expert Board

Select only the roles relevant to the task. Do not run every expert role for every review.

Use the full board only for broad, high-risk releases or genuinely cross-functional audits.
