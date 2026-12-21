# ANVIAR Deployment Checklist

## Source and quality
- [ ] Commit the complete reviewed application source tree.
- [ ] Run npm install.
- [ ] Run npm run lint.
- [ ] Run npm run typecheck.
- [ ] Run npm run build.
- [ ] Review all five languages and RTL layouts.

## Hosting and domain
- [ ] Import the complete repository into the hosting provider.
- [ ] Configure Node.js 20+ and Next.js build settings.
- [ ] Set APP_URL to the final HTTPS origin.
- [ ] Connect anviarfund.com after DNS and HTTPS verification.
- [ ] Store all server secrets in the host's secret manager.

## Firebase
- [ ] Create an ANVIAR-owned Firebase project.
- [ ] Configure NEXT_PUBLIC_FIREBASE_* values.
- [ ] Configure FIREBASE_SERVICE_ACCOUNT_JSON server-side only.
- [ ] Review and deploy Firestore security rules.
- [ ] Restrict the Firebase web API key by allowed APIs and domains.
- [ ] Configure authorized domains and bootstrap the single owner.

## Payments
- [ ] Obtain written NOWPayments approval for the business model and Iraq residency.
- [ ] Implement durable order/invoice records.
- [ ] Verify webhook signatures against raw request bodies.
- [ ] Implement persistent idempotency and reconciliation.
- [ ] Test all payment states before enabling production.

## MT5
- [ ] Contract with a provider that permits the intended prop trading model.
- [ ] Obtain documented Manager/API permissions.
- [ ] Confirm account limits, groups, leverage, symbols, and concurrency.
- [ ] Implement and test the provider-specific adapter.
- [ ] Do not claim live integration before verified provisioning.

## Legal and operations
- [ ] Approve terms, risk disclosures, simulated trading disclosures, and reward rules.
- [ ] Verify payout procedures and target-market restrictions.
- [ ] Configure email sender SPF, DKIM, and DMARC.
- [ ] Configure certificate signing secret.
