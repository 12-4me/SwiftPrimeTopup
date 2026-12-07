# Step 10 — Integration Code Examples

### PHP Webhook Verification

```php
<?php
$raw    = file_get_contents('php://input');
$sig    = $_SERVER['HTTP_X_SWIFTPRIME_SIGNATURE'] ?? '';
$secret = 'YOUR_WHSEC_SECRET';

$expected = hash_hmac('sha256', $raw, $secret);
if (!hash_equals($expected, strtolower(trim($sig)))) {
    http_response_code(401);
    exit('Invalid signature');
}

$payload = json_decode($raw, true);
http_response_code(200);
echo 'OK';
```

### Node.js (Express) Webhook Verification

```js
const crypto = require('crypto');

app.post('/webhooks/swiftprime', express.raw({ type: 'application/json' }), (req, res) => {
  const sig = (req.get('X-SwiftPrime-Signature') || '').toLowerCase();
  const exp = crypto.createHmac('sha256', process.env.WHSEC).update(req.body).digest('hex');

  if (sig.length !== exp.length || !crypto.timingSafeEqual(Buffer.from(exp), Buffer.from(sig))) {
    return res.status(401).send('Invalid signature');
  }
  res.status(200).send('OK');
});
```

### Python Client Example

```python
import requests

HEADERS = {
    "Authorization": "Bearer YOUR_API_KEY",
    "X-TRANSACTION-PIN": "1234",
}
base = "https://swiftprimetopup.name.ng"

bal = requests.get(f"{base}/api/balance", headers=HEADERS).json()
air = requests.post(
    f"{base}/api/airtime/buy",
    headers=HEADERS,
    json={"network_id": 1, "phone": "08031234567", "amount": 500},
).json()
```

---
[<- Previous: Step 9 (Webhook Setup, Testing & Verification)](./09-webhooks.md) | [Documentation Home](../README.md)
