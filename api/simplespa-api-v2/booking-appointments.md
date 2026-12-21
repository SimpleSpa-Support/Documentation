---
icon: calendar-check
---

# Booking appointments

Booking through the API follows the location's online booking rules: the same services, staff, open times and booking settings as your booking page. Online booking must be switched on for the location.

## 1. Find an open time

```bash
curl "https://my.simplespa.com/api/v2/availability?service_id=svc_...&date=2026-12-28" \
  -H "Authorization: Bearer sspa_live_..."
```

The answer lists `slots`, each with a `start` time and the staff who can take it. Add `staff_id` to see one staff member's times.

## 2. Book it

```bash
curl https://my.simplespa.com/api/v2/appointments \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 7f9c2b1e-5d4a-4f0e-9a8b-3c2d1e0f9a8b" \
  -d '{
    "service_id": "svc_...",
    "staff_id": "stf_...",
    "start": "2026-12-28T10:00:00-05:00",
    "client": { "first_name": "Ann", "last_name": "Alpha", "mobile": "(555) 123-4567", "email": "ann@example.com" },
    "notes": "Prefers a quiet room"
  }'
```

* `client` is either `{"id": "cli_..."}` or a name and mobile number. A matching existing client is reused.
* The booking appears in the calendar as **Online**, with "Booked through the API (key name)" in the notes.
* The client gets the usual confirmation email unless you send `"send_confirmation_email": false`.

## Locations that ask for a deposit

Some locations ask for a card or a deposit when clients book online. The API never takes card numbers, so for these locations you take the deposit yourself (with your own card terminal, payment page or processor) and tell SimpleSpa about it in `deposit`. The key needs the `payments:write` scope as well.

```json
{
  "service_id": "svc_...",
  "start": "2026-12-28T10:00:00-05:00",
  "client": { "first_name": "Ann", "mobile": "(555) 123-4567" },
  "deposit": { "amount": "27.00", "method": "card", "reference": "pi_3Q8x..." }
}
```

| Field             | Required | Description                                             |
| ----------------- | -------- | ------------------------------------------------------- |
| deposit.amount    | Yes      | Amount you already received, as a string like `"27.00"` |
| deposit.method    | No       | `cash`, `card`, `check` or `other` (default)            |
| deposit.reference | No       | Your processor's payment id, so you can match it later  |
| deposit.note      | No       | Added to the receipt notes                              |

* Without `deposit`, these locations answer `409 payment_required` with `minimum_deposit`, the least they accept (the location's deposit percentage of the price, or the full price).
* A smaller deposit answers `400 deposit_too_low`; more than the price answers `400 amount_too_high`.
* The deposit is saved as a receipt on the appointment, like a deposit taken on the booking page. The answer includes `deposit` (the [payment](payments.md)) and `"deposit_recorded": true`.
* If `deposit_recorded` is `false`, the booking was made but the deposit could not be saved. Record it with `POST /appointments/{id}/payments`.

You can send `deposit` at any location, not only where one is required.

## When a booking cannot be made

| Code                      | Meaning                                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------- |
| `409 slot_unavailable`    | The time was taken. The answer includes `open_times` for that day.                                   |
| `409 payment_required`    | The location asks for a deposit. Send `deposit` (see above) or send the client to your booking page. |
| `400 deposit_too_low`     | The deposit is less than the location asks for. The answer includes `minimum_deposit`.               |
| `409 online_booking_off`  | Online booking is off for this location.                                                             |
| `409 not_bookable_online` | The service is not offered online.                                                                   |
| `409 booking_refused`     | The booking rules refused it; the message says why.                                                  |

## Cancelling

`POST /appointments/{id}/cancel` with an optional `{"reason": "..."}`. The time slot is freed. Paid or completed appointments cannot be cancelled. For other status changes, see [Appointments](appointments.md).
