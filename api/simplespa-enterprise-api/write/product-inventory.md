---
description: >-
  API endpoint for Enterprise accounts to adjust product stock levels using the
  same logic as the SimpleSpa back office.
icon: gear-code
---

# Update Product Inventory

> Note: API Beta Access, see [API Terms of Use](../integrations/api-terms-of-use.md)

***

### Overview

The Product Inventory Write API allows Enterprise accounts to **adjust product stock levels** programmatically using the same logic as the SimpleSpa back office UI.

This endpoint is designed for integrations that need to:

* Sync inventory with external POS systems
* Deduct stock when a sale occurs outside SimpleSpa
* Add stock when new inventory is received
* Record inventory adjustments (e.g., damaged, lost, manual corrections)

Each call records an inventory transaction and changes the product’s stock for the API key’s location.

> 🧾 For reading products and their current stock levels, use the [Product Endpoint](../product-endpoint.md).

***

### Endpoint

```http
POST https://my.simplespa.com/api/v1/write/product.php
```

### Authentication

```http
Authorization: Bearer YOUR_API_KEY
Content-Type: application/json
```

> The key needs write access (write only, or read + write).

### Rate Limiting

```
10 write requests per 60 seconds per API key
```

If exceeded, the API returns HTTP 429.

***

### Request Body

| Parameter    | Type    | Required | Description                                                                                        |
| ------------ | ------- | -------- | -------------------------------------------------------------------------------------------------- |
| product\_id  | string  | ✔        | The product ID from the Product Endpoint (or the numeric ID).                                      |
| qty          | integer | ✔        | Quantity change. Positive adds stock, negative removes it. 0 is refused. Stock cannot go below 0.  |
| unit\_price  | number  | Optional | Unit cost for this movement (used for reporting). Default 0. Cannot be negative.                   |
| vendor\_id   | integer | Optional | Existing vendor ID in SimpleSpa.                                                                   |
| vendor\_name | string  | Optional | Vendor name, used when vendor\_id is not sent. Matched or created. Default `Adjustment`.           |
| reason       | string  | Optional | Your note for this adjustment. Returned in the response.                                           |
| source       | string  | Optional | Your label for where the change came from. Returned in the response.                               |
| date         | string  | Optional | Returned in the response for your reconciliation. The transaction is recorded at the current time. |

***

### Example Request – Deduct Stock After External Sale

```bash
curl -X POST https://my.simplespa.com/api/v1/write/product.php \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "product_id": "a4f3e0c0c56d6ab3e9b0b51e77e9b123",
  "qty": -2,
  "unit_price": 15.50,
  "vendor_name": "External POS",
  "reason": "external_pos_sale"
}'
```

### Example Request – Add Stock for New Purchase

```bash
curl -X POST https://my.simplespa.com/api/v1/write/product.php \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "product_id": "1234",
  "qty": 10,
  "unit_price": 8.00,
  "vendor_id": 5,
  "reason": "new_shipment_from_supplier"
}'
```

***

### Example Response

```json
{
  "success": true,
  "transaction_id": 5821,
  "product_id": 1234,
  "qty": 10,
  "unit_price": 8,
  "total_price": 80,
  "new_stock": 15,
  "vendor_id": 5,
  "reason": "new_shipment_from_supplier",
  "source": "api",
  "date": "2025-12-06 10:15:00"
}
```

***

### Error Responses

| HTTP | Error                                                                                                                   |
| ---- | ----------------------------------------------------------------------------------------------------------------------- |
| 400  | `product_id is required.`                                                                                               |
| 400  | `qty is required and must be a non-zero integer (positive to add stock, negative to remove).`                           |
| 400  | `unit_price cannot be negative.`                                                                                        |
| 400  | `Inventory adjustment would result in negative stock, which is not allowed.` (with `current_stock` and `attempted_qty`) |
| 403  | `This API key is not authorized for inventory write operations.`                                                        |
| 404  | `Product not found for this business/location.`                                                                         |
| 429  | `Rate limit exceeded for inventory writes. Please slow down your requests.` (with `retry_after`)                        |

### Notes

* **Not idempotent.** Every call applies its `qty` again. If a call times out or returns 429, read the current stock from the Product Endpoint before retrying, or you may count the change twice.
* Call this endpoint once per sale or stock event.
* Inventory writes are per location: the API key’s location is the one changed.

> ⚠️ IMPORTANT: Never expose your private API key in client-side JavaScript, mobile apps, or public code repositories. Always perform API calls from secure, server-side code.
