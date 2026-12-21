# ANVIAR

ANVIAR is an in-development proprietary trading evaluation platform.

**Repository status:** the repository currently contains its initial setup files. The complete reviewed application source is being prepared separately and has not yet been committed here. Do not connect this repository to a production deployment until the application source and its quality checks are present.

## Product scope

- ANVIAR ONE, ANVIAR DUO, and ANVIAR INSTANT program experiences.
- Public marketing pages, program comparison, rules, rewards, FAQ, and legal pages.
- Trader dashboard and single-owner administration interface.
- Firebase Authentication and Firestore integration architecture.
- NOWPayments adapter (production activation requires merchant approval and durable webhook reconciliation).
- MT5 provider adapter (requires a contracted provider and verified API specification).
- Email adapter and certificate verification workflow.
- English, Arabic, Urdu, Turkish, and Simplified Chinese language foundations.

## Technology target

- Next.js 15 / React 19 / TypeScript
- Tailwind CSS 4
- Motion for React
- Firebase Web SDK and Firebase Admin SDK
- PostgreSQL migration baseline

## Security

Never commit `.env.local`, service-account JSON, API secrets, payment credentials, MT5 credentials, database passwords, or certificate signing secrets. Firebase web configuration is browser-visible and must be restricted by allowed APIs and domains.

## Production gates

Do not represent simulated accounts as live brokerage accounts. Do not accept real payments, create real trading accounts, or promise reward settlement until provider approvals, secure integrations, legal review, and end-to-end tests are complete.

See the deployment and security documentation once the full source tree is added.
