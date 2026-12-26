---
description: >-
  SimpleSpa API v1 (formerly the Enterprise API): read endpoints for
  appointments, clients, services, products, staff, transactions and gift cards,
  plus write endpoints and integrations.
icon: code
cover: >-
  https://images.unsplash.com/photo-1584949091598-c31daaaa4aa9?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw5fHxjb2RlfGVufDB8fHx8MTc0NjA3OTQwMHww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# SimpleSpa API v1

> Note: API Beta Access, see [API Terms of Use](integrations/api-terms-of-use.md)

{% hint style="info" %}
This is version 1 of the SimpleSpa API, formerly called the SimpleSpa Enterprise API. It keeps working for businesses that already use it. For new integrations, use [SimpleSpa API v2](../simplespa-api-v2/): it adds booking, webhooks, scoped keys and the same data calls (clients, appointments, services, staff, products, sales and gift cards).
{% endhint %}

API v1 gives your own systems and automation tools (Zapier, Make.com, Integrately, your website, AI tools) access to your SimpleSpa data.

## Base URL

```
https://my.simplespa.com/api/v1/
```

| Endpoint                                                     | Method      | Purpose                            |
| ------------------------------------------------------------ | ----------- | ---------------------------------- |
| [appointments.php](appointment-endpoint.md)                  | POST or GET | List appointments for a date range |
| [clients.php](client-endpoint.md)                            | POST or GET | Search and filter clients          |
| [services.php](service-endpoint.md)                          | POST or GET | List active services               |
| [products.php](product-endpoint.md)                          | POST or GET | List products and stock            |
| [staff.php](staff-endpoint.md)                               | POST or GET | List staff and working hours       |
| [transactions.php](transaction-endpoint.md)                  | POST or GET | List sales lines for a date range  |
| [giftcards.php](gift-certificates-gift-cards-endpoint.md)    | POST or GET | List and look up gift cards        |
| [write/appointments-status.php](write/appointment-status.md) | POST        | Change an appointment's status     |
| [write/product.php](write/product-inventory.md)              | POST        | Adjust product stock               |

## API keys

API v1 is closed to new keys. An administrator finds the keys you already have in **Settings > Apps & API**, under **Older API v1 keys**. Each key belongs to one location, and every request only sees that location's data.

Send the key in the `Authorization` header on every request:

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

> ⚠️ IMPORTANT: Never expose your API key in client-side JavaScript, mobile apps or public code repositories. Always call the API from server-side code or from an automation tool.

### Key access

| Access       | Read endpoints | Write endpoints |
| ------------ | -------------- | --------------- |
| Read only    | ✔              | ✘ (403)         |
| Write only   | ✘ (403)        | ✔               |
| Read + write | ✔              | ✔               |

## Requests

* **POST** with a JSON body and `Content-Type: application/json`, or **GET** with URL parameters (read endpoints only).
* Every parameter is a single value: a string, number or boolean. Arrays or objects are refused with HTTP 400.
* Dates use `YYYY-MM-DD` unless a page says otherwise.

## IDs

Records are identified by 32-character IDs such as `e3b0c44298fc1c149afbf4c8996fb924`. Use them exactly as the API returns them. Filters and write endpoints also accept the numeric ID shown in SimpleSpa. These IDs are references, not secrets: access is controlled by your API key. v1 IDs are different from v2 IDs.

## Rate limits

* Read and write calls together: **60 requests per 60 seconds** per key.
* Write endpoints: **10 requests per 60 seconds** per key.

Over the limit you get HTTP **429** with a `Retry-After: 60` header and `"retry_after": 60` in the body. Wait that long before calling again. For polling, once a minute is plenty.

## Errors

Errors return a JSON body with an `error` message:

```json
{ "error": "Invalid or inactive API key" }
```

| HTTP status | Meaning                                                             |
| ----------- | ------------------------------------------------------------------- |
| 400         | A parameter is missing or invalid                                   |
| 401         | Missing `Authorization` header, or the key is invalid or turned off |
| 403         | The key does not have the access this endpoint needs                |
| 404         | The record was not found for your location                          |
| 410         | The URL was retired (see below)                                     |
| 429         | Rate limit exceeded                                                 |
| 500         | Server error. Try again later                                       |

Opening an endpoint in a browser (GET with no `Authorization` header) shows a short help page instead of JSON.

## Retired URLs

The early unversioned URLs, such as `https://my.simplespa.com/api/clients.php` and `https://my.simplespa.com/api/appointments.php`, are retired. They return HTTP 410 with the new address. Use the `/api/v1/` URLs above.
