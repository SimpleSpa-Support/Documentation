---
description: 'API v2: search, read, add and update clients.'
---

# Clients

## Overview

Search and filter the clients of a location, read one client, add a client or update one. Reading needs the `clients:read` scope; adding and updating need `clients:write`.

## Endpoints

```
GET   https://my.simplespa.com/api/v2/clients
GET   https://my.simplespa.com/api/v2/clients/{id}
POST  https://my.simplespa.com/api/v2/clients
PATCH https://my.simplespa.com/api/v2/clients/{id}
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters (GET /clients)

All are optional. Dates and times are in the location's time zone.

| Field                                    | Type     | Description                                                                      |
| ---------------------------------------- | -------- | -------------------------------------------------------------------------------- |
| location\_id                             | string   | Required when the key covers more than one location                              |
| search                                   | string   | At least 2 characters. Matches first name, last name, full name, email or mobile |
| email                                    | string   | Exact email                                                                      |
| mobile                                   | string   | Phone number. Matched on the last 10 digits, so formatting does not matter       |
| created\_after / created\_before         | datetime | Client added in this range                                                       |
| last\_visit\_after / last\_visit\_before | datetime | Last visit in this range                                                         |
| birthday\_month                          | integer  | 1 to 12                                                                          |
| birthday\_day                            | integer  | 1 to 31                                                                          |
| no\_future\_visits                       | boolean  | `true`: no upcoming appointment. `false`: has one                                |
| min\_completed\_visits                   | integer  | At least this many completed visits                                              |
| updated\_since                           | datetime | Clients changed since this time, in order of change, including deleted ones      |
| limit                                    | integer  | 1 to 200, default 50                                                             |
| cursor                                   | string   | `next_cursor` from the previous page                                             |

## Example CURL Request

```bash
curl "https://my.simplespa.com/api/v2/clients?birthday_month=12&no_future_visits=true" \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "client",
      "id": "cli_Qm3Kx8Lp2Rt6Vw9Z",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "first_name": "Ann",
      "last_name": "Alpha",
      "email": "ann@example.com",
      "mobile": "(555) 123-4567",
      "birthday": { "year": null, "month": 12, "day": 20 },
      "created_at": "2025-01-01T10:00:00-05:00",
      "first_visit_at": "2025-01-08T11:00:00-05:00",
      "last_visit_at": "2026-02-01T10:00:00-05:00",
      "next_visit_at": null,
      "completed_visits": 3,
      "points": 0,
      "deleted": false
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Response Fields

| Field                                              | Description                                                      |
| -------------------------------------------------- | ---------------------------------------------------------------- |
| id                                                 | Client id (`cli_...`)                                            |
| birthday                                           | Year, month and day; any part can be null                        |
| first\_visit\_at, last\_visit\_at, next\_visit\_at | Visit times, or null                                             |
| completed\_visits                                  | Number of completed visits                                       |
| points                                             | Loyalty points                                                   |
| deleted                                            | `true` for a deleted client (only returned with `updated_since`) |
| updated\_at                                        | Last change, in UTC (when your server supports it)               |

## Add a client (POST /clients)

Send JSON with `first_name` (required), `last_name`, `email`, `mobile`, `birthday` (`{"month": 12, "day": 20, "year": 1990}`, year optional) and `location_id` if needed. An email or a mobile is required.

```bash
curl -X POST https://my.simplespa.com/api/v2/clients \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 6f1c2b9e-0a4d-4c1e-9b51-1d2a3c4e5f60" \
  -d '{"first_name": "Ann", "last_name": "Alpha", "mobile": "555-123-4567"}'
```

If a client with the same email or mobile already exists, you get that client back with HTTP 200 and the header `SimpleSpa-Existing-Client: true` instead of a duplicate. A new client returns HTTP 201.

## Update a client (PATCH /clients/{id})

Send only the fields to change: `first_name`, `last_name`, `email`, `mobile`, `birthday`. Send `null` to clear email or mobile. Returns the updated client.

## Notes

* Writes count toward the 30 writes per minute limit. Send an `Idempotency-Key` so a retry never adds the client twice.
* A typo in a parameter name returns `400 unknown_param` instead of every client.
