# Step 8 — View Transactions & Single Transaction Status

## List Transactions
- **Method:** `GET` or `POST`
- **Path:** `/api/transactions`
- **Filters:** `type`, `status` (`success`, `pending`, `failed`), `search` / `reference`, `recipient` / `phone`, `from` (`YYYY-MM-DD`), `to` (`YYYY-MM-DD`), `page` (`1+`), `limit` (`1–100`, default `20`).

```json
{
  "status": "success",
  "pagination": { "total": 42, "page": 1, "limit": 20, "total_pages": 3 },
  "data": [
    {
      "reference": "SPT-DATA-9A1F3B8C20",
      "type": "data",
      "amount": "311.00",
      "status": "success",
      "recipient": "08031234567",
      "description": "API Data Purchase: MTN 1GB SME for 08031234567",
      "balance_before": "25450.00",
      "balance_after": "25139.00",
      "date": "2026-12-07 13:45:12"
    }
  ]
}
```

## Single Transaction Status
- **Method:** `GET` or `POST`
- **Paths:** `/api/transaction/{reference}` | `/api/transaction/status?reference={reference}`
- **Errors:** `422 Missing transaction reference.`, `404 Transaction not found or does not belong to this account.`

---
[<- Previous: Step 7 (Purchase Airtime Recharge)](./07-buy-airtime.md) | [Documentation Home](../README.md) | [Next: Step 9 (Webhook Setup, Testing & Verification) ->](./09-webhooks.md)
