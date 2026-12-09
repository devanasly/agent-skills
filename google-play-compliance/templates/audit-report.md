# Audit report

App / version / variant / architecture:
Scope / target track / policy verification date:
Evidence available / limitations:

## Summary
Executive summary: overall scope-limited conclusion, material risks and release-track conclusions.
Coverage summary: completed / partial / unverified domains and requirement-level denominator.
Finding counts by status: Compliant / Non-Compliant / Partial / Unverified / Not Applicable. State counting basis.
Critical blockers and separate Application Compliance, Technical Release Readiness, and Console/Developer Account Readiness decisions, with reasons.

## Scope, evidence and limitations
List target tracks, inspected components, verification levels (L1–L6), unavailable evidence, tool failures and policy source verification date. Explain that missing evidence is not a violation.

## Project and architecture overview
Frameworks/modules/variants, features, audience, markets, accounts, backend, monetization, integrations and intended release tracks; distinguish observed from developer-confirmed facts.

## Policy verification summary
Official sources opened, policy verification date, currently effective and upcoming requirements, applicable exceptions and offline/tool limitations.

## Coverage matrix
Use `coverage-matrix.md`. Include every required domain and relevant additional checklist domain. Domain summaries do not replace requirement-level findings.

| ID | Requirement | Classification | Applicability and rationale | Status | Evidence level and evidence (path/line/symbol/runtime) | Impact / action | Priority | Track | Official source / date |
|---|---|---|---|---|---|---|---|---|---|

## Permissions
| Permission | Manifest source | Purpose | Necessary | Runtime consent | Declaration | Status | Action |
|---|---|---|---|---|---|---|---|

## Legal review
Privacy / terms / deletion page / consent / Data Safety consistency; missing facts and contradictions.

## Manual actions
Use `play-console-checklist.md` for Console/account items. List hosting, developer confirmations and external actions separately. Never count Console-only requirements as application violations.

## Data lifecycle
Attach `data-inventory.md` and summarize collection, transmission, processing, storage, sharing, retention, backup and deletion traces, including unknowns.

## Android technical readiness and release artifacts
State source/configuration/artifact/runtime evidence separately. Do not claim artifact signing, merged permissions or final compatibility without artifact inspection.

## Closed testing and production readiness
Separate closed-test release prerequisites from ongoing testing/production access and production release requirements.

## Upcoming changes
| Rule | Effective date | Applicability | Impact | Preparation | Official source |
|---|---|---|---|---|---|

## Proposed remediation plan
Attach `remediation-plan.md`; include impacts, dependencies, side effects, acceptance criteria, required tests and developer decisions.

## Developer approval request
Request explicit approval by finding ID and scope. Audit approval alone does not authorize implementation.

Attach `data-inventory.md` and the separate Play Console checklist. Stop and request explicit approval.
