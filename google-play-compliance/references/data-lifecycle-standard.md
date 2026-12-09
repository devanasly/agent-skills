# Data lifecycle audit

Discover mechanisms from the inspected project and available evidence; examples below are search prompts, not assumptions. Consider relational/NoSQL and local databases, files, object/cloud storage, caches, distributed caches, vector stores, search indexes, queues, background jobs, analytics, authentication, third-party APIs, AI services, logs, device storage and backups when relevant. Include components outside the repository only when evidence identifies them. Record unavailable backend/provider behavior as Unverified.

## Trace each data category

For every category and purpose, trace:

1. **Collection:** user input, SDK/API, permissions, device-generated or imported source; optionality and consent/disclosure.
2. **Transmission:** endpoints and recipients, protocol/encryption evidence, triggers, and whether the transfer is established or inferred.
3. **Processing:** app/device/backend/provider location, transformations, derived data, AI prompts/outputs and access boundaries.
4. **Storage:** concrete system and record/file/index/cache/log types, owner, region if known, encryption/access evidence and copies.
5. **Sharing:** external recipient, role/purpose, policy definition, contract/config evidence and onward processing uncertainty.
6. **Retention:** verified period or criteria, lifecycle triggers, backups and legal/operational exceptions; request facts instead of inventing them.
7. **Deletion:** user/admin trigger, propagation, retries, derived/cached/indexed copies, third parties, backup expiry and retained exceptions.

Cross-check inventory rows against Privacy Policy statements, Data Safety categories, SDK configuration, consent and account deletion statements. A library being present does not prove data transmission; absence of visible client code does not prove that backend processing is absent. Mark confirmed facts, inferences and developer-confirmed facts separately. Use the data inventory template and identify missing evidence as follow-up.
