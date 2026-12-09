# Policy classification guard

Keep policy class independent from finding status, remediation priority, risk severity and legal advice.

- **Mandatory:** An applicable requirement established by a current official Google/Android source. Cite the exact official source and explain why the app falls within its scope.
- **Conditional Mandatory:** A mandatory rule whose applicability depends on a condition. State the trigger, verified state of that condition, geographic/account/track/product exceptions and remaining uncertainty.
- **Recommended Engineering Practice:** A security, reliability, maintainability, accessibility or product recommendation not established as a Google Play requirement. Label its source/type and rationale; do not call it a policy violation.
- **Upcoming Requirement:** An officially announced future rule. Cite source and effective date, transition, applicability and tracks. It is not a current violation before it becomes effective unless the official rule says otherwise.

Separate Google Play requirements from security recommendations, software engineering recommendations, jurisdiction-specific legal considerations and product improvements. One item may have a high remediation priority without being mandatory. Do not treat R8 optimization, adaptive icon improvements, architectural patterns, state management, optional UI improvements or optional legal sections as mandatory unless a current authoritative source specifically applies. Never universalize payment restrictions: inspect product type, market, program eligibility and current geographic exceptions. If official verification fails, classification may remain provisional/Unverified; do not assert a current mandatory violation based solely on static memory or a secondary source.
