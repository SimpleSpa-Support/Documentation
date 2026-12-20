---
description: 'API v2: list gift cards and check a gift card by its code.'
---

# Gift cards

## Overview

List the gift cards of a location with balance and expiry, read one gift card, or check a card a client gives you by its code. Needs the `giftcards:read` scope. Read only.

{% hint style="warning" %}
A gift card code works like cash. Lists never show the full code: `code` is null and `code_last4` shows the last 4 characters. To check a card, pass its full `code`; the matching card comes back with the code in full.
{% endhint %}

## Endpoints

```
GET https://my.simplespa.com/api/v2/gift_cards
GET https://my.simplespa.com/api/v2/gift_cards/{id}
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Query Parameters (GET /gift\_cards)

All are optional.

| Field            | Type    | Description                                          |
| ---------------- | ------- | ---------------------------------------------------- |
| location\_id     | string  | Required when the key covers more than one location  |
| code             | string  | Exact code to look up (letters, digits, `-` and `_`) |
| with\_balance    | boolean | `true`: balance above 0. `false`: used up            |
| exclude\_expired | boolean | `true`: leave out expired cards                      |
| limit            | integer | 1 to 200, default 50                                 |
| cursor           | string  | `next_cursor` from the previous page                 |

## Example CURL Request

```bash
curl "https://my.simplespa.com/api/v2/gift_cards?code=GIFT-ABCD-1234" \
  -H "Authorization: Bearer sspa_live_..."
```

## Example Response

```json
{
  "object": "list",
  "data": [
    {
      "object": "gift_card",
      "id": "gft_7Lp3Qs5Tv7Wx9Yz1",
      "location_id": "loc_mvfVgKD4jFx0z8V0",
      "code": "GIFT-ABCD-1234",
      "code_last4": "1234",
      "code_masked": "********1234",
      "initial_balance": { "amount": "50.00", "cents": 5000 },
      "balance": { "amount": "50.00", "cents": 5000 },
      "sold_on": "2026-12-02",
      "expires_on": null,
      "expired": false,
      "template": { "name": "Holiday $50", "value": { "amount": "50.00", "cents": 5000 } }
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

## Response Fields

| Field            | Description                                                      |
| ---------------- | ---------------------------------------------------------------- |
| id               | Gift card id (`gft_...`)                                         |
| code             | Full code, only when you looked the card up by `code`; else null |
| code\_last4      | Last 4 characters of the code                                    |
| code\_masked     | The code with all but the last 4 characters hidden               |
| initial\_balance | Value when sold                                                  |
| balance          | What is left                                                     |
| sold\_on         | Date sold, or null                                               |
| expires\_on      | Expiry date, or null when it never expires                       |
| expired          | `true` when the expiry date has passed                           |
| template         | Gift card design name and value, or null                         |

## Notes

* A wrong code returns an empty list, never an error, so codes cannot be guessed from error messages. Wrong-key and rate limits still apply.
