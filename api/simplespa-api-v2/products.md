---
description: 'API v2: list retail products with prices and stock.'
---

# Products

## Overview

List the active retail products of a location with price, tax rate and stock, or read one product. Needs the `products:read` scope. Read only.

## Endpoints

```
GET https://my.simplespa.com/api/v2/products
GET https://my.simplespa.com/api/v2/products/{id}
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

## Notes

* Businesses that share products between locations get the shared list, with `stock` and `tax_rate` for the location you ask for.
* To change stock, API v1 still has [Update Product Inventory](../simplespa-enterprise-api/write/product-inventory.md). A v2 write call is planned.
