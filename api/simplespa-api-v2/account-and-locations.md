---
description: 'API v2: check your key (GET /me) and list the locations it can use.'
---

# Account and locations

## Overview

Use these calls first: `GET /me` tells you what your key may do, and `GET /locations` gives you the `location_id` values the other calls need. Neither needs a scope.

## Endpoints

```
GET https://my.simplespa.com/api/v2/me
GET https://my.simplespa.com/api/v2/locations
GET https://my.simplespa.com/api/v2/locations/{id}
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

These calls take no parameters.

## Example CURL Request

```bash
curl https://my.simplespa.com/api/v2/me \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response: GET /me

```json
{
  "object": "api_key",
  "name": "Website booking",
  "key_hint": "sspa_live_...k9Qz",
  "scopes": ["clients:read", "appointments:read", "appointments:write", "availability:read"],
  "location_ids": ["loc_mvfVgKD4jFx0z8V0"],
  "all_locations": false,
  "created_at": "2026-12-20T14:02:11Z",
  "expires_at": null,
  "rate_limit": { "per_minute": 120, "writes_per_minute": 30 }
}
```

## Example Response: GET /locations

```json
{
  "object": "list",
  "data": [
    { "object": "location", "id": "loc_mvfVgKD4jFx0z8V0", "name": "Main St", "timezone": "America/New_York" }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Response Fields

| Field          | Description                                                    |
| -------------- | -------------------------------------------------------------- |
| name           | The name given to the key in Settings > API                    |
| key\_hint      | Start and end of the key, to tell keys apart                   |
| scopes         | Permissions of the key                                         |
| location\_ids  | Locations the key may use                                      |
| all\_locations | `true` when the key may use every location, including new ones |
| expires\_at    | When the key stops working, or null                            |
| timezone       | The location's time zone. All times for it use this zone       |

## Notes

* If `location_ids` has more than one entry, add `location_id` to every other call.
* A key that has expired or been revoked gets `401 invalid_key`.
