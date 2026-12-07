# SwiftPrime Topup REST API Documentation

Complete merchant REST API guide for **SwiftPrime Topup**, organized with a dedicated page for every integration step.

- **Production Base URL:** `https://swiftprimetopup.name.ng`
- **Authentication:** API Key + Transaction PIN required on every endpoint
- **Printable PDF (1 Page per Step):** [`SwiftPrime-Topup-API-Documentation.pdf`](./SwiftPrime-Topup-API-Documentation.pdf)
- **Interactive HTML Portal:** [`index.html`](./index.html)
- **Machine Specs:** [`openapi.yaml`](./openapi.yaml) | [`postman_collection.json`](./postman_collection.json)

---

## Step-by-Step Pages

| Step | Page | Description |
|---|---|---|
| **Step 1** | [Authentication & Dual Security](./docs/01-authentication.md) | Pass API Key + 4–6 digit Transaction PIN & CORS preflight. |
| **Step 2** | [HTTP Status Codes & Validation Rules](./docs/02-errors-and-rules.md) | Complete HTTP error map, phone normalization, and wallet refund safety. |
| **Step 3** | [View Wallet Balance & Account](./docs/03-wallet-balance.md) | Check NGN balance, account status, and webhook status via GET|POST /api/balance. |
| **Step 4** | [List Active Telecom Networks](./docs/04-networks.md) | Fetch active network IDs and airtime limits via GET|POST /api/networks. |
| **Step 5** | [View Platform Data Pricing](./docs/05-data-pricing.md) | Fetch active data plans with SwiftPrime retail pricing via /api/data/pricing. |
| **Step 6** | [Purchase Data Bundle](./docs/06-buy-data.md) | Execute data fulfillment with auto-refund protection via POST /api/data/buy. |
| **Step 7** | [Purchase Airtime Recharge](./docs/07-buy-airtime.md) | Instant airtime top-up (₦50–₦50,000) with auto-refund via POST /api/airtime/buy. |
| **Step 8** | [View Transactions & Single Status](./docs/08-transactions.md) | Filter paginated history via /api/transactions or query /api/transaction/{ref}. |
| **Step 9** | [Webhook Setup, Testing & Verification](./docs/09-webhooks.md) | Configure webhook URL, test signed delivery, and verify X-SwiftPrime-Signature. |
| **Step 10** | [Complete Integration & Webhook Code Examples](./docs/10-code-examples.md) | Ready-to-use PHP, Node.js, cURL, and Python snippets. |
