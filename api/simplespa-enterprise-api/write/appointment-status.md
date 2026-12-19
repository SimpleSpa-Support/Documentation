---
description: >-
  API endpoint for approved Enterprise accounts to change the status of an
  existing appointment by its ID.
icon: gear-code
---

# Update Appointment Status

> Note: API Beta Access, see [API Terms of Use](../integrations/api-terms-of-use.md)

***

### Overview

The Appointment Status Update API allows approved Enterprise accounts to update the status of an existing appointment using the appointment **ID**.

This endpoint is designed for integrations that need to:

* Confirm appointments
* Cancel appointments
* Sync appointment status updates from external systems
* Automate workflows triggered by appointment changes

### Endpoint

```http
POST https://my.simplespa.com/api/v1/write/appointments-status.php
```

### Authentication

You must include a valid Authorization header using your SimpleSpa API Key:

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

> Replace YOUR\_API\_KEY with your SimpleSpa Enterprise API Key.\
> The key needs write access (write only, or read + write).

### Request Body

| Parameter       | Type    | Required | Description                                                                                    |
| --------------- | ------- | -------- | ---------------------------------------------------------------------------------------------- |
| appointment\_id | string  | Required | The appointment ID from the Appointment Endpoint (or the numeric ID).                          |
| status          | integer | Required | The new status code. Allowed: 5, 7, 10, 12, 15, 17, 20, 22, 25, 30, 40 (see table below).      |
| reason          | string  | Optional | Your own note for this change. It is returned in the response for your records but not stored. |

### Example Request

```bash
curl -X POST https://my.simplespa.com/api/v1/write/appointments-status.php \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "appointment_id": "e3b0c44298fc1c149afbf4c8996fb924",
  "status": 20,
  "reason": "client_confirmed_via_external_system"
}'
```

### Example Response

```json
{
  "success": true,
  "appointment_id": "e3b0c44298fc1c149afbf4c8996fb924",
  "appointment_id_raw": 12345,
  "old_status": 10,
  "new_status": 20,
  "reason": "client_confirmed_via_external_system"
}
```

**Example — Cancel Appointment**

```bash
curl -X POST https://my.simplespa.com/api/v1/write/appointments-status.php \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "appointment_id": "e3b0c44298fc1c149afbf4c8996fb924",
    "status": 15,
    "reason": "cancelled_by_client"
  }'
```

### Status Codes

| Code | Description        | What else happens                                     |
| ---- | ------------------ | ----------------------------------------------------- |
| 5    | Rebooked           |                                                       |
| 7    | Request            |                                                       |
| 10   | Online             |                                                       |
| 12   | Payment Due        |                                                       |
| 15   | Canceled           | Frees the booked resource and **notifies the client** |
| 17   | No-Show            |                                                       |
| 20   | Confirmed          | **Notifies the client**                               |
| 22   | Confirmed (No SMS) | No confirmation text is sent                          |
| 25   | Arrived            |                                                       |
| 30   | Paid               |                                                       |
| 40   | Completed          |                                                       |

Status 0 (New) cannot be set through the API. Any other number is refused with HTTP 400.

### Errors

| HTTP | Error                                                                                              |
| ---- | -------------------------------------------------------------------------------------------------- |
| 400  | `appointment_id is required.` / `status must be one of: 5, 7, 10, 12, 15, 17, 20, 22, 25, 30, 40.` |
| 403  | The key does not have write access                                                                 |
| 404  | `Appointment not found for this business/location.`                                                |
| 429  | Rate limit exceeded                                                                                |

### Notes

* This endpoint only updates the status of an existing appointment. It does not create appointments or change times, staff, or services.
* Statuses 15 and 20 send the client a message. Confirm with your user before sending them from an automation, and do not repeat the call: a repeat can queue another message.
* Rate Limiting: 10 write requests per minute per API key. Over the limit you get HTTP 429.

> ⚠️ IMPORTANT: Never expose your private API key in client-side JavaScript, mobile apps, or public code repositories. Always perform API calls from secure, server-side code.
