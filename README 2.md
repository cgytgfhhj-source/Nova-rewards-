# Nova Rewards — development package

The supplied HTML design has been retained as the starting visual style. The catalogue seed now contains 62 fashion products (the original 12 plus 50 additional items).

## Included
- Customer email/password registration and login with email OTP.
- One-time $1,000 promotional shopping-wallet Welcome Bonus after first successful email verification; not cash-withdrawable and protected against duplicate awards.
- Admin email/password login with email OTP.
- Main Owner plus limited admin roles.
- Product catalogue and product creation.
- Direct hosted card checkout for product orders, using a configured payment processor.
- Wallet top-up request flow, provider webhook payment confirmation, and an idempotent administrator approval/credit ledger.
- PostgreSQL schema, product catalogue and wallet tables.

## Setup
1. Install Node.js 20+ and PostgreSQL.
2. Create the database and run `psql "$DATABASE_URL" -f db/schema.sql`.
3. Copy `.env.example` to `.env` and set database, SMTP, session secret and application URL values.
4. Create the first Main Owner out-of-band by inserting an admin row with role `owner` and a bcrypt password hash. No public owner registration endpoint is provided.
5. Configure the approved card processor account, webhook signing secret and webhook endpoint `/api/webhooks/stripe`.
6. Run `npm install` and `npm start`.

## Welcome bonus
New customers receive a one-time $1,000 promotional shopping credit after their first successful email verification. The credit is added to the shopping wallet and recorded in the wallet ledger; a partial unique index prevents duplicate awards. It is not cash-withdrawable and must be governed by clear eligibility, expiry, purchase, refund and promotional terms. Apply the updated schema before deploying.

## Wallet top-ups
Wallet top-ups are **enabled in the supplied configuration** (`WALLET_TOPUPS_ENABLED=true`). Set this value to `false` to pause new top-up requests. A customer pays through the hosted card processor; a signed provider webhook confirms that the payment is paid and changes the request to `paid_pending_review`; only the authenticated Main Owner can approve it and credit the shopping wallet. The ledger uses a unique top-up reference to prevent duplicate credit. Do not credit a wallet based on a screenshot or customer-submitted receipt alone. Before accepting live wallet-funding payments, confirm that your selected payment provider permits this business model and complete any applicable local compliance review. Live card payments still require your own active provider account, API keys, webhook secret, and production setup.

## Required before production
This package is not deployed or production-certified. Complete and test CSRF protection, session rotation, persistent/rate-limited OTP challenges, email verification lifecycle, admin invitation acceptance, inventory reservation, refunds, shipping/tax, complete permission matrix, webhook raw-body middleware ordering, logging/monitoring, backups, recovery, security testing and processor onboarding. Have qualified counsel review the wallet model, promotional offers, consumer terms, tax and licensing obligations. Never collect card numbers or CVV on Nova Rewards servers.
