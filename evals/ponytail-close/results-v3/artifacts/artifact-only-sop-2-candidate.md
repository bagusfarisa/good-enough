# Rotate the production Billing API key

## Prerequisites

- Admin access to the Billing Portal.
- Access to the production secrets manager.

## Procedure

1. In the Billing Portal, go to **Settings → API Keys** and generate a new key.
2. Update `BILLING_API_KEY` in the production secrets manager with the new key and trigger a rolling restart.
3. After the restart, check `/health/billing`. Proceed to step 4 only if it returns `200 OK`.
   - If it returns `401`, restore `BILLING_API_KEY` to the previous key, trigger another rolling restart to apply the restored secret, and alert On-Call Payments. Stop the rotation before revoking either key.
4. Revoke the old key in the Billing Portal.

## Completion check

Confirm that the old key is marked revoked in the Billing Portal and `/health/billing` still returns `200 OK`.
