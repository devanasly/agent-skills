# Account and data deletion

Verify current Google policy and exceptions. If account creation is available within the app, generally provide a readily discoverable in-app deletion request and external web resource for initiating deletion without reinstalling. Check actual account and associated data deletion; deactivation alone is insufficient. For account-free apps assess separate data deletion obligations.

## Audit implementation
Trace request, identity verification, authorization, backend deletion, authentication records, sessions/tokens, database relations, uploads, processors and backups. Identify legitimate retention exceptions and disclose reasons. Check failure/retry behavior and subscription cancellation guidance. Test only with authorized disposable accounts. Reauthentication, idempotency and audit trails are engineering recommendations unless independently required.

## External page recommended structure
- App and verified developer identity; clear deletion heading.
- Functional request path (form, appropriate email or other policy-compliant mechanism), instructions and secure identity verification.
- Data deleted, retained data and reasons, confirmed retention and processing timeframe.
- Subscription guidance if applicable, support contact and privacy link.

Verify public discoverability and functional request path; an instruction to reinstall the app is insufficient. Prevent unauthorized deletion. Do not expose account identifiers or secrets. Distinguish request submission from completion. Do not invent URLs or publish without authorization.
