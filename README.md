# KIELVLY AI TIKTOK BOOSTER — Next.js V1.0 starter

This is the initial deployable website foundation for `kielvlybooster.com`.

## Included
- Responsive, light-theme marketing website
- Service catalog and calls to action
- Next.js + TypeScript project setup
- PostgreSQL Prisma schema for users, services, orders, payments and audit logs
- Environment variable template

## Run locally
1. Install Node.js 20.9+.
2. Extract this folder.
3. Copy `.env.example` to `.env` and set `DATABASE_URL`.
4. Run `npm install`
5. Run `npx prisma generate`
6. Run `npm run dev`
7. Open `http://localhost:3000`

For a first deployment, push the project to a private Git repository and deploy through a Next.js-compatible host. Add the production database URL and `APP_URL` in the host's secret environment settings.

## Production work still required
This is a website starter, not a finished transactional SaaS. Before taking customers or money, implement:
- Secure registration/login, password hashing, email verification, session management and role-based access control
- Server-side service/order creation with validation and rate limiting
- Wallet ledger with immutable transaction records; never let clients directly set balances
- Approved ABA/KHQR merchant integration and an eligible international gateway
- Signed webhook verification, idempotency, refunds and reconciliation
- AI provider integration on the server; do not expose API keys in browser code
- TikTok integrations only through approved APIs and advertising workflows
- Terms of Service, Privacy Policy, Refund Policy, support contact and security review

## Domain
Selected: `kielvlybooster.com`. Domain ownership and DNS have not been verified or configured. Purchase/register it through a registrar, then configure the DNS records provided by the hosting provider. Do not share registrar passwords or payment card details in chat.

## Safety and platform integrity
Only offer genuine audience-growth services, creator support, analytics and compliant advertising. Do not sell or automate fake followers, fake likes, bot views, or inauthentic engagement.
