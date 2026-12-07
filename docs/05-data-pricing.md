# Step 5 — View Platform Data Pricing

- **Method:** `GET` or `POST`
- **Paths:** `/api/data/pricing` | `/api/data/plans`

Returns active data plans priced solely from SwiftPrime's database (`pricing_source: "platform"`).

| Optional Parameter | Type | Example |
|---|---|---|
| `network_id` | integer | `1` |
| `network` | string | `mtn`, `glo`, `airtel` |
| `plan_type` / `type` | string | `SME`, `CG`, `Direct`, `AWUF`, `Gifting`, `FibreX` |

### Success Response (`200 OK`)

```json
{
  "status": "success",
  "pricing_source": "platform",
  "count": 1,
  "data": [
    {
      "plan_id": 14,
      "network_id": 1,
      "network_name": "MTN",
      "plan_name": "1GB",
      "plan_type": "SME",
      "price": "311.00",
      "currency": "NGN",
      "validity": "30 Days",
      "status": "active"
    }
  ]
}
```

---
[<- Previous: Step 4 (List Active Telecom Networks)](./04-networks.md) | [Documentation Home](../README.md) | [Next: Step 6 (Purchase Data Bundle) ->](./06-buy-data.md)
