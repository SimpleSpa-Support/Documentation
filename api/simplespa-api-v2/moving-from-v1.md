---
icon: arrow-right-arrow-left
---

# Moving from v1

v1 keeps working. Move when you are ready; the main differences:

|                    | v1                                  | v2                                                                         |
| ------------------ | ----------------------------------- | -------------------------------------------------------------------------- |
| Keys               | One key per location, read or write | Up to 10 keys per business, each with its own scopes, locations and expiry |
| Key storage        | Shown in Settings                   | Shown once, stored only as a fingerprint                                   |
| Ids                | `md5` of the internal id            | Random ids with a prefix (`cli_...`)                                       |
| Unknown parameters | Ignored                             | Refused with `400`                                                         |
| Times              | Server time, no offset              | Location time with offset                                                  |
| Booking            | Not available                       | `GET /availability`, `POST /appointments`                                  |
| Changes            | Poll everything                     | `updated_since` and webhooks                                               |
| Errors             | Mixed                               | One shape with `request_id`                                                |

Ids differ between versions, so match records on email or mobile when you switch, or re-read them through v2.

Products, transactions and gift cards are still v1 only.
