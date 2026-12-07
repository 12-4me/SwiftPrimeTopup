# Step 4 — List Active Telecom Networks

- **Method:** `GET` or `POST`
- **Path:** `/api/networks`

### Example Request

```bash
curl -X GET https://swiftprimetopup.name.ng/api/networks \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-TRANSACTION-PIN: 1234"
```

### Success Response (`200 OK`)

```json
{
  "status": "success",
  "count": 3,
  "data": [
    { "network_id": 1, "network_name": "MTN", "network_code": "mtn", "status": "active", "airtime_min": "50.00", "airtime_max": "50000.00" },
    { "network_id": 2, "network_name": "GLO", "network_code": "glo", "status": "active", "airtime_min": "50.00", "airtime_max": "50000.00" },
    { "network_id": 3, "network_name": "AIRTEL", "network_code": "airtel", "status": "active", "airtime_min": "50.00", "airtime_max": "50000.00" }
  ]
}
```

---
[<- Previous: Step 3 (View Wallet Balance & Account)](./03-wallet-balance.md) | [Documentation Home](../README.md) | [Next: Step 5 (View Platform Data Pricing) ->](./05-data-pricing.md)
