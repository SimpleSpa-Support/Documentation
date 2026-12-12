---
description: >-
  What each appointment status means, which ones are set automatically, and how
  to change a status.
icon: circle-half-stroke
---

# Appointment Status

Every appointment has a status. It shows on the calendar as the appointment's color, and on the Dashboard it decides which filter the appointment appears under.

## Changing a status

Open the appointment and click the status pill at the top of the window. All the statuses appear as chips: click one to change it straight away.

<figure><img src="https://my.simplespa.com/img/docs/appt-status-chips.webp" alt="The status chips at the top of an appointment"><figcaption><p>Click the status pill (here, Online) to show every status</p></figcaption></figure>

You can also change it on the **Edit** tab, in the **Status** field, then click **Save**.

## What each status means

| Status                 | Meaning                                                        | Set automatically                                                                |
| ---------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **New**                | Booked by your team, not confirmed yet.                        | When you create an appointment.                                                  |
| **Request**            | The client has asked for this time and it isn't confirmed yet. |                                                                                  |
| **Online**             | Booked by the client online, not confirmed yet.                | When a client books online.                                                      |
| **Confirmed**          | The client knows about the appointment.                        | When the client confirms from their reminder, or you tick **Mark as confirmed**. |
| **Confirmed (No SMS)** | Confirmed, without sending the client a confirmation text.     |                                                                                  |
| **Arrived**            | The client is here.                                            |                                                                                  |
| **Payment Due**        | The service is done but the client still owes payment.         |                                                                                  |
| **Rebooked**           | The appointment was booked again from an earlier one.          |                                                                                  |
| **Canceled**           | The appointment won't happen.                                  | When the client cancels from their reminder link.                                |
| **NO-SHOW**            | The client didn't come.                                        |                                                                                  |
| **Paid**               | Paid at checkout.                                              | When you complete the sale with **Pay Now**.                                     |
| **Completed**          | Finished, with nothing left to do.                             |                                                                                  |

The client can confirm or cancel from a reminder only when your email or SMS reminder includes the `[CONFIRM]` link. See [SMS Replies & Confirmations](../../reports-and-marketing/notifications/sms-replies-and-confirmations.md).

## Confirming when you book

On the last step of the booking wizard, tick **Mark as confirmed** to save the booking as confirmed. If text messages are turned on for your business, the client gets a confirmation text with the booking details within a few minutes.

<figure><img src="https://my.simplespa.com/img/docs/new-appt-5-confirm.webp" alt="Mark as confirmed on the Confirm step"><figcaption><p>Mark as confirmed, on the last step of the booking wizard</p></figcaption></figure>

## Online bookings

Online bookings arrive as **Online** and show in the orange **Online Appointments** bar on the Dashboard until you confirm them. See [Dashboard Overview](../dashboard/overview.md).

## No-shows and cancellations

{% hint style="info" %}
**NO-SHOW** and **Canceled** free up that time on your calendar, so it can be booked again online.
{% endhint %}

Every status change is recorded with who made it and when, on the appointment's **Audit** tab. See [Appointment Editor](appointment-editor.md).

## Related

* [Appointment Editor](appointment-editor.md)
* [SMS Replies & Confirmations](../../reports-and-marketing/notifications/sms-replies-and-confirmations.md)
* [Appointment Checkout](appointment-checkout.md)
