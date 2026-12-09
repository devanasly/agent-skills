# Evidence validation and finding statuses

## Status definitions

- **Compliant:** The requirement applies and evidence appropriate to it demonstrates satisfaction. State the scope and evidence; do not overgeneralize.
- **Non-Compliant:** The requirement applies and specific evidence demonstrates a violation. Missing files, access or evidence alone never establish this status.
- **Partial:** Evidence demonstrates that only some material parts are met or that implementation is incomplete.
- **Unverified:** Evidence is insufficient, unavailable, conflicting, inaccessible or not current enough to decide. State what would verify it.
- **Not Applicable:** The requirement's conditions do not apply, supported by a documented rationale and evidence or developer confirmation appropriate to the claim.

Do not mix finding status with applicability or policy class. If a requirement is conditionally applicable but the trigger is unknown, status is Unverified and applicability is Unknown; do not use Not Applicable.

## Evidence levels

- **L1 — Documentation Verification:** Policies, product docs, public legal pages or developer-provided records.
- **L2 — Source Code Verification:** Source paths, symbols and behavior visible in code.
- **L3 — Configuration Verification:** Build files, manifests, SDK settings, service config and declarations.
- **L4 — Build Artifact Verification:** Actual APK/AAB or other release artifact inspection.
- **L5 — Runtime Verification:** Observed behavior in a safe test environment/device/account.
- **L6 — External Service Verification:** Backend, provider, public URL, Console or external system evidence.

These are evidence types, not a universal reliability ranking. Choose what the requirement needs and cite multiple levels when useful. E.g. source manifest does not prove merged permissions; configuration does not prove final AAB; endpoint code does not prove deletion at all stores; local policy file does not prove public URL reachability; signing config does not prove a valid signed release artifact exists.

## Finding record

Give each requirement-level finding a unique stable ID and, where applicable: requirement; applicability rationale; policy classification and source; status; evidence level(s); verified observations vs inferred risks; exact path/line/symbol or external record; impact; priority and rationale; recommended remediation; acceptance criteria/tests; limitations and required follow-up. Never invent a citation, path, line, test outcome, quote or runtime result. Use a documented source location without line numbers where they cannot be reliably established. Missing evidence is a limitation, not a violation.

## Environmental limitation protocol

Record the attempted operation, tool/environment limitation and date when useful; avoid repeated retries; use a safe alternative; continue unaffected audit items. Classify affected conclusions Unverified. Distinguish an app defect evidenced independently from a failed inspection. Never bypass TLS validation, permission boundaries or production safeguards.
