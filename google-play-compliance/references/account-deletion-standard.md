# Account and data deletion

Verify current Google policy and exceptions. When users can create an account within the app, current Google Play policy requires a readily discoverable in-app option to request account deletion and an external web resource through which deletion can be requested; verify current wording and applicability against [Google Play's account deletion requirements](https://support.google.com/googleplay/android-developer/answer/13327111). Check actual account and associated data deletion; temporary deactivation alone is insufficient. For account-free apps assess separate data deletion obligations.

## Audit implementation
Trace the complete user-facing request from UI and external route through identity verification, authorization, orchestration and every discovered backend/local store. Dynamically check authentication records, sessions/tokens, primary and related database records, foreign-key relationships, uploaded and generated files, caches, local device data, search indexes, vector embeddings, queues and pending jobs, third-party processors, logs and backups where evidence indicates they exist. Do not assume any system exists. Record the deletion trigger and whether it is immediate, asynchronous, partial, soft deletion, anonymization or another process; assess retries, failures, orphaned data and status communication.

Cross-check implementation against Privacy Policy, Data Safety, public deletion page and stated retention. Identify legitimate legal or security retention exceptions and verify disclosure; do not require immediate physical removal of every backup when a disclosed, legitimate retention period applies. A UI button, endpoint or authentication deletion alone does not prove complete deletion. Where production runtime evidence is unavailable, mark the result Unverified and propose safe integration tests with synthetic accounts. Never execute destructive tests against real users, production databases or production services. Reauthentication, idempotency and audit trails are engineering recommendations unless independently required.

## External page recommended structure
- App and verified developer identity; clear deletion heading.
- Functional request path (form, appropriate email or other policy-compliant mechanism), instructions and secure identity verification.
- Data deleted, retained data and reasons, confirmed retention and processing timeframe.
- Subscription guidance if applicable, support contact and privacy link.

Verify public discoverability and functional request path; an instruction to reinstall the app is insufficient. Prevent unauthorized deletion. Do not expose account identifiers or secrets. Distinguish request submission from completion. Do not invent URLs or publish without authorization.

When a deletion URL is available and network access is permitted, inspect HTTP status/redirects, HTTPS/TLS, public access without authentication, mobile rendering, correct app identification, and whether the stated request path is present and functional in a non-destructive way. Never submit a real deletion request during URL verification. Do not bypass certificate/security controls. If DNS, TLS, network restrictions or unavailable tools prevent a decision, report the precise limitation and leave accessibility Unverified rather than declaring the site unavailable.
