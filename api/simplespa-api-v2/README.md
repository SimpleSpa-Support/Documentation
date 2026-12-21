---
description: >-
  Secure REST API for clients, appointments, booking, payments, sales, products,
  gift cards and webhooks.
icon: code
---

# SimpleSpa API v2

API v2 lets your website, app or tools read and update your SimpleSpa data, book appointments and record payments you take elsewhere, with keys you control. It is a paid add-on for businesses on the Enterprise plan.

{% hint style="info" %}
SimpleSpa API v1 (formerly the Enterprise API) keeps working for existing v1 customers. New integrations should use v2. v1 keys do not work with v2: see [Moving from v1](moving-from-v1.md).
{% endhint %}

{% hint style="success" %}
**Two free ways in:**

* [**Test keys**](test-keys.md) let you build and try an integration on any SimpleSpa account, including free trials, with no add-on. Reads return your real data; bookings, payments and other changes are checked but never saved.
* [**Partner apps**](partner-apps-oauth.md) let a developer build one app that many SimpleSpa businesses connect to with a click (OAuth). Connecting an approved app is free on any paid SimpleSpa plan.
{% endhint %}

## What you can do

| Area                  | Endpoints                                                                              |
| --------------------- | -------------------------------------------------------------------------------------- |
| Account and locations | `GET /me`, `GET /locations`, `GET /locations/{id}`                                     |
| Clients               | `GET /clients`, `GET /clients/{id}`, `POST /clients`, `PATCH /clients/{id}`            |
| Appointments          | `GET /appointments`, `GET /appointments/{id}`, `POST /appointments/{id}/status`        |
| Booking               | `GET /availability`, `POST /appointments`, `POST /appointments/{id}/cancel`            |
| Payments              | `GET /appointments/{id}/payments`, `POST /appointments/{id}/payments`                  |
| Services              | `GET /services`, `GET /services/{id}`                                                  |
| Staff                 | `GET /staff`, `GET /staff/{id}`                                                        |
| Products              | `GET /products`, `GET /products/{id}`, `POST /products/{id}/stock`                     |
| Sales                 | `GET /sales` (also at `GET /transactions`)                                             |
| Gift cards            | `GET /gift_cards`, `GET /gift_cards/{id}`                                              |
| Webhooks              | `GET /webhooks`, `POST /webhooks`, `DELETE /webhooks/{id}`, `POST /webhooks/{id}/test` |
| Partner apps          | `POST /oauth/token`, `POST /oauth/revoke`                                              |

Base URL: `https://my.simplespa.com/api/v2`. The full reference is generated from the OpenAPI file at `https://my.simplespa.com/api/v2/openapi.yaml`.

### From v1 to v2

Every v1 call has a v2 equivalent.

| v1                            | v2                                    |
| ----------------------------- | ------------------------------------- |
| appointments.php              | `GET /appointments`                   |
| clients.php                   | `GET /clients`                        |
| services.php                  | `GET /services`                       |
| staff.php                     | `GET /staff` (now with working hours) |
| products.php                  | `GET /products`                       |
| transactions.php              | `GET /transactions` or `GET /sales`   |
| giftcards.php                 | `GET /gift_cards`                     |
| write/appointments-status.php | `POST /appointments/{id}/status`      |
| write/product.php             | `POST /products/{id}/stock`           |

See [Moving from v1](moving-from-v1.md) for the details.

## Pricing

US$49 a month for your first location, plus US$10 a month for each extra location (or US$490 + US$100 a year if your SimpleSpa plan is billed yearly). The add-on is added to your SimpleSpa bill and prorated. Cancel any time in **Settings > API**.

Test keys are free on every plan, and connecting an approved partner app is free on any paid SimpleSpa plan. Neither needs the add-on.

## 1. Subscribe and get a key

{% hint style="info" %}
Just exploring? In **Settings > API**, choose **Test key** instead. You don't need to subscribe. See [Test keys](test-keys.md).
{% endhint %}

1. Your business must be on the Enterprise plan. Upgrade in **Settings > Billing** if needed.
2. As an Admin, open **Settings > API** and click **Subscribe**.
3. Create a key. Pick only the permissions (scopes) and locations the key needs, and an expiry date if you like. You can also limit the key to your server's IP addresses (recommended). You are asked for your SimpleSpa password before the key is made.
4. Copy the key. It is shown **once**. SimpleSpa stores only a fingerprint of it, so nobody can show it again. If you lose it, revoke it and create a new one.

If the subscription ends or a payment fails for good, your keys are paused (calls get `403 api_not_enabled`) but not deleted. Subscribing again makes them work again.

