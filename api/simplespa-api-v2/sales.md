---
description: 'API v2: list sold items (receipt lines) for a date range.'
---

# Sales

## Overview

List what was sold at a location in a date range: one entry per receipt line, for example a service, a product, a package, a gift card or a shipping charge. Needs the `sales:read` scope. Read only. This replaces v1's `transactions.php`, and the same list is also served at `GET /transactions`.

## Endpoints

```
GET https://my.simplespa.com/api/v2/sales
GET https://my.simplespa.com/api/v2/transactions
```

Both return exactly the same thing. Use whichever name you prefer.

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters

| Field        | Type    | Required | Description                                                |
| ------------ | ------- | -------- | ---------------------------------------------------------- |
| start\_date  | date    | Yes      | First day, `YYYY-MM-DD`, in the location's time zone       |
| end\_date    | date    | Yes      | Last day (included). The range can be at most 366 days     |
| location\_id | string  | No       | Required when the key covers more than one location        |
| client\_id   | string  | No       | Only this client's purchases                               |
| type         | string  | No       | `service`, `product`, `package`, `gift_card` or `shipping` |
| limit        | integer | No       | 1 to 200, default 50                                       |
| cursor       | string  | No       | `next_cursor` from the previous page                       |

## Example CURL Request

```bash
curl "https://my.simplespa.com/api/v2/sales?start_date=2026-12-01&end_date=2026-12-31" \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "sale",
      "id": "sal_2Kd8Fq0Lm4Np6Rs8",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "receipt_number": "R-1001",
      "occurred_at": "2026-12-01T10:00:00-05:00",
      "type": "service",
      "description": "Deep Tissue",
      "item": { "object": "service", "id": "svc_Bc4Df6Gh8Jk0Lm2N" },
      "quantity": 1,
      "amount": { "amount": "100.00", "cents": 10000 },
      "discount": { "amount": "10.00", "cents": 1000 },
      "tax": { "amount": "0.00", "cents": 0 },
      "client": { "id": "cli_Qm3Kx8Lp2Rt6Vw9Z", "name": "Ann Alpha" },
      "walk_in": false,
      "sold_by": "Kim Staff"
    }
  ],
  "has_more": true,
  "next_cursor": "eyJpZCI6MSwiZiI6ImFiYzEyMyJ9"
}
```

## Response Fields

| Field           | Description                                                          |
| --------------- | -------------------------------------------------------------------- |
| id              | Sale line id (`sal_...`)                                             |
| receipt\_number | The receipt number shown in SimpleSpa. Lines of one receipt share it |
| occurred\_at    | When it was sold, in the location's time zone                        |
| type            | `service`, `product`, `package`, `gift_card` or `shipping`           |
| description     | Name of what was sold                                                |
| item            | The service or product sold (id), or null                            |
| quantity        | Quantity                                                             |
| amount          | Line amount                                                          |
| discount        | Discount on the line                                                 |
| tax             | Tax on the line                                                      |
| client          | Client id and name, or null for walk-ins                             |
| walk\_in        | `true` for a walk-in sale                                            |
| sold\_by        | Name of the staff user who rang it up, or null                       |

## Notes

* Staff email addresses are never returned.
* Payments you record through the API ([Payments](payments.md)) show here too, as service lines.
* For daily totals, request yesterday's date for both `start_date` and `end_date` and add up `amount`.
