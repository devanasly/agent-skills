# Comprehensive audit checklist

Each bullet is an audit area, not automatically a mandatory rule. Split into individual findings and classify using current official sources. Record non-applicable areas explicitly.

## ACC — Account and registration
- Identity, contact email/phone, personal vs organization, D-U-N-S where applicable, physical device verification, developer/package verification, unique application registration, account restrictions, trader status, merchant/tax/payment setup.
## PRV / TRM / DEL — Legal documents
- Privacy policy in app and public Console URL; identity/contact, data access/collection/use/sharing, security, retention/deletion, SDK consistency; see legal references.
- Terms applicability, accurate service description, user rights, commercial and category-specific clauses; not universally mandatory.
- Account creation detection, in-app and external deletion request, actual account and associated data deletion, retention exceptions, secure verification, session revocation and subscription handling.
## DAT — Data Safety
- Inventory app, backend, SDKs, AI, ads, analytics, crash reporting, notifications, authentication, storage and payments. Map collection/sharing/purpose/optional status/ephemeral processing/encryption/deletion using official definitions. Verify internal-only exemption and declarations for other tracks. See data-safety-standard.md.
## SEC — Security
- TLS, authentication/authorization, token storage, session expiry, database access, input validation, secrets, logs, crash payloads, WebView, exported components, deep links, backups, storage, payment handling, dependency vulnerabilities, data minimization. Distinguish policy from security recommendations.
## PER / CON — Permissions and consent
- Inspect source and merged manifests, including transitive SDK permissions. Map purpose, core functionality, runtime request, denial behavior, restricted declarations and less intrusive alternatives.
- Camera, microphone, location/background location, contacts, calendar, SMS/call logs, phone state, photos/video, storage/all files, notifications, accessibility, VPN, package visibility, exact alarms, foreground services, full-screen intents, Bluetooth/nearby devices, Health Connect, identifiers, package installation and other sensitive APIs.
- Photo Picker where appropriate; prominent in-app disclosure and affirmative consent before unexpected sensitive access where required. Explain data, purpose and sharing; no preselected consent, inactivity or auto-dismissal as consent. Verify withdrawal where applicable; legal pages alone do not replace disclosure.
## POL — Content and category policies
- Prohibited content, child safety, Families, audience, rating, UGC moderation/reporting/blocking, AI-generated content and reporting, financial/loans/investment, crypto, health, news, gambling/contests, dating/social, government, IP/copyright/trademark, impersonation, deception, spam, repetitive content, minimum functionality, malware, network/device abuse and unauthorized access. Retrieve specific policies only as applicable.
## MON — Ads and payments
- Ads declaration, SDKs, advertising ID, consent, age appropriateness, disruptive/deceptive ads, rewarded ads. Digital vs physical purchases, Play Billing applicability and regional exceptions, pricing, renewal, trials, cancellation, refunds, purchase verification/restoration and entitlements.
## BLD — Build and compatibility
- Target/min/compile SDK, AGP/Gradle/Java/Kotlin/framework compatibility, application ID, version name/code, release configuration, AAB, Play App Signing/upload key, 64-bit/ABIs, 16 KB native libraries, debuggable flag, production endpoints, mock/debug removal, dependency and Android behavior changes. See android-release-standard.md.
## QUA — Quality
- Launch, core flows, crash/ANR, navigation, loading/empty/error states, network/offline, permission denial, session expiry, authentication, responsive layouts, accessibility, localization/RTL, links, placeholder/unfinished features, performance/resource use. Distinguish minimum-functionality policy from optional quality improvements.
## STR — Store listing
- Title, short/full description, current limits, icon, feature graphic, screenshots, optional video, category/tags, contact/support, legal URLs, localization, countries/pricing, device-specific assets, accurate claims and screenshots, IP rights.
## DEC — Console declarations
- Privacy, Data Safety, App Access, ads, rating, audience, deletion, restricted permissions, finance/health/news/government, advertising ID and other category declarations. Review access instructions for login, OTP, 2FA, subscriptions, geo/organization restrictions and hardware. Never commit reviewer credentials.
## TST — Testing
- Track/account-specific eligibility, continuous tester opt-in, meaningful participation, feedback, fixes, production access, pre-launch reports, Android Vitals, devices, authentication/deletion/permissions/network/payment/security tests. See testing-requirements.md.
## REL — Release and maintenance
- Production eligibility, artifact validation, release notes, availability/pricing, final declarations, policy status, review submission, staged rollout when suitable, monitoring, incident response, feedback, dependency maintenance, future policy deadlines and updates to privacy/Data Safety when practices change.
