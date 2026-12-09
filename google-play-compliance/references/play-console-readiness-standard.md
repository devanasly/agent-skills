# Google Play Console and developer account readiness

Console and account readiness is an independent publishing assessment. Never require Console access to audit the application, infer a missing account or incomplete identity verification from inaccessibility, request credentials/OTP/identity documents/private keys, or classify inaccessible Console items as app defects. Mark them **Requires Manual Verification** and continue the app and technical audit. If the developer confirms there is no account, treat account creation and verification as administrative publishing prerequisites. The app can be compliant while publishing readiness is unverified; do not call the whole publication ready when required external steps remain unresolved.

Use a separate checklist/template. For each item record requirement, applicable condition, Console area, manual instructions, current official source and verification status. When access is unavailable, record **Unverified — Requires Manual Verification**; this is not an application finding or a claim the Console requirement is missing. Verify current requirements using official Console Help and announcements. Separate:

- account creation and account/developer identity, contact/email/phone/organization/device verification, account type and account creation date;
- app registration, package name, Play App Signing and upload-key setup;
- store listing, privacy policy and account deletion URLs, Data Safety, App Access, rating, audience, ads, sensitive permission and category declarations;
- payments/merchant setup, geography and billing program enrollment;
- internal/closed/open/production tracks, tester enrollment and any production-access application requirements.

Do not conflate requirements to create/publish a closed-testing release, maintain a test, apply for production access, or publish to production. Verify current applicability by account type, creation date, app state and track. Inaccessible items are unknown, not missing or failed. Do not attempt account access without authorization; use developer-observed evidence or safe instructions.
