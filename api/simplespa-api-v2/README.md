---
description: >-
  Secure REST API for clients, appointments, booking, sales, products, gift
  cards and webhooks.
icon: code
---

# SimpleSpa API v2

API v2 lets your website, app or tools read and update your SimpleSpa data and book appointments, with keys you control. It is a paid add-on for businesses on the Enterprise plan.

{% hint style="info" %}
[SimpleSpa API v1](../simplespa-enterprise-api/) (formerly the Enterprise API) keeps working for existing v1 customers. New integrations should use v2.
{% endhint %}

## What you can do

| Area                                              | Endpoints                                                                              |
| ------------------------------------------------- | -------------------------------------------------------------------------------------- |
| [Account and locations](account-and-locations.md) | `GET /me`, `GET /locations`, `GET /locations/{id}`                                     |
| [Clients](clients.md)                             | `GET /clients`, `GET /clients/{id}`, `POST /clients`, `PATCH /clients/{id}`            |
| [Appointments](appointments.md)                   | `GET /appointments`, `GET /appointments/{id}`                                          |
| [Booking](booking-appointments.md)                | `GET /availability`, `POST /appointments`, `POST /appointments/{id}/cancel`            |
| [Services](services.md)                           | `GET /services`, `GET /services/{id}`                                                  |
| [Staff](staff.md)                                 | `GET /staff`, `GET /staff/{id}`                                                        |
| [Products](products.md)                           | `GET /products`, `GET /products/{id}`                                                  |
| [Sales](sales.md)                                 | `GET /sales`                                                                           |
| [Gift cards](gift-cards.md)                       | `GET /gift_cards`, `GET /gift_cards/{id}`                                              |
| [Webhooks](webhooks.md)                           | `GET /webhooks`, `POST /webhooks`, `DELETE /webhooks/{id}`, `POST /webhooks/{id}/test` |

Base URL: `https://my.simplespa.com/api/v2`. The full reference is generated from the OpenAPI file at `https://my.simplespa.com/api/v2/openapi.yaml`.

### From v1 to v2

| v1                            | v2                                                                  |
| ----------------------------- | ------------------------------------------------------------------- |
| appointments.php              | `GET /appointments`                                                 |
| clients.php                   | `GET /clients`                                                      |
| services.php                  | `GET /services`                                                     |
| staff.php                     | `GET /staff`                                                        |
| products.php                  | `GET /products`                                                     |
| transactions.php              | `GET /sales`                                                        |
| giftcards.php                 | `GET /gift_cards`                                                   |
| write/appointments-status.php | `POST /appointments/{id}/cancel` (other status changes are planned) |
| write/product.php             | Not in v2 yet                                                       |

See [Moving from v1](moving-from-v1.md) for the details.

## Pricing

US$49 a month for your first location, plus US$10 a month for each extra location (or US$490 + US$100 a year if your SimpleSpa plan is billed yearly). The add-on is added to your SimpleSpa bill and prorated. Cancel any time in **Settings > API**.

## 1. Subscribe and get a key

1. Your business must be on the Enterprise plan. Upgrade in **Settings > Billing** if needed.
2. As an Admin, open **Settings > API** and click **Subscribe**.
3. Create a key. Pick only the permissions (scopes) and locations the key needs, and an expiry date if you like.
4. Copy the key. It is shown **once**. SimpleSpa stores only a fingerprint of it, so nobody can show it again. If you lose it, revoke it and create a new one.

If the subscription ends or a payment fails for good, your keys are paused (calls get `403 api_not_enabled`) but not deleted. Subscribing again makes them work again.

| Scope                | Allows                             |
| -------------------- | ---------------------------------- |
| `clients:read`       | Read clients                       |
| `clients:write`      | Add and edit clients               |
| `appointments:read`  | Read appointments                  |
| `appointments:write` | Book and cancel appointments       |
| `availability:read`  | Read open times                    |
| `services:read`      | Read services                      |
| `staff:read`         | Read staff (never email or phone)  |
| `products:read`      | Read products and stock            |
| `sales:read`         | Read sales                         |
| `giftcards:read`     | Read gift cards (codes are masked) |
| `webhooks:manage`    | Create and delete webhooks         |

A business can have up to 10 keys. Revoke a key any time in **Settings > API**; it stops working at once.

## 2. Make a call

```bash
curl https://my.simplespa.com/api/v2/clients?search=ann \
  -H "Authorization: Bearer sspa_live_..."
```

* Always send the key in the `Authorization` header. A key in the URL is refused, and you should revoke it because it may have been logged.
* Only HTTPS works.
* If the key covers more than one location, add `location_id` (from `GET /locations`).

## Ids and times

* Ids are random strings with a prefix: `loc_`, `cli_`, `apt_`, `svc_`, `stf_`, `cat_`, `prd_`, `pct_`, `sal_`, `gft_`, `whk_`. They are different from v1 ids.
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

Give the `request_id` to SimpleSpa support and we can find the request. Common codes: `401 missing_key` or `invalid_key`, `403 insufficient_scope`, `403 location_not_allowed`, `403 api_not_enabled`, `404 not_found`, `409` (booking conflicts), `422 idempotency_key_reused`, `429 rate_limited`.

## Limits

120 requests per minute per key, of which up to 30 can be writes. Each answer has `X-RateLimit-Limit`, `X-RateLimit-Remaining` and `X-RateLimit-Reset`. Over the limit you get `429` and a `Retry-After` header in seconds. Too many requests with wrong keys from one address are blocked for a few minutes (`429 too_many_failed_attempts`).

## Paging

Lists return up to `limit` items (default 50, at most 200), with `has_more` and `next_cursor`. To get the next page, repeat the same request with `cursor=<next_cursor>`.

## Keeping a copy in sync

Add `updated_since=<time of your last sync>` to `GET /clients` or `GET /appointments`. Results come in order of change and include deleted clients (`"deleted": true`). Or use [webhooks](webhooks.md) to be told about changes.

## Retrying writes safely

Send an `Idempotency-Key` header (any unique value, such as a UUID) with writes. If the network fails, send the same request again with the same key: you get the first answer back and nothing happens twice. It is **required** when booking.
