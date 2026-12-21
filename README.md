# ANVIAR

Official source repository for the ANVIAR proprietary trading evaluation platform.

> Status: under active development. This repository is not yet a production deployment.

## Project

ANVIAR is being developed as a multilingual trading evaluation platform with:
- ANVIAR ONE, ANVIAR DUO, and ANVIAR INSTANT programs
- Trader and owner dashboards
- Simulated trading account workflows
- Payment gateway adapter (NOWPayments integration pending approval and credentials)
- MT5 provider adapter (requires a contracted provider and verified API access)
- Reward request and certificate workflows
- English, Arabic, Urdu, Turkish, and Simplified Chinese interface targets

## Important disclosures

- Simulated trading accounts must never be represented as live brokerage accounts.
- Payment, MT5, email, and database integrations must not be treated as operational until configured and tested with real provider credentials.
- Demo data must be clearly identified as illustrative.
- Do not commit API keys, passwords, service-account JSON, private certificates, or production environment files.

## Development

The application uses Next.js, React, and TypeScript. See the project documentation and `.env.example` once the source files are uploaded.

## Deployment

Production deployment requires:
1. A secured hosting environment.
2. Production Firebase/database configuration.
3. Approved payment-provider access.
4. A contracted MT5 provider with documented account-management API access.
5. Email delivery configuration.
6. Legal and compliance review for the target markets.

## Security

Report security issues privately to the repository owner. Do not publish credentials or sensitive customer data in issues or discussions.
