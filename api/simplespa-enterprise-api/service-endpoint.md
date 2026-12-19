---
description: >-
  API endpoint to list the active services at a location with their details.
  Read-only, Enterprise API beta.
icon: code
cover: >-
  https://images.unsplash.com/photo-1594904351111-a072f80b1a71?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw0fHxjb2RlfGVufDB8fHx8MTc0NTk0MDEyNXww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Service Endpoint

> Note: API Beta Access, see [API Terms of Use](integrations/api-terms-of-use.md)

***

## Overview

The Services API allows Enterprise accounts to retrieve a list of active services, including name, duration, price and category (label).

## Endpoint

```
POST https://my.simplespa.com/api/v1/services.php
```

## Authentication

You must include a valid Authorization header using your SimpleSpa API Key:

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

> Replace YOUR\_API\_KEY with your SimpleSpa Enterprise API Key. The key needs read access (read only, or read + write).

## Request Body

All parameters are optional. GET with URL parameters works too.

| Field          | Type    | Description                                                                                 |
| -------------- | ------- | ------------------------------------------------------------------------------------------- |
| page           | integer | Page number to retrieve (default 1)                                                         |
| per\_page      | integer | Results per page (default and max 1000)                                                     |
| category\_id   | string  | Only services in this category: the `label_id` returned below (or the numeric category ID)  |
| location\_only | boolean | Businesses that share services across locations: `true` returns only the API key's location |

## Example CURL Request

```bash
curl -X POST https://my.simplespa.com/api/v1/services.php \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "page": 1,
  "per_page": 100
}'
```

## Example Response

```json
{
  "success": true,
  "services": [
    {
      "service_id": "6abd4e8389bb8961cfd1eac5e3917c51",
      "name": "Deep Tissue Massage",
      "duration_minutes": 60,
      "price": 120.00,
      "special_price": 100.00,
      "label": "Massage",
      "label_id": "b49e9da8e9ea49ad3d1e5a1c5c3a6e2f",
      "notes": "",
      "per_minute": false,
      "requires_resource": false,
      "requires_staff": true,
      "downtime_minutes": 0
    }
  ],
  "page": 1,
  "per_page": 100,
  "total_results": 45
}
```

## Response Fields

| Field              | Description                                            |
| ------------------ | ------------------------------------------------------ |
| service\_id        | Unique 32-character ID of the service                  |
| name               | Service name                                           |
| duration\_minutes  | Service duration in minutes                            |
| price              | Regular price                                          |
| special\_price     | Special (discounted) price, 0 when there is none       |
| label              | Category (label) name                                  |
| label\_id          | ID of the category, usable as `category_id`            |
| notes              | Service notes                                          |
| per\_minute        | Whether the service is priced per minute               |
| requires\_resource | Whether the service needs a resource (room, equipment) |
| requires\_staff    | Whether the service needs a staff member               |
| downtime\_minutes  | Downtime after the service, in minutes                 |
| page               | Current page number                                    |
| per\_page          | Number of results per page                             |
| total\_results     | Total number of matching services                      |

## Notes

* Locations: for a business that shares its services across locations, the list includes every location's services unless `location_only` is `true`. Otherwise only the API key's location is listed.
* Pagination: Default and maximum per\_page is 1000.
* Rate Limiting: 60 requests per minute per key. It is recommended to poll no faster than once per minute.

> ⚠️ IMPORTANT: Never expose your private API key in client-side JavaScript. Always use secure, server-side code to handle sensitive credentials.
