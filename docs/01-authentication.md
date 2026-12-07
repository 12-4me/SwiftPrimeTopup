# Step 1 — Authentication & Request Headers

Every SwiftPrime REST API endpoint enforces **dual verification**: an active **API Key** paired with your **4–6 digit Transaction PIN**.

| Credential | Recommended Header | Accepted Fallbacks (Priority Order) |
|---|---|---|
| **API Key** | `Authorization: Bearer <api_key>` | `X-API-KEY` -> `API-KEY` -> `api_key` param |
| **Transaction PIN** | `X-TRANSACTION-PIN: 1234` | `X-PIN` -> `transaction_pin` -> `pin` param |

- **CORS:** `OPTIONS` preflight returns `204 No Content` with `Access-Control-Allow-Origin: *` and allows `Content-Type, Authorization, X-API-KEY, API-KEY, X-TRANSACTION-PIN, X-PIN`.

### Error Responses

**401 Missing / Invalid API Key**
```json
{
  "status": "error",
  "message": "Unauthorized: Invalid or deactivated API key."
}
```

**403 Transaction PIN Not Configured**
```json
{
  "status": "error",
  "message": "Forbidden: Transaction PIN is not configured on this account. Please set your 4-digit transaction PIN first."
}
```

**401 Invalid Transaction PIN**
```json
{
  "status": "error",
  "message": "Unauthorized: Invalid transaction PIN."
}
```

---
[Documentation Home](../README.md) | [Next: Step 2 (HTTP Status Codes & Validation Rules) ->](./02-errors-and-rules.md)
