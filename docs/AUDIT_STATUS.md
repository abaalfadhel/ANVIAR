# ANVIAR source review status

Date: 2026-12-22

The working source archive has been reviewed and prepared locally. The repository currently does not contain the full application source tree; only initial repository documentation and environment templates are committed.

## Local changes prepared
- Firebase web settings moved from an AI Studio-specific JSON file to NEXT_PUBLIC_FIREBASE_* deployment variables.
- AI Studio-specific Firebase project configuration removed from the prepared source tree.
- Public brand asset paths normalized.
- Firebase-dependent catalog/auth operations guarded until a real ANVIAR Firebase project is configured.
- Deployment checklist and updated README added.
- CI configuration prepared for lint, TypeScript checks, and production build.

## Checks
- 43 TypeScript/TSX files parsed with the TypeScript transpiler: zero syntax diagnostics.
- JSON files parsed: zero errors.
- Dependency installation timed out due to package registry connectivity.
- Lint, full typecheck, and production build have not been verified.

## Production blockers
- ANVIAR-owned Firebase project and reviewed Firestore rules.
- NOWPayments merchant approval and durable, idempotent webhook reconciliation.
- Contracted MT5 provider and provider-specific API implementation.
- Transactional email provider and verified sender domain.
- Encryption-at-rest for real MT5 account credentials.
- Complete translation QA for all five languages.
- Legal and compliance review for target jurisdictions.

Do not treat this repository as a live trading or payment platform until the full source is committed and all required tests and provider integrations are verified.
