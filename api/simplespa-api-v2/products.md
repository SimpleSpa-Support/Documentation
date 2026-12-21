---
description: 'API v2: list retail products with prices and stock, and change stock.'
---

# Products

## Overview

List the active retail products of a location with price, tax rate and stock, read one product, or change its stock. Reading needs the `products:read` scope; changing stock needs `products:write`.

## Endpoints

```
GET  https://my.simplespa.com/api/v2/products
GET  https://my.simplespa.com/api/v2/products/{id}
POST https://my.simplespa.com/api/v2/products/{id}/stock
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters (GET /products)

All are optional.

| Field        | Type    | Description                                          |
| ------------ | ------- | ---------------------------------------------------- |
| location\_id | string  | Required when the key covers more than one location  |
| category\_id | string  | Only this product category (`pct_...`)               |
| in\_stock    | boolean | `true`: in stock or unlimited. `false`: out of stock |
| sku          | string  | Exact SKU                                            |
| limit        | integer | 1 to 200, default 50                                 |
| cursor       | string  | `next_cursor` from the previous page                 |

`GET /products/{id}` also takes `location_id`. If your business shares one product list between locations and the key covers more than one, it is required there too, because stock is per location.

## Example CURL Request

```bash
curl "https://my.simplespa.com/api/v2/products?in_stock=true" \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "product",
      "id": "prd_4Fh8Kq2mXc9Lp0Rs",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "name": "Face cream",
      "sku": "FC-1",
      "category": { "id": "pct_9Gh2Lm4Np6Qr8St0", "name": "Skin care" },
      "price": { "amount": "30.00", "cents": 3000 },
      "special_price": { "amount": "25.00", "cents": 2500 },
      "tax_rate": 8.25,
      "unlimited": false,
      "stock": 5,
      "image_url": "https://lh3.googleusercontent.com/..."
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Response Fields

| Field          | Description                                           |
| -------------- | ----------------------------------------------------- |
| id             | Product id (`prd_...`)                                |
| sku            | SKU, or null                                          |
| category       | Product category id and name, or null                 |
| price          | Regular price                                         |
| special\_price | Discounted price, or null                             |
| tax\_rate      | Tax rate in percent at this location                  |
| unlimited      | `true` when stock is not tracked                      |
| stock          | Stock at this location; null when `unlimited` is true |
| image\_url     | Product image, or null                                |

## Changing stock

```bash
curl https://my.simplespa.com/api/v2/products/prd_4Fh8Kq2mXc9Lp0Rs/stock \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 3b1f8c2e-6a0d-4e7b-9c5f-1d2e3f4a5b6c" \
  -d '{ "quantity": 10, "unit_cost": "12.50", "vendor_name": "Acme Supply" }'
```

| Field        | Required | Description                                                                                     |
| ------------ | -------- | ----------------------------------------------------------------------------------------------- |
| quantity     | Yes      | Positive to add stock (a delivery), negative to remove it (breakage, a count correction). Not 0 |
| unit\_cost   | No       | Cost per unit, for the inventory history                                                        |
| vendor\_name | No       | Vendor for the inventory history. Default "Adjustment"                                          |
| location\_id | No       | Required with a shared product list when the key covers more than one location                  |

The answer is the product with its new `stock`, plus an `adjustment` with the quantity, unit cost, total cost and vendor. The change shows in the product's inventory history in SimpleSpa.

* Stock never goes below 0: `409 insufficient_stock` (with the current `stock`).
* Products with unlimited stock answer `409 unlimited_stock`.
* Send an `Idempotency-Key` so a retried request does not add the stock twice.

This replaces v1's [Update Product Inventory](../simplespa-enterprise-api/write/product-inventory.md).

## Notes

* Businesses that share products between locations get the shared list, with `stock` and `tax_rate` for the location you ask for.
