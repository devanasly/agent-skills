# Mandatory audit coverage standard

Use the coverage matrix in every full audit. Assess each domain and each applicable requirement; do not infer compliance from an empty findings list. For every domain record identifier, applicability (Applicable / Not Applicable / Unknown), verification status, evidence and level, limitations, finding IDs, and required follow-up. Mark targeted or inaccessible areas explicitly. A Not Applicable rationale must state what was checked and why the condition is absent. Unknown applicability is not Not Applicable.

## Required domains

| ID | Domain | Minimum assessment |
|---|---|---|
| COV-01 | Project discovery and architecture | Modules, frameworks, variants, features, data flows, audience, markets, monetization, track, accessible components and evidence boundaries. |
| COV-02 | Current Google Play policies | Relevant live official sources, current/effective/upcoming state, exceptions, verification date and tracks. |
| COV-03 | Privacy Policy | Applicability, actual practices, required Google presentation, accessibility, accuracy and legal uncertainty. |
| COV-04 | Terms and Conditions | Applicability under category, contract, jurisdiction and product; distinguish recommended from mandatory. |
| COV-05 | Account and data deletion | Request paths, identity, auth and associated data, retention exceptions, external URL and failures. |
| COV-06 | Data lifecycle | Collection, transmission, processing, storage, sharing, retention, backup and deletion across discovered systems. |
| COV-07 | Data Safety | Actual app and SDK behavior reconciled against current disclosure definitions and tracks. |
| COV-08 | Android permissions | Source and merged manifests where available, sensitive API use, purpose, consent and declarations. |
| COV-09 | Security and data storage | Applicable security policies plus separately classified engineering risks and storage protections. |
| COV-10 | Third-party libraries and SDKs | Inventory, versions, permissions, data behavior, provider evidence and unresolved behavior. |
| COV-11 | Payments and subscriptions | Product type, regions, Play Billing applicability, exceptions, eligibility, disclosures and entitlement flow. |
| COV-12 | Content and generative AI | Applicable content/category rules, moderation, reporting, safety and AI data processing. |
| COV-13 | Android build requirements | Current applicable SDK/API and compatibility requirements, build configuration and track conditions. |
| COV-14 | Release signing and artifacts | Artifact presence, identity/version, signing, merged permissions, native compatibility and inspected evidence. |
| COV-15 | Google Play Console requirements | Separate Console-only declarations, account and publishing requirements; unavailable items are manual verification. |
| COV-16 | Closed testing | Current applicable entry/release/participation requirements, evidence and distinction from production access. |
| COV-17 | Production release readiness | App and technical blockers plus Console prerequisites; no readiness claim beyond reviewed scope. |
| COV-18 | Upcoming policy changes | Official announcements, effective date, applicability, affected tracks and preparation; distinguish from current blockers. |

Preserve additional domains in `compliance-checklist.md`, including ads, store listing, quality, permissions/consent and release maintenance. Map each to a COV domain or add a row with a stable identifier; do not drop it from scope. For every domain enumerate relevant individual requirements in the finding ledger. A matrix row is a navigation and completeness control, not a replacement for findings.
