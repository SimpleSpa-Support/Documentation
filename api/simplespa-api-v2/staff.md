---
description: 'API v2: list staff members and their working hours (no contact details).'
---

# Staff

## Overview

List the active staff of a location with their regular working hours, or read one staff member. Needs the `staff:read` scope. Staff email addresses and phone numbers are never returned.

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
      "display_name": "Jane D.",
      "working_hours": [
        { "day": "monday", "start": "09:00", "end": "17:00" },
        { "day": "wednesday", "start": "09:00", "end": "12:00" },
        { "day": "wednesday", "start": "13:00", "end": "18:00" }
      ]
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Notes

* `display_name` (first name and last initial) is what clients see on the booking page. Use it on public websites.
* `working_hours` is the staff member's regular week. A day can have more than one range (for example a lunch break). Days off are left out, and the list is empty when no hours are set. Time off and one-off changes are not included: for bookable times, use [`GET /availability`](booking-appointments.md).
