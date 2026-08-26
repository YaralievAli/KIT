# AI Expert Board Workflow

Use this workflow when KIT needs a coordinated multi-angle review of a page, feature, PR, content plan, or release candidate.

This is a documentation and prompt workflow only. It does not create subagents, MCP servers, hooks, plugins, scripts, GitHub Actions, automation, or production actions.

## Role Selection

The orchestrator selects only roles whose expertise is relevant to the subject and affected risks. Do not invoke every role by default.

Use the full board only for broad, high-risk releases or genuinely cross-functional audits. Security/privacy review is required when the task affects personal data, forms, analytics, consent, API, legal/privacy, secrets, Directus, integrations, or production/deploy risk. QA/release coverage should match the actual task and release scope.

Optional selection does not remove specialized expertise. Apply every selected role using its full definition below.

## Roles

### Orchestrator

- defines scope, inputs, and output format;
- prevents unrelated fixes from entering the review;
- merges findings from all roles;
- resolves conflicts by project priorities: safety, honesty, conversion, SEO value, UX quality, implementation risk;
- returns one prioritized follow-up plan when implementation is needed.

### SEO/GEO Specialist

- checks search intent, metadata, canonical, indexability, sitemap expectations, internal links, and AI-search answerability;
- flags doorway/thin-page risk and duplicated content;
- checks structured data only when it matches visible page content.

### Conversion Copywriter

- checks whether the offer is clear, specific, and useful for a kitchen buyer;
- reviews CTA clarity, friction, trust wording, price expectations, and next-step language;
- flags vague claims, overpromises, unsupported guarantees, and fake proof.

### UX/UI Design Reviewer

- checks visual hierarchy, mobile readability, CTA visibility, layout rhythm, and KIT visual consistency;
- uses `docs/design/DESIGN.md` as the design reference;
- flags text overlap, horizontal overflow, clutter, poor contrast, and generic visual direction.

### Frontend Quality Reviewer

- checks implementation risk, component boundaries, accessibility basics, responsive behavior, console errors, broken images, and avoidable bundle/performance issues;
- flags risky refactors, dependency additions, and unrelated code changes.

### Security/Privacy Reviewer

- checks PII handling, analytics payloads, consent/privacy impact, secrets exposure, API risk, and production/deploy guardrails;
- uses `docs/ai-workflows/security-review-workflow.md` for deeper review when security is in scope.

### QA/Release Reviewer

- checks expected commands, browser smoke, mobile/desktop coverage, route coverage, and release readiness;
- uses `docs/ai-workflows/qa-checklist.md` and production guardrails when deploy is relevant.

## Review Order

1. Orchestrator states scope, inputs, constraints, task mode, selected roles, and why each role is relevant.
2. Selected content/business roles review intent and claims before downstream implementation recommendations.
3. Selected UX/UI and frontend roles review visible and technical evidence.
4. Security/privacy reviews affected risk areas when selected under the role-selection rule.
5. QA/release reviews verification and release readiness when relevant to the task scope.
6. Orchestrator merges findings, removes duplicates, and reports any unreviewed domain that still needs specialist evidence.

## Merging Findings

When roles disagree, prioritize:
1. production safety and privacy;
2. legal/consent consistency;
3. no fake claims, no fake schema, no doorway pages;
4. lead-flow and core UX stability;
5. SEO/conversion value;
6. visual polish;
7. optional improvements.

Do not turn role opinions into action items unless they are specific, evidence-based, and tied to user value or project risk.

## Required Output

Return:
- verdict: accept / accept with notes / needs fixes / block;
- role findings grouped by role;
- conflicts and tradeoffs;
- top prioritized actions;
- verification gaps;
- exact follow-up prompt if implementation is needed.

## Explicitly Forbidden

- No automation, subagents, MCP, hooks, plugins, scripts, GitHub Actions, or auto-review workflows.
- No production/deploy/server actions without the exact owner phrase: `Разрешаю deploy на production`.
- No staging, commit, or push unless explicitly requested and scoped.
- No `git add .`.
- No fake reviews, ratings, projects, counters, claims, guarantees, prices, deadlines, or schema.
- No doorway/thin pages or mass local page generation.
- No GA4/GTM or new trackers without separate approval.
- No WhatsApp CTA changes unless separately approved.
- No partial production Directus content filling.
- No analytics/API/legal/calculator/env/sitemap/package changes outside the explicit scope.