| Scope                | Allows                                                     |
| -------------------- | ---------------------------------------------------------- |
| `clients:read`       | Read clients                                               |
| `clients:write`      | Add and edit clients                                       |
| `appointments:read`  | Read appointments and their payments                       |
| `appointments:write` | Book new appointments, cancel them and change their status |
| `availability:read`  | Read open times                                            |
| `services:read`      | Read services                                              |
| `staff:read`         | Read staff and working hours (never email or phone)        |
| `products:read`      | Read products and stock                                    |
| `products:write`     | Change product stock                                       |
| `payments:write`     | Record payments taken outside SimpleSpa                    |
| `sales:read`         | Read sales                                                 |
| `giftcards:read`     | Read gift cards (codes are masked)                         |
| `webhooks:manage`    | Create and delete webhooks                                 |

A business can have up to 10 live keys and 5 test keys. Revoke a key any time in **Settings > API**; it stops working at once. The key list shows when and from which IP address each key was last used.

## 2. Make a call

```bash
curl https://my.simplespa.com/api/v2/clients?search=ann \
  -H "Authorization: Bearer sspa_live_..."
```

* Always send the key in the `Authorization` header. A key in the URL is refused, and you should revoke it because it may have been logged.
* Only HTTPS works.
* Call the API from your server, not from a web browser (see Security).
* If the key covers more than one location, add `location_id` (from `GET /locations`).
* Test keys start with `sspa_test_` and work the same way. Their answers include `"livemode": false`.

## Ids and times

* Ids are random strings with a prefix: `loc_`, `cli_`, `apt_`, `svc_`, `stf_`, `cat_`, `prd_`, `pct_`, `sal_`, `gft_`, `pay_`, `whk_`. They are different from v1 ids.
* Times are ISO 8601 in the location's time zone with its offset, for example `2026-12-28T10:00:00-05:00`.
* Prices come as `{"amount": "120.00", "cents": 12000}`.

## Strict input

Unknown parameters, repeated parameters and wrong types are refused with `400`. A typo such as `?serch=ann` tells you so, instead of quietly returning every client.

## Errors

Every error has the same shape:

```json
{
  "error": { "code": "invalid_param", "message": "Invalid value for \"limit\": at most 200.", "param": "limit" },
  "request_id": "req_8Hk2mPq4Rs6Tv8Wx"
}
```

Give the `request_id` to SimpleSpa support and we can find the request. Common codes: `401 missing_key` or `invalid_key`, `403 insufficient_scope`, `403 location_not_allowed`, `403 api_not_enabled`, `403 ip_not_allowed`, `403 browser_not_allowed`, `404 not_found`, `409` (booking and payment conflicts), `422 idempotency_key_reused`, `429 rate_limited`, `429 daily_limit_reached`.

## Limits

120 requests per minute per key, of which up to 30 can be writes. All keys of one business together can make up to 300 requests per minute, of which up to 60 writes, so several keys do not multiply the limit. Each answer has `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`. Over the limit you get `429` and a `Retry-After` header in seconds. Too many requests with wrong keys from one address are blocked for a few minutes (`429 too_many_failed_attempts`). Test keys have lower limits: see [Test keys](test-keys.md).

There are also daily limits, to protect your data if a key is ever stolen:

| Limit                                                                 | Per day                             |
| --------------------------------------------------------------------- | ----------------------------------- |
| Rows returned by lists of clients, appointments, sales and gift cards | 25,000 per key, 50,000 per business |
| Payments recorded                                                     | 500 per business                    |

Over a daily limit you get `429 daily_limit_reached` with `Retry-After`, and your Admins get an email. If you need more for a one-off import, contact SimpleSpa support.

## Security

API v2 is built to keep your clients' data safe, even if something goes wrong.

* **Server to server only.** Calls from a web browser are refused (`403 browser_not_allowed`), so a key never works if it is put in a website's JavaScript. Call the API from your own server and keep the key there.
* **IP allowlist.** When you create a key you can list up to 10 IP addresses or ranges it may be used from. Calls from anywhere else get `403 ip_not_allowed`.
* **Email alerts.** Your Admins get an email when a key is created or revoked, when a key is used from a new IP address, when a call is refused by the IP allowlist, when a daily limit is reached, and when a webhook is added.
* **Password to create keys.** Creating a key asks for the Admin's SimpleSpa password, so someone who finds an open session cannot make a key. Too many wrong passwords block key creation for an hour.
* **Least access.** Each key has only the scopes and locations you pick, can expire, and is stored only as a fingerprint. Gift card codes are masked, and staff email and phone numbers are never returned.
* **Logs.** Every call is logged with its `request_id` and kept for one year.

If you think a key has leaked, revoke it in **Settings > API** at once and create a new one.

## Paging

Lists return up to `limit` items (default 50, at most 200), with `has_more` and `next_cursor`. To get the next page, repeat the same request with `cursor=<next_cursor>`.

## Keeping a copy in sync

Add `updated_since=<time of your last sync>` to `GET /clients` or `GET /appointments`. Results come in order of change and include deleted clients (`"deleted": true`). Or use webhooks to be told about changes.

## Retrying writes safely

Send an `Idempotency-Key` header (any unique value, such as a UUID) with writes. If the network fails, send the same request again with the same key: you get the first answer back and nothing happens twice. It is **required** when booking and when recording a payment.
