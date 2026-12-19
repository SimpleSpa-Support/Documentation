---
description: >-
  Step-by-step automations you can set up in an afternoon with Zapier, Make.com
  or a short PHP script.
---

# Recipes

Each recipe below is a complete, tested automation built on the Enterprise API. Pick the version that suits you:

* **Zapier** or **Make.com** if you prefer no code.
* **PHP** if you have a server that can run a scheduled job (cron).

| Recipe                                      | What it does                                                                                                       | How often |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ | --------- |
| [Win-back list](win-back-list.md)           | Finds clients who haven't visited in 90 days and have nothing booked, and adds them to Mailchimp, Klaviyo or a CSV | Weekly    |
| [Birthday message](birthday-message.md)     | Sends each client a birthday email on the day                                                                      | Daily     |
| [Daily sales export](daily-sales-export.md) | Adds yesterday's sales lines to Google Sheets or a CSV for your bookkeeper                                         | Daily     |

### Before you start

1. Create an API key in **Admin > Locations > API**. Read access is enough for all three recipes.
2. Every request is a `POST` to `https://my.simplespa.com/api/v1/<endpoint>.php` with these headers:

```
Authorization: Bearer YOUR_SIMPLESPA_API_KEY
Content-Type: application/json
```

3. The filters go in the JSON body. Spell them exactly as shown: a filter name the API doesn't recognise is ignored, so a typo returns every client instead of a few.

{% hint style="warning" %}
Keep your API key in Zapier, Make.com or on your server. Never put it in a web page or in JavaScript that runs in a browser.
{% endhint %}

The API allows 60 requests per minute per key. Each recipe makes only a handful of requests per run.
