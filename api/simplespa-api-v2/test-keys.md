---
description: >-
  API v2: build and test safely with a test key. Reads are real, writes are
  checked but never saved.
---

# Test keys

A test key lets you build and test an integration against your real SimpleSpa account without changing anything.

* **Reads are real.** `GET` calls return your real locations, services, staff, clients and appointments.
* **Writes are checked, then not saved.** Every `POST`, `PATCH` and `DELETE` is validated exactly like a live call (same errors, same open-time checks), but nothing is written. The response looks like the real one, with a made-up id that contains `test`, such as `apt_testk3j9x2m1q8zt`.
* Every response from a test key has `"livemode": false` and the header `SimpleSpa-Mode: test`. Live keys send `SimpleSpa-Mode: live`.

{% hint style="info" %}
Test keys need the API add-on, like live keys. Without it, calls get `403 api_not_enabled`. See [SimpleSpa API v2](./) for how to subscribe.
{% endhint %}

## Create a test key

1. Go to **Settings > Apps & API**. Only account owners (Admin role) can see this.
2. Press **Create key**, and under **Kind of key** choose **Test key**.
3. Pick the locations and permissions (scopes) the key needs, then create it.
4. Copy the key. It starts with `sspa_test_` and is shown only once.

You can have up to 5 test keys per business. They don't count toward the 10 live keys.

## Check which mode you're in

```bash
curl https://my.simplespa.com/api/v2/me \
  -H "Authorization: Bearer sspa_test_..."
```

The response includes `"type": "test"` and `"livemode": false`.

## What a test write returns

| Call                    | Test key result                                                                                                                    |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Book an appointment     | A fake appointment (`apt_test...`). The time slot stays open. A deposit, if the location needs one, is returned as a fake payment. |
| Cancel or change status | The appointment is returned with the new status, but it is not changed.                                                            |
| Add a client            | A fake client (`cli_test...`).                                                                                                     |
| Update a client         | Your changes merged into the real client in the response only.                                                                     |
| Record a payment        | A fake payment (`pay_test...`).                                                                                                    |
| Change product stock    | The new stock level is checked and returned, not saved.                                                                            |

## Limits

Test keys have lower limits than live keys:

* 60 requests a minute per key, and 10 writes a minute per key.
* 120 requests a minute across all test keys of a business.
* 1,000 listed rows a day per key. Test reads don't use up your live daily allowance.

## Webhooks

You can register a webhook with a test key, but it only receives the test ping. Real events (new bookings, cancellations and so on) are only sent to webhooks made with a live key or a partner app.

## Going live

When your integration works, create a **Live key** in **Settings > Apps & API** and swap it in. Nothing else changes.
