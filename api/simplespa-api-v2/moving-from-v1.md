---
icon: arrow-right-arrow-left
---

# Moving from v1

v1 keeps working for existing v1 customers. Every v1 call now has a v2 equivalent, so you can move when you are ready.

## You need a new key

v1 keys do not work with v2, and v2 keys do not work with v1. v2 keys are made differently (shown once, stored only as a fingerprint, with their own permissions), so an old key cannot be turned into a new one.

1. Subscribe to API v2 in **Settings > Apps & API** (Enterprise plan).
2. Under **Older API v1 keys**, find the key by its location's name and press **Create a matching v2 key**. It fills in the same location and matching permissions (read, write or both) for you. Check them and create the key.
3. Copy the new key (it is shown once) and change your integration to v2, using the table below.
4. When everything works, press **Turn off** next to the v1 key. The list also shows when the key was last used, so you can see if something still calls it.

Ask SimpleSpa support to stop your v1 charge once you have moved.

## Calls

| v1                            | v2                                         |
| ----------------------------- | ------------------------------------------ |
| appointments.php              | `GET /appointments`                        |
| clients.php                   | `GET /clients`                             |
| services.php                  | `GET /services`                            |
| staff.php                     | `GET /staff`                               |
| products.php                  | `GET /products`                            |
| transactions.php              | `GET /transactions` (same as `GET /sales`) |
| giftcards.php                 | `GET /gift_cards`                          |
| write/appointments-status.php | `POST /appointments/{id}/status`           |
| write/product.php             | `POST /products/{id}/stock`                |

New in v2: booking (`GET /availability`, `POST /appointments`), cancelling, recording payments taken outside SimpleSpa, adding and editing clients, and webhooks.

## Main differences

|                    | v1                                  | v2                                                                         |
| ------------------ | ----------------------------------- | -------------------------------------------------------------------------- |
| Keys               | One key per location, read or write | Up to 10 keys per business, each with its own scopes, locations and expiry |
| Key storage        | Shown in Settings                   | Shown once, stored only as a fingerprint                                   |
| Ids                | `md5` of the internal id            | Random ids with a prefix (`cli_...`)                                       |
| Unknown parameters | Ignored                             | Refused with `400`                                                         |
| Times              | Server time, no offset              | Location time with offset                                                  |
| Status values      | Numbers                             | Names (`confirmed`, `arrived`), with `status_code` for the number          |
| Booking            | Not available                       | `GET /availability`, `POST /appointments`                                  |
| Changes            | Poll everything                     | `updated_since` and webhooks                                               |
| Errors             | Mixed                               | One shape with `request_id`                                                |

Ids differ between versions, so match records on email or mobile when you switch, or re-read them through v2.
