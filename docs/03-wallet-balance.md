# Step 3 — View Wallet Balance & Account

- **Method:** `GET` or `POST`
- **Paths:** `/api/balance` (Aliases: `/api/wallet`, `/api/user/wallet`)

### Example Request

```bash
curl -X GET https://swiftprimetopup.name.ng/api/balance \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "X-TRANSACTION-PIN: 1234"
```

### Success Response (`200 OK`)

```json
{
  "status": "success",
  "message": "Wallet balance retrieved successfully",
  "data": {
    "username": "merchant_user",
    "email": "developer@example.com",
    "phone": "08012345678",
    "wallet_balance": "25450.00",
    "currency": "NGN",
    "account_status": "active",
    "webhook_configured": true,
    "webhook_url": "https://merchant.example.com/webhooks/swiftprime"
  }
}
```

### Error Responses
- `401 Unauthorized` — Missing/invalid API key or missing/invalid Transaction PIN.
- `403 Forbidden` — Transaction PIN not set on the account.

---
[<- Previous: Step 2 (HTTP Status Codes & Validation Rules)](./02-errors-and-rules.md) | [Documentation Home](../README.md) | [Next: Step 4 (List Active Telecom Networks) ->](./04-networks.md)
