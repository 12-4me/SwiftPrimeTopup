# Step 9 — Webhook Configuration, Testing & Signature Verification

### Endpoints
1. `GET|POST /api/webhook` — Fetch `webhook_url`, `webhook_secret`, supported events, and recent deliveries (`15`).
2. `POST /api/webhook/update` (alias `/api/webhook/set`) — Save or clear (`""`) `webhook_url`, or pass `regenerate_secret: true` to rotate `whsec_...`.
3. `POST /api/webhook/test` — Dispatch live signed `webhook.test` event (`200` on `2xx`, `502` on receiver error, `422` if no URL is configured).

### Webhook Headers & Events
- **Headers:** `X-SwiftPrime-Event`, `X-SwiftPrime-Signature`, `X-Webhook-Signature`
- **Signature Algorithm:** Lowercase hex `HMAC-SHA256(raw_body, webhook_secret)`
- **Events:** `transaction.success`, `transaction.pending`, `transaction.failed`, `transaction.refunded`, `wallet.funded`, `webhook.test`

```json
{
  "event": "transaction.success",
  "timestamp": "2026-12-07T13:45:12+01:00",
  "data": {
    "reference": "SPT-DATA-9A1F3B8C20",
    "type": "data",
    "status": "success",
    "amount": "311.00",
    "recipient": "08031234567",
    "balance_before": "25450.00",
    "balance_after": "25139.00",
    "request_id": "ORD-20261207-001"
  }
}
```

---
[<- Previous: Step 8 (View Transactions & Single Status)](./08-transactions.md) | [Documentation Home](../README.md) | [Next: Step 10 (Complete Integration & Webhook Code Examples) ->](./10-code-examples.md)
