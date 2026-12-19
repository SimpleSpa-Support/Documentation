---
description: >-
  API endpoint to list transactions for a date range, paginated. Read-only,
  Enterprise API beta.
icon: code
cover: >-
  https://images.unsplash.com/photo-1584949091598-c31daaaa4aa9?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw5fHxjb2RlfGVufDB8fHx8MTc0NTk0MDEyNXww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Transaction Endpoint

> Note: API Beta Access, see [API Terms of Use](integrations/api-terms-of-use.md)

***

## Overview

The Transactions API allows Enterprise accounts to retrieve a paginated list of their transactions for a selected time period, including the receipt number, date/time, client, item name, price, tax, discount, qty, type (e.g., Service, Product), and user.

## Endpoint

```http
POST https://my.simplespa.com/api/v1/transactions.php
```

## Authentication

You must include a valid Authorization header using your SimpleSpa API Key:

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

> Replace YOUR\_API\_KEY with your SimpleSpa Enterprise API Key. The key needs read access (read only, or read + write).

## Request Body

| Field      | Type    | Required | Description                                                                    |
| ---------- | ------- | -------- | ------------------------------------------------------------------------------ |
| start      | string  | Yes      | Start date in YYYY-MM-DD format                                                |
| end        | string  | Yes      | End date in YYYY-MM-DD format                                                  |
| client\_id | string  | No       | Client ID from the Client Endpoint (or the numeric ID from the client profile) |
| page       | integer | No       | Page number (default: 1)                                                       |
| per\_page  | integer | No       | Results per page (default 100, max 1000)                                       |

## Example Request

```bash
curl -X POST https://my.simplespa.com/api/v1/transactions.php \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "start": "2025-06-01",
  "end": "2025-06-30",
  "page": 1,
  "per_page": 10
}'
```

## Example Response

```json
{
  "success": true,
  "start": "2025-06-01",
  "end": "2025-06-30",
  "page": 1,
  "per_page": 10,
  "total_results": 2,
  "transactions": [
    {
      "receipt_id": "R-9582",
      "timestamp": "2025-06-05 14:22:11",
      "client": "John Doe",
      "description": "Swedish Massage",
      "amount": 85.00,
      "tax": 6.80,
      "discount": 10.00,
      "qty": 1,
      "type": "Service",
      "user": "Front Desk"
    },
    {
      "receipt_id": "R-9583",
      "timestamp": "2025-06-05 14:34:08",
      "client": "WALKIN",
      "description": "Lavender Body Oil",
      "amount": 24.00,
      "tax": 1.92,
      "discount": 0.00,
      "qty": 1,
      "type": "Product",
      "user": "Front Desk"
    }
  ]
}
```

`type` is one of Service, Product, Package, Gift Certificate or Shipping. `user` is the staff user's name (or email when no name is set).

## Notes

* Important: For a polling-based setup, all new records are fetched together, which could lead to duplicates unless you filter them appropriately.
* Date range: keep each start/end window to 92 days or less and page through longer periods.
* Pagination: Default per\_page is 100. Maximum allowed is 1000 per page.
* Rate Limiting: 60 requests per minute per key. It is recommended to poll no faster than once per minute.

> ⚠️ IMPORTANT: Never expose your private API key in client-side JavaScript. Always use secure, server-side code to handle sensitive credentials.
