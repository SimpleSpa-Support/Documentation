---
description: 'API v2: list services with prices and durations.'
---

# Services

## Overview

List the active services of a location, or read one. Needs the `services:read` scope. Use the service `id` to find open times and book.

## Endpoints

```
GET https://my.simplespa.com/api/v2/services
GET https://my.simplespa.com/api/v2/services/{id}
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters (GET /services)

| Field        | Type    | Description                                         |
| ------------ | ------- | --------------------------------------------------- |
| location\_id | string  | Required when the key covers more than one location |
| category\_id | string  | Only this category (`cat_...`)                      |
| limit        | integer | 1 to 200, default 50                                |
| cursor       | string  | `next_cursor` from the previous page                |

## Example CURL Request

```bash
curl https://my.simplespa.com/api/v2/services \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "service",
      "id": "svc_Bc4Df6Gh8Jk0Lm2N",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "name": "Deep Tissue",
      "category": { "id": "cat_Tq2Wv4Xy6Za8Bc0D", "name": "Massage" },
      "description": "Firm pressure massage.",
      "duration_minutes": 60,
      "price": { "amount": "120.00", "cents": 12000 },
      "special_price": null,
      "per_minute": false,
      "requires_staff": true,
      "requires_resource": false,
      "downtime_minutes": 0
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Response Fields

| Field              | Description                         |
| ------------------ | ----------------------------------- |
| category           | Category id and name, or null       |
| duration\_minutes  | Length of the service               |
| price              | Regular price                       |
| special\_price     | Discounted price, or null           |
| per\_minute        | `true` when the price is per minute |
| requires\_staff    | A staff member is needed            |
| requires\_resource | A room or resource is needed        |
| downtime\_minutes  | Clean-up time after the service     |
