# Step 7 — Purchase Airtime Recharge

- **Method:** `POST` only (`GET` -> `405 Method Not Allowed`)
- **Path:** `/api/airtime/buy`

| Parameter | Type | Required | Description |
|---|---|---|---|
| `network_id` | integer | Yes | Active network ID (`1`=MTN, `2`=GLO, `3`=AIRTEL) |
| `phone` | string | Yes | 11-digit Nigerian mobile number |
| `amount` | number | Yes | NGN amount (`50` – `50000`) |
| `request_id` | string | No | Optional client reference (`client_reference`, max 100 chars) |
| `webhook_url` | string | No | Optional per-request webhook callback URL |

### Success (`200 OK`)

```json
{
  "status": "success",
  "message": "Airtime recharge processed successfully",
  "data": {
    "reference": "SPT-AIR-4F8B1D2C90",
    "request_id": "AIR-ORDER-991",
    "status": "success",
    "network": "MTN",
    "phone": "08031234567",
    "amount": "500.00",
    "balance_after": "24639.00",
    "webhook_dispatched": true,
    "date": "2026-12-07 13:46:05"
  }
}
```

### Error Cases
- `402` Insufficient wallet balance.
- `404` `Invalid or inactive telecom network.`
- `422` Amount outside `₦50`–`₦50,000` or invalid phone number.
- `502` Provider error — **wallet automatically refunded**.

---
[<- Previous: Step 6 (Purchase Data Bundle)](./06-buy-data.md) | [Documentation Home](../README.md) | [Next: Step 8 (View Transactions & Single Status) ->](./08-transactions.md)
