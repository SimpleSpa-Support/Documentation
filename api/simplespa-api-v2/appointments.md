---
description: >-
  API v2: list and read appointments, and change their status. To book or
  cancel, see Booking.
---

# Appointments

## Overview

List the appointments of a location, filtered by date, client, staff, service or status, read one appointment, or change its status (confirmed, arrived, no-show and so on). Reading needs the `appointments:read` scope; changing the status needs `appointments:write`. To find open times, book or cancel, see [Booking](booking-appointments.md). For payments, see [Payments](payments.md).

## Endpoints

```
GET  https://my.simplespa.com/api/v2/appointments
GET  https://my.simplespa.com/api/v2/appointments/{id}
POST https://my.simplespa.com/api/v2/appointments/{id}/status
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters (GET /appointments)

All are optional. Times are in the location's time zone.

| Field          | Type     | Description                                                 |
| -------------- | -------- | ----------------------------------------------------------- |
| location\_id   | string   | Required when the key covers more than one location         |
| start\_from    | datetime | Starts at or after, e.g. `2026-12-28` or `2026-12-28T09:00` |
| start\_to      | datetime | Starts at or before                                         |
| client\_id     | string   | Only this client                                            |
| staff\_id      | string   | Only this staff member                                      |
| service\_id    | string   | Only this service                                           |
| status         | string   | One status, see the table below                             |
| updated\_since | datetime | Changed since this time, in order of change                 |
| limit          | integer  | 1 to 200, default 50                                        |
| cursor         | string   | `next_cursor` from the previous page                        |

## Example CURL Request

```bash
curl "https://my.simplespa.com/api/v2/appointments?start_from=2026-12-28&start_to=2026-12-28T23:59" \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "appointment",
      "id": "apt_Hs7Lq2Nv5Pw8Ry1T",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "status": "confirmed",
      "status_code": 20,
      "start": "2026-12-28T10:00:00-05:00",
      "end": "2026-12-28T11:00:00-05:00",
      "client": { "id": "cli_Qm3Kx8Lp2Rt6Vw9Z", "first_name": "Ann", "last_name": "Alpha" },
      "service": { "id": "svc_Bc4Df6Gh8Jk0Lm2N", "name": "Deep Tissue" },
      "staff": { "id": "stf_Pq3Rs5Tu7Vw9Xy1Z", "name": "Jane Doe" },
      "notes": null,
      "created_at": "2026-12-20T09:14:00-05:00"
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Changing the status

```bash
curl https://my.simplespa.com/api/v2/appointments/apt_Hs7Lq2Nv5Pw8Ry1T/status \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -d '{ "status": "arrived" }'
```

| Field  | Required | Description                                                                                                                                |
| ------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| status | Yes      | `rebooked`, `requested`, `online`, `payment_due`, `canceled`, `no_show`, `confirmed`, `confirmed_no_sms`, `arrived`, `paid` or `completed` |
| reason | No       | Up to 200 characters, added to the appointment notes                                                                                       |

It works like changing the status in the calendar:

* `confirmed` and `canceled` send the client the usual text message, if the location sends them. `confirmed_no_sms` confirms without a text.
* `canceled` frees the time slot. Paid or completed appointments answer `409 cannot_cancel`.
* `arrived` sends staff the usual "client arrived" notification.
* Sending the status the appointment already has changes nothing.

The answer is the appointment, plus `previous_status`. This replaces v1's [Update Appointment Status](../simplespa-enterprise-api/write/appointment-status.md).

## Statuses

| status             | status\_code |
| ------------------ | ------------ |
| new                | 0            |
| booked             | 1            |
| rebooked           | 5            |
| requested          | 7            |
| online             | 10           |
| payment\_due       | 12           |
| submit\_claim      | 13           |
| canceled           | 15           |
| no\_show           | 17           |
| confirmed          | 20           |
| confirmed\_no\_sms | 22           |
| arrived            | 25           |
| paid               | 30           |
| completed          | 40           |

Any other code comes back as `"status": "other"` with its `status_code`.

## Notes

* `client`, `service` and `staff` are null when the appointment has none.
* `updated_at` (UTC) is included when your server supports change tracking. Use `updated_since` or [Webhooks](webhooks.md) to keep a copy in sync.
