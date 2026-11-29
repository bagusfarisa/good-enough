# Rotate the production Billing API key

## Prerequisites

- Admin access to the Billing Portal
- Access to the production secrets manager

## Procedure

1. In the Billing Portal, go to **Settings > API Keys** and generate a new key.
2. Update `BILLING_API_KEY` in the production secrets manager with the new key and trigger a rolling restart.
3. After the restart, check `/health/billing`. Continue to step 4 only if it returns `200 OK`.
   - If it returns `401`, restore the previous key in `BILLING_API_KEY`, trigger a rolling restart to apply it, and alert On-Call Payments before revoking any key. Stop the rotation.
4. Revoke the old key in the Billing Portal.

## Completion check

Confirm that the Billing Portal shows the old key as revoked and that `/health/billing` still returns `200 OK`.
