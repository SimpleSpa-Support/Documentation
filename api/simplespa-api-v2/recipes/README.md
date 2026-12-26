---
description: >-
  Tested PHP scripts you can copy: a booking page for your website, payments
  from another terminal, bookings to Slack, and shop orders that update stock.
icon: flask
---

# Recipes

Each recipe is one complete PHP file, tested against API v2 on PHP 5.6 and PHP 8. Copy it, fill in the settings at the top, and run it.

| Recipe                                                              | What it does                                                                                       | Runs                    |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------- |
| [Booking page for your website](booking-page.md)                    | Lets visitors book from your own website: pick a service and a day, see open times, book           | On your website         |
| [Payments from another terminal](payments-from-another-terminal.md) | Records payments taken on Square, Clover, a bank terminal or in cash, so appointments show as paid | Daily, or when you like |
| [New bookings to Slack](new-bookings-to-slack.md)                   | Posts new bookings, cancellations and no-shows to a Slack channel the moment they happen           | Webhook                 |
| [Shop orders update stock](shop-orders-update-stock.md)             | Takes items sold in your online shop out of SimpleSpa stock, matched by SKU                        | On each shop order      |

### Before you start

1. Subscribe to API v2 in **Settings > Apps & API** and create a key with only the scopes the recipe lists. Limit the key to the IP address of the server that runs the script.
2. Each script starts with the same small `simplespa()` helper. It sends the key in the `Authorization` header, adds an `Idempotency-Key` to writes, and follows `next_cursor` for long lists.
3. Writes are safe to retry. Every recipe that changes data sends an `Idempotency-Key` and also checks what was already done, so running it twice never books, pays or removes stock twice.

{% hint style="warning" %}
Run these scripts on your server, never in a web page. API v2 refuses calls from browsers, and a key in a web page could be copied by anyone.
{% endhint %}

The scripts make only a few requests each, far below the [limits](../#limits).

Looking for no-code automations with Zapier or Make.com? See the [API v1 recipes](../../simplespa-enterprise-api/ideas-and-inspiration/recipes/). The same ideas work with v2 calls.
