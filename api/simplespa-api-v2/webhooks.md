---
icon: bell
---

# Webhooks

Webhooks tell your server when something changes in SimpleSpa, whoever made the change: front desk, online booking or the API.

## Events

| Event                        | When                                                                        |
| ---------------------------- | --------------------------------------------------------------------------- |
| `appointment.created`        | A new appointment was booked                                                |
| `appointment.updated`        | Time, staff, service, client or notes changed                               |
| `appointment.status_changed` | Status changed, for example to confirmed or arrived                         |
| `appointment.canceled`       | The appointment was cancelled                                               |
| `client.created`             | A new client was added                                                      |
| `client.updated`             | A client's details changed, or the client was deleted                       |
| `sale.completed`             | A receipt was paid (the object is a [receipt](receipts-and-e-invoicing.md)) |
| `sale.refunded`              | A refund receipt was made                                                   |

Changes are picked up every minute. Sale events arrive 1 to 2 minutes after the sale, or at once when the location [waits for official numbers at checkout](receipts-and-e-invoicing.md). An open receipt is sent once it is paid. Sale events start from the moment the first sale webhook is created; older receipts are not sent (use `GET /receipts` for those).

`sale.completed` can be sent more than once for the same receipt: when a part-paid receipt (a deposit) is paid later, and when the business presses **Send again**. Each time is a new event with its own id, so check the receipt's `id` and `status` before you issue an official document twice.

## Create a webhook

The key needs `webhooks:manage`, plus `appointments:read`, `clients:read` and/or `sales:read` for the events you choose.

```bash
curl https://my.simplespa.com/api/v2/webhooks \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com/simplespa/webhook", "events": ["appointment.created", "appointment.canceled"] }'
```

The answer contains a `secret` (`whsec_...`). It is shown **once**; keep it safe. Use `POST /webhooks/{id}/test` to send a test `ping` event.

The URL must use HTTPS on the standard port and point to a public address. At most 10 active webhooks per business. Webhooks stop when their key is revoked.

## What we send

An HTTPS `POST` with a JSON body:

```json
{
  "id": "evt_3Kd8Pq2Lm7Xv9Rt1",
  "object": "event",
  "type": "appointment.canceled",
  "created_at": "2026-12-20T15:04:05Z",
  "api_version": "2026-12-20",
  "data": { "object": { "object": "appointment", "id": "apt_...", "status": "canceled" } }
}
```

Headers: `SimpleSpa-Event-Id` and `SimpleSpa-Signature: t=<unix time>,v1=<signature>`.

## Check the signature

The signature is HMAC-SHA256 of `<t>.<raw body>` with your secret, in hex. Always check it, and refuse events older than 5 minutes.

{% tabs %}
{% tab title="PHP" %}
```php
$secret = getenv('SIMPLESPA_WEBHOOK_SECRET');
$body = file_get_contents('php://input');
$header = isset($_SERVER['HTTP_SIMPLESPA_SIGNATURE']) ? $_SERVER['HTTP_SIMPLESPA_SIGNATURE'] : '';
if (!preg_match('/^t=(\d+),v1=([0-9a-f]{64})$/', $header, $m)
    || abs(time() - (int)$m[1]) > 300
    || !hash_equals(hash_hmac('sha256', $m[1] . '.' . $body, $secret), $m[2])) {
    http_response_code(400);
    exit;
}
$event = json_decode($body, true);
// Skip $event['id'] if you have already handled it, then do your work.
http_response_code(200);
```
{% endtab %}

{% tab title="Node.js" %}
```javascript
const crypto = require('crypto');
// Use the raw request body (for Express: express.raw({ type: 'application/json' })).
function verify(rawBody, header, secret) {
  const m = /^t=(\d+),v1=([0-9a-f]{64})$/.exec(header || '');
  if (!m || Math.abs(Date.now() / 1000 - Number(m[1])) > 300) return false;
  const expected = crypto.createHmac('sha256', secret).update(m[1] + '.' + rawBody).digest('hex');
  return crypto.timingSafeEqual(Buffer.from(expected), Buffer.from(m[2]));
}
```
{% endtab %}
{% endtabs %}

## Answer quickly

Answer with any `2xx` within 10 seconds, then do slow work afterwards. Redirects are not followed.

If delivery fails we retry after 1 minute, 5 minutes, 30 minutes, 2 hours, 6 hours and 12 hours. An event can arrive more than once, so ignore event ids you have already handled. A webhook that fails 50 times in a row is switched off; delete it and create a new one once your server is fixed. When that webhook belongs to a tax app, the business's admins get an email.
