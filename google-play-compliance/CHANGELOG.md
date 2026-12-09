# Changelog

## [1.1.0] - 2026-12-09

### Added
- **IMP-01:** Mandatory 18-domain audit coverage matrix and explicit domain dispositions.
- **IMP-02:** Dynamic end-to-end data lifecycle and storage inventory protocol.
- **IMP-03:** Full account/data deletion tracing, failure and safe-test requirements.
- **IMP-04:** Standardized finding statuses, evidence levels, and anti-fabrication rules.
- **IMP-05:** Evidence-backed policy classification separated from engineering guidance and priority.
- **IMP-06:** Current official policy freshness, dates, exceptions and offline limitations protocol.
- **IMP-07:** L1–L6 evidence categories distinguishing documentation, source, configuration, artifacts, runtime and external services.
- **IMP-08:** Enhanced fact-based privacy, terms and legal accuracy review.
- **IMP-09:** Safe public legal URL verification procedure covering reachability, redirects, TLS, relevant content, mobile access and non-destructive deletion-path checks.
- **IMP-10:** Conditional, geographic and eligibility-aware payment/subscription review.
- **IMP-11:** Standardized comprehensive audit report sections and impact-aware remediation plan.
- **IMP-12:** Mandatory report consistency and statistics validation.
- **IMP-13:** Explicit read-only, approved implementation and final verification phases.
- **IMP-14:** Tool failure and environmental limitation handling.
- **IMP-15:** Independent application, technical release and Console/account assessments.
- **IMP-16:** Separate manual publishing checklist with track distinctions.
- Added 13 synthetic behavioral evaluation scenarios and a v1.0.0 capability-preservation matrix.

### Changed
- Expanded the central workflow while keeping policy and verification detail in linked references.
- Updated reporting templates to use the new status model, coverage matrix and separate Console checklist.
- Updated the skill README and root repository structure description.

### Fixed
- Prevented inaccessible Console requirements, absent artifacts and missing evidence from being reported as application violations.
- Clarified that optional engineering/legal recommendations are not automatically mandatory policy.
- Added explicit consistency checks for finding IDs, applicability, counts, remediation references and readiness categories.

### Security
- Prohibited destructive deletion tests on production data and unauthorized account access.
- Required synthetic accounts for deletion verification and preserved the developer approval gate.
- Explicitly prohibited requesting credentials, OTPs, identity documents or private signing keys.
