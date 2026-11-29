# Rotate the production Billing API key

## Prerequisites

- Admin access to the Billing Portal
- Access to the production secrets manager

## Steps

1. In the Billing Portal, go to **Settings → API Keys** and generate a new key.
2. In the production secrets manager, update `BILLING_API_KEY` with the new key and trigger a rolling restart.
3. After the restart, check `/health/billing`. Proceed only if it returns `200 OK`. If it returns `401 Unauthorized`, restore the previous value of `BILLING_API_KEY`, alert On-Call Payments, and stop before revoking either key.
4. In the Billing Portal, revoke the old key.

## Completion check

Confirm that `/health/billing` returns `200 OK` after revocation and that the Billing Portal shows the old key as revoked.
