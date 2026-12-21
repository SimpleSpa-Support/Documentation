---
description: 'API v2: record payments taken outside SimpleSpa and see what is still due.'
icon: money-bill
---

# Payments

## Overview

For businesses that take payments with their own card processor or terminal, in cash, by check or by bank transfer: tell SimpleSpa about money you already received, so the appointment, receipts, reports and staff commission stay right. You can also read what an appointment costs, what was paid and what is still due.

{% hint style="warning" %}
**Nothing is charged.** The API never takes card numbers and never moves money. It only records a payment that already happened somewhere else. Refunds are done in SimpleSpa.
{% endhint %}

Recording needs the `payments:write` scope. Reading needs `appointments:read`.

## Endpoints

```
GET  https://my.simplespa.com/api/v2/appointments/{id}/payments
POST https://my.simplespa.com/api/v2/appointments/{id}/payments
```

## Authentication

```http
Authorization: Bearer sspa_live_...
```

## Record a payment

```bash
curl https://my.simplespa.com/api/v2/appointments/apt_Hs7Lq2Nv5Pw8Ry1T/payments \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 9d2c4b6a-8e0f-4a1b-b3c5-d7e9f1a3b5c7" \
  -d '{ "amount": "120.00", "method": "card", "reference": "pi_3Q8x...", "tip": "20.00" }'
```

| Field     | Required | Description                                                                                                    |
| --------- | -------- | -------------------------------------------------------------------------------------------------------------- |
| amount    | Yes      | Amount received, without the tip, as a string like `"120.00"`. At most what is still due                       |
| method    | No       | `cash`, `card`, `check` or `other` (default)                                                                   |
| reference | No       | Your processor's payment id or any reference, up to 100 characters (letters, digits, spaces and `_ . : # / -`) |
| tip       | No       | Tip, as a string like `"20.00"`                                                                                |
| note      | No       | Up to 200 characters, added to the receipt notes                                                               |

`Idempotency-Key` is **required**: if the network fails, send the same request with the same key and you get the first answer back instead of recording the money twice.

## Example Response

```json
{
  "object": "payment",
  "id": "pay_8Hq2Lm4Np6Rs8Tv0",
  "appointment_id": "apt_Hs7Lq2Nv5Pw8Ry1T",
  "receipt_number": "api_Xk3...",
  "method": "card",
  "reference": "pi_3Q8x...",
  "amount": { "amount": "120.00", "cents": 12000 },
  "tip": { "amount": "20.00", "cents": 2000 },
  "tax": { "amount": "10.91", "cents": 1091 },
  "deposit": false,
  "balance_due": { "amount": "0.00", "cents": 0 },
  "paid_in_full": true,
  "recorded_at": "2026-12-28T11:05:00-05:00"
}
```

## What SimpleSpa does with it

* Makes a receipt on the appointment, with its own receipt number, like a checkout at the front desk. It shows in the client's history, in reports under its payment type, and in [Sales](sales.md).
* Works out the tax with the location's tax rate and the staff member's commission with their usual rate.
* When the appointment is paid in full, its status becomes **Paid**. Part payments leave the status as it is.

## See what is paid and due

```bash
curl https://my.simplespa.com/api/v2/appointments/apt_Hs7Lq2Nv5Pw8Ry1T/payments \
  -H "Authorization: Bearer sspa_live_..."
```

```json
{
  "object": "payment_summary",
  "appointment_id": "apt_Hs7Lq2Nv5Pw8Ry1T",
  "price": { "amount": "120.00", "cents": 12000 },
  "paid": { "amount": "50.00", "cents": 5000 },
  "balance_due": { "amount": "70.00", "cents": 7000 },
  "payments": [
    {
      "object": "payment",
      "id": "pay_8Hq2Lm4Np6Rs8Tv0",
      "receipt_number": "api_Xk3...",
      "method": "cash",
      "outside_simplespa": true,
      "reference": "SQ-123",
      "amount": { "amount": "50.00", "cents": 5000 },
      "tip": { "amount": "0.00", "cents": 0 },
      "tax": { "amount": "4.55", "cents": 455 },
      "refunded": false,
      "recorded_at": "2026-12-28T10:02:00Z"
    }
  ]
}
```

The list includes payments taken in SimpleSpa too (`outside_simplespa` is `false` for those). `price` includes tax when the location adds tax on top of its prices.

## Errors

| Code                          | Meaning                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------ |
| `400 amount_too_high`         | More than what is still due. The answer includes `balance_due`. Send a tip in `tip`. |
| `400 missing_idempotency_key` | Send an `Idempotency-Key` header.                                                    |
| `400 unknown_param`           | For example a card number: the API never accepts card data.                          |
| `409 already_paid`            | The appointment is already paid in full.                                             |
| `409 appointment_canceled`    | Cancelled appointments cannot take a payment.                                        |

## Deposits when booking

To book at a location that asks for a deposit, send the deposit with the booking. See [Booking appointments](booking-appointments.md#locations-that-ask-for-a-deposit).
