# Report consistency validation

Before delivering an audit, check and correct all of the following:

1. Every required domain and preserved checklist domain has an explicit coverage row.
2. Each applicable requirement has its own finding or an explicit documented compliant/N/A disposition; domain summaries do not hide unassessed requirements.
3. Finding IDs are unique; every finding has a defined status and applicability; every N/A has a rationale.
4. Mandatory and conditional mandatory claims cite official sources and record current verification or limitation. Upcoming requirements are distinct from effective ones.
5. Confirmed violations, partial results, recommendations and unverified items are separately represented.
6. All summary counts are recomputed from detailed findings using stated inclusion rules. Do not count N/A or Console-only manual items as application violations. If using scores, define the formula and exclusions; do not use a score as proof of compliance.
7. Each remediation references an existing finding, has acceptance criteria and discloses dependencies, risks, side effects, required decisions and tests.
8. Limitations, unavailable evidence, unresolved assumptions and developer confirmations are disclosed.
9. Application Compliance, Technical Release Readiness, and Google Play Console/Developer Account Readiness have separate conclusions. Console access absence cannot reduce app results.
10. Intended test and production tracks are distinct; closed-testing entry/release steps are not conflated with later production-access eligibility.

Where counts are presented, state the counting basis (for example, unique requirement-level findings by current status). Coverage domain counts are separate from finding counts. Correct inconsistencies before delivery.
