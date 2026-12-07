# Step 2 — HTTP Status Codes, Errors & Validation Rules

| HTTP Status | Condition | Behavior |
|---|---|---|
| `200 OK` | Succeeded | `"status": "success"` + payload inside `data` |
| `204 No Content` | `OPTIONS` preflight | Empty body with CORS headers |
| `401 Unauthorized` | Auth failure | Missing/invalid API key or invalid Transaction PIN |
| `402 Payment Required` | Low wallet funds | Insufficient balance error showing Required vs Available NGN |
| `403 Forbidden` | PIN not configured | Account must configure a Transaction PIN first |
| `404 Not Found` | Missing/inactive | Unknown/inactive `plan_id`, `network_id`, or transaction reference |
| `405 Method Not Allowed` | Wrong HTTP verb | Sending `GET` to `POST`-only fulfillment/webhook endpoints |
| `422 Unprocessable` | Validation failure | Invalid Nigerian phone, bad amount (`₦50`–`₦50,000`), missing param, invalid URL |
| `500 Server Error` | System error | Invalid plan price or DB transaction error |
| `502 Bad Gateway` | Upstream/webhook fail | Failed VTU delivery (**wallet refunded automatically**) or test webhook non-2xx |
| `503 Unavailable` | Unmapped plan | Selected plan lacks an upstream mapping |

### Validation & Safety Rules
- **Phone Normalization:** Strips non-digits; converts `2348012345678` and `8012345678` -> `08012345678`; must match `/^0[789][0-9]{9}$/`.
- **Atomic Wallet Locks:** Uses `SELECT ... FOR UPDATE` before debiting and automatically refunds on any upstream failure while dispatching `transaction.failed`.

---
[<- Previous: Step 1 (Authentication & Dual Security)](./01-authentication.md) | [Documentation Home](../README.md) | [Next: Step 3 (View Wallet Balance & Account) ->](./03-wallet-balance.md)
