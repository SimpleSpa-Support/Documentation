---
description: 'API v2: list staff members (names only, no contact details).'
---

# Staff

## Overview

List the active staff of a location, or read one staff member. Needs the `staff:read` scope. Staff email addresses and phone numbers are never returned.

## Endpoints

```
GET https://my.simplespa.com/api/v2/staff
GET https://my.simplespa.com/api/v2/staff/{id}
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters (GET /staff)

| Field        | Type    | Description                                         |
| ------------ | ------- | --------------------------------------------------- |
| location\_id | string  | Required when the key covers more than one location |
| limit        | integer | 1 to 200, default 50                                |
| cursor       | string  | `next_cursor` from the previous page                |

## Example CURL Request

```bash
curl https://my.simplespa.com/api/v2/staff \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "staff",
      "id": "stf_Pq3Rs5Tu7Vw9Xy1Z",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "first_name": "Jane",
      "last_name": "Doe",
      "display_name": "Jane D."
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Notes

* `display_name` (first name and last initial) is what clients see on the booking page. Use it on public websites.
