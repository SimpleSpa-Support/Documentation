---
description: >-
  API endpoint to list active staff at a location with names and contact
  details. Read-only, Enterprise API beta.
icon: code
cover: >-
  https://images.unsplash.com/photo-1515879218367-8466d910aaa4?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw4fHxjb2RlfGVufDB8fHx8MTc0NTk0MDEyNXww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Staff Endpoint

> Note: API Beta Access, see [API Terms of Use](integrations/api-terms-of-use.md)

***

## Overview

The Staff API allows Enterprise accounts to retrieve the active staff at their location, with contact details and regular working hours.

## Endpoint

```http
POST https://my.simplespa.com/api/v1/staff.php
```

## Authentication

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

> Replace YOUR\_API\_KEY with your SimpleSpa Enterprise API Key. The key needs read access (read only, or read + write).

## Request Body

All parameters are optional. GET with URL parameters works too.

| Field     | Type    | Description                             |
| --------- | ------- | --------------------------------------- |
| page      | integer | Page number to retrieve (default 1)     |
| per\_page | integer | Results per page (default and max 1000) |

## Example CURL Request

```bash
curl -X POST https://my.simplespa.com/api/v1/staff.php \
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
  "staff": [
    {
      "staff_id": "3763f86bdd596294305d7629ae16b93c",
      "firstname": "Jane",
      "lastname": "Doe",
      "email": "jane@example.com",
      "phone": "+15551234567",
      "hours": [
        { "day": "0", "startTime": "09:00", "endTime": "17:00" },
        { "day": "2", "startTime": "10:00", "endTime": "18:00" }
      ]
    }
  ],
  "page": 1,
  "per_page": 100
}
```

## Response Fields

| Field     | Description                                                                          |
| --------- | ------------------------------------------------------------------------------------ |
| staff\_id | Unique 32-character ID of the staff member (use it as `staff_id` in other endpoints) |
| firstname | First name                                                                           |
| lastname  | Last name                                                                            |
| email     | Email address                                                                        |
| phone     | Phone number                                                                         |
| hours     | Regular weekly hours: `day` (0 = Monday … 6 = Sunday), `startTime`, `endTime`        |
| page      | Current page number                                                                  |
| per\_page | Number of results per page                                                           |

## Notes

* Only active staff are returned.
* Working hours: days without hours are left out.
* Pagination: Default and maximum per\_page is 1000.
* Rate Limiting: 60 requests per minute per key.

> ⚠️ IMPORTANT: Never expose your private API key in client-side JavaScript. Always use secure, server-side code to handle sensitive credentials.
