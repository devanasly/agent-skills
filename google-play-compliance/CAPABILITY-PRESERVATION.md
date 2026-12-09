# v1.0.0 → v1.1.0 capability preservation matrix

Baseline reviewed from the v1.0.0 files listed below. No intentional removal of capability. New statuses refine reporting semantics; see Change Notes.

| Original capability | v1.0.0 location | v1.1.0 location | Preservation | Improvement / intentional behavior change |
|---|---|---|---|---|
| Framework and agent independence | `SKILL.md`, README | `SKILL.md`, README | Preserved | Invocation syntax qualified by client/version; no provider dependency. |
| Project discovery and Git safety | `SKILL.md` | `SKILL.md`, coverage standard | Preserved | Required explicit coverage and limitations. |
| Current official policy verification | `SKILL.md`, official policy sources | `SKILL.md`, official policy sources, policy classification standard | Preserved | Dates, exceptions, track scope, and offline freshness explicit. |
| Comprehensive policy checklist (ACC, PRV/TRM/DEL, DAT, SEC, PER/CON, POL, MON, BLD, QUA, STR, DEC, TST, REL) | `references/compliance-checklist.md` | Same file plus coverage standard | Preserved | Every relevant area gets explicit disposition; no domain silently omitted. |
| Privacy policy assessment | `references/privacy-policy-standard.md` | Same file | Preserved | Classification guard, lifecycle and legal accuracy integrated. |
| Terms review and non-universal status | `references/terms-and-conditions-standard.md` | Same file | Preserved | Conditional legal and product context clarified. |
| Account deletion requirements | `references/account-deletion-standard.md` | Same file plus `references/data-lifecycle-standard.md` | Preserved | End-to-end stores, caches, jobs, indexes, failures and safe tests made explicit. |
| Data Safety, SDK and security review | `references/data-safety-standard.md` | Same file plus lifecycle/evidence standards | Preserved | Category-level inventory reconciled with policy and actual behavior. |
| Permission/consent review | `references/compliance-checklist.md` | Same file plus coverage matrix | Preserved | Existing sensitive permission breadth retained. |
| Android build, AAB, signing and 16 KB checks | `references/android-release-standard.md` | Same file | Preserved | Artifact evidence and safe build authorization clarified. |
| Testing and track readiness | `references/testing-requirements.md` | Same file plus Console readiness standard | Preserved | Current policy check; closed-test and production access explicitly distinct. |
| Audit and data inventory outputs | `templates/audit-report.md`, `templates/data-inventory.md` | Same templates plus coverage template | Preserved | Detailed domain, lifecycle and verification evidence required. |
| Remediation proposal/explicit approval | `SKILL.md`, `templates/remediation-plan.md` | Same locations | Preserved | Accepted finding IDs and impact/acceptance criteria required. |
| Final verification and readiness | `templates/final-release-report.md` | Same template | Preserved | Three independent readiness conclusions and verified-result rules. |
| MIT license | `google-play-compliance/LICENSE` | Same file, unchanged | Preserved | No change. |

## Change notes

The legacy status labels (`Passed`, `Missing`, `Failed`) are replaced in findings by `Compliant`, `Non-Compliant`, `Partial`, `Unverified`, and `Not Applicable` to prevent absence of evidence from being called a violation. Priority labels and readiness values remain. This is a deliberate reporting compatibility change; templates now define the required vocabulary. No policy domain, technical standard, approval rule or existing report purpose was removed.
