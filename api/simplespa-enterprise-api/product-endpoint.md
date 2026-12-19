---
description: >-
  API endpoint to list the active products at a location with their details.
  Read-only, Enterprise API beta.
icon: code
cover: >-
  https://images.unsplash.com/photo-1594904351111-a072f80b1a71?crop=entropy&cs=srgb&fm=jpg&ixid=M3wxOTcwMjR8MHwxfHNlYXJjaHw0fHxjb2RlfGVufDB8fHx8MTc0NTk0MDEyNXww&ixlib=rb-4.0.3&q=85
coverY: 0
---

# Product Endpoint

> Note: API Beta Access, see [API Terms of Use](integrations/api-terms-of-use.md)

***

## Overview

The Products API allows Enterprise accounts to retrieve a list of active products, including name, stock, price and category.

## Endpoint

```
POST https://my.simplespa.com/api/v1/products.php
```

## Authentication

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
| pos            | boolean | `true` = only products with stock above 0                                                   |
| location\_only | boolean | Businesses that share products across locations: `true` returns only the API key's location |

## Example CURL Request

```bash
curl -X POST https://my.simplespa.com/api/v1/products.php \
-H "Authorization: Bearer YOUR_API_KEY" \
-H "Content-Type: application/json" \
-d '{
  "page": 1,
  "per_page": 100,
  "pos": true
}'
```

## Example Response

```json
{
  "success": true,
  "products": [
    {
      "product_id": "f4c5fb4b980c92140e26629c9c652549",
      "name": "Shampoo 250ml",
      "sku": "SHAMP-250",
      "stock": 24,
      "price": 15.0,
      "special_price": 12.0,
      "tax": 24.0,
      "unlimited": false,
      "label": "Hair Care",
      "label_id": "b7f1aaf244066369b64d971792805ab9",
      "image_url": "/uploads/products/123.png"
    }
  ],
  "page": 1,
  "per_page": 100,
  "total_results": 245
}
```

## Response Fields

| Field          | Description                                       |
| -------------- | ------------------------------------------------- |
| product\_id    | Unique 32-character ID of the product             |
| name           | Product name                                      |
| sku            | SKU                                               |
| stock          | Stock at the API key's location                   |
| price          | Regular price                                     |
| special\_price | Special (discounted) price, 0 when there is none  |
| tax            | Tax rate for this product at this location        |
| unlimited      | `true` when stock is not tracked for this product |
| label          | Category name                                     |
| label\_id      | Category ID                                       |
| image\_url     | Product image URL, or null                        |
| page           | Current page number                               |
| per\_page      | Number of results per page                        |
| total\_results | Total number of matching products                 |

## Notes

* To change stock, use [Update Product Inventory](write/product-inventory.md).
* Pagination: Default and maximum per\_page is 1000.
* Rate Limiting: 60 requests per minute per key. It is recommended to poll no faster than once per minute.

> ⚠️ IMPORTANT: Never expose your private API key in client-side JavaScript. Always use secure, server-side code to handle sensitive credentials.
