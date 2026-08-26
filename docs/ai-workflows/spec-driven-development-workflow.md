# Spec-Driven Development Workflow

Use this for complex tasks where scope, architecture, SEO, privacy, security, or behavior could drift.

## When To Use

Use for:
- new SEO pages;
- new site sections;
- calculator changes;
- Directus/API/lead pipeline work;
- analytics/cookie/legal changes;
- lead forms;
- navigation/catalog changes;
- major visual redesign;
- performance/image optimization;
- security/privacy changes.

Do not use for obvious one-line fixes or small text edits unless the owner asks.

## Modes

### PLAN-ONLY / SPEC-FIRST

The decision-complete plan is the final task deliverable. After returning it, stop: do not edit files or automatically begin implementation. Owner acceptance approves the planning artifact only; implementation requires a separate implementation request with its own scope and permissions.

### PLAN MODE BEFORE IMPLEMENTATION

The plan is an intermediate approval gate inside an implementation task. Use the approval lifecycle in `docs/ai-workflows/codex-implementation-workflow.md`: plan, owner approval or corrections, then implementation after explicit approval within the original authorized scope.

Plan approval never independently grants production, staging, commit, push, destructive actions, external writes, permission expansion, or scope expansion.

## Planning Chain

```text
1. Evidence and requirements
2. Ambiguity resolution
3. Design and architecture
4. Risk assessment
5. Implementation sequence
6. Validation plan
```

Only an implementation task with the required approvals continues from this plan into repository changes.

## Evidence And Ambiguity

- Inspect the relevant files, routes, screenshots, requirements, and owner-supplied facts.
- Separate verified facts from assumptions and recommendations.
- Resolve material ambiguity before making the plan decision-complete.
- Identify any owner decision that blocks safe implementation.

## Requirements

State:
- goal;
- in scope;
- out of scope;
- project constraints;
- likely affected files/areas;
- risks;
- definition of done.

## Design

Explain:
- approach;
- affected components/routes/data flow;
- visual and UX implications;
- SEO/security/privacy implications;
- how the result will be verified.

## Risk Assessment

Identify:
- likely failure modes and regressions;
- safety, privacy, SEO, UX, or operational risks relevant to the task;
- dependencies and approval boundaries;
- rollback or follow-up needs.

## Tasks

Break work into small, checkable steps:
- add route/content/component;
- add metadata/canonical/schema only when valid;
- update internal links if required;
- run checks;
- verify browser behavior.

## Implementation

Implementation is not part of a `PLAN-ONLY / SPEC-FIRST` task. When the approved task mode includes implementation, follow `AGENTS.md` and `docs/ai-workflows/codex-implementation-workflow.md` rather than duplicating the implementation lifecycle here.

## Verification Planning

Define checks appropriate to the planned change. Running them belongs to the later implementation task unless the current task explicitly authorizes read-only verification.

For SEO pages:
- route returns 200 locally;
- title/description/canonical correct;
- H1 exists and is unique;
- FAQ JSON-LD matches visible FAQ;
- no fake `Review`, `AggregateRating`, `Product`, or `Offer`;
- sitemap contains URL if required;
- no mobile/desktop overflow;
- no broken images;
- no console errors.

For visual tasks:
- desktop screenshot;
- mobile screenshot;
- no horizontal overflow;
- readable text;
- CTA visible.

For backend/API:
- targeted tests;
- no secret logging;
- no PII leakage;
- error paths checked.
