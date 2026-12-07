# Step 6 — Purchase Data Bundle

- **Method:** `POST` only (`GET` -> `405 Method Not Allowed`)
- **Path:** `/api/data/buy`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `network_id` | integer | Yes | Active network ID |
| `plan_id` | integer | Yes | Active plan ID from `/api/data/pricing` |
| `phone` | string | Yes | 11-digit Nigerian mobile number |
| `request_id` | string | No | Optional client reference (`client_reference`, max 100 chars) |
| `webhook_url` | string | No | Optional per-request webhook callback URL override |

### Success (`200 OK`)

```json
{
  "status": "success",
  "message": "Data purchase processed successfully",
  "data": {
    "reference": "SPT-DATA-9A1F3B8C20",
    "request_id": "ORD-20261207-001",
    "status": "success",
    "network": "MTN",
    "plan": "1GB SME",
    "phone": "08031234567",
    "amount": "311.00",
    "balance_after": "25139.00",
    "webhook_dispatched": true,
    "date": "2026-12-07 13:45:12"
  }
}
```

### Error Cases
- `402` Insufficient wallet balance.
- `404` `Invalid or inactive data plan selected.`
- `422` Missing field, invalid mobile number, or invalid `webhook_url`.
- `502` Provider delivery failed — **wallet is refunded automatically**, returning `reference` and restored `balance_after`.
- `503` `This data plan is currently unavailable.`

---
[<- Previous: Step 5 (View Platform Data Pricing)](./05-data-pricing.md) | [Documentation Home](../README.md) | [Next: Step 7 (Purchase Airtime Recharge) ->](./07-buy-airtime.md)
