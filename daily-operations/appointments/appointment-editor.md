---
description: >-
  View, change and manage a booked appointment from one window with Summary,
  Edit, Notes & records, Transactions and Audit tabs.
icon: pen-to-square
---

# Appointment Editor

When the New UI is on, clicking an appointment on the calendar opens the Appointment Editor. Everything about the booking is in one window, organized in tabs.

{% hint style="info" %}
To turn on the editor, use the wizard toggle in the calendar toolbar. See [Switching to the New UI](../../get-started/new-ui "relative-link").
{% endhint %}

## The tabs

| Tab                 | What you'll find                                                                                                                                                   |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Summary**         | Client card, cost and payments, forms, photos, card on file, message delivery status and meeting links.                                                            |
| **Edit**            | Change the service, staff, date, time, duration or client.                                                                                                         |
| **Notes & records** | The appointment note, earlier notes for the same service, and the visit records for this appointment. See [Visit Records](../forms/visit-records "relative-link"). |
| **Transactions**    | Payments linked to this appointment.                                                                                                                               |
| **Audit**           | Every status change, who made it and when. Online bookings start with a **Booked Online** row (or **Booked Online (Staff Request)**).                              |

## Change the status

Click the status pill at the top of the editor. A row of colored status chips appears. Click one to change the status instantly.

## Contact the client

Click the client's contact details to open the contact options: **Call**, **SMS**, **WhatsApp**, **Viber**, **FaceTime**, **Copy**, **Share** or save as a **vCard**.

## What the Summary tab shows

* **Cost and payments:** the service cost, the amount paid, and either the balance due (in red) or **Fully paid** (in green). For locations that add tax on top, tax is shown separately.
* **Credit or balance:** if the client has account credit or owes money, a pill in the client card shows it: blue for credit, red for a balance owed.
* **Card on file:** the saved card, or a **Capture Card** button.
* **Delivery status:** whether the SMS and email confirmations were delivered.
* **Meetings:** add or remove a Zoom or Google Meet link. See [Meetings Integration](meetings-integration/).
* **Forms and photos:** thumbnails of completed forms and appointment photos.

## Package on file

When an appointment is covered by a client's package, a package card shows:

* The **package name**.
* **Credits remaining**, and how many will be left after this visit.
* The **expiry date** and the days remaining.

The card follows the package's **auto-deduct** setting (see [Managing Packages](../packages/managing-packages "relative-link")):

| Auto-deduct | What the card shows                                                           |
| ----------- | ----------------------------------------------------------------------------- |
| **On**      | The time the package will be charged automatically. Nothing needs to be done. |
| **Off**     | A reminder to charge the package at checkout.                                 |

Two buttons sit on the card:

* **Charge package** uses a package credit for this appointment. It's hidden when there are no credits left or the appointment is already paid.
* **Tip** adds or adjusts a tip on the package charge.

### Package warnings

The card warns you when:

* The client has **no credits left**.
* The package **expires before** the appointment date.
* An **auto-deduct** appointment is past its time but still unpaid, so you know to charge it manually.

## Change the client on an appointment

Use this when an appointment was booked under the wrong client, or to turn a walk-in into a named client.

{% stepper %}
{% step %}
### Open the Edit tab

In the editor, open **Edit** and find the client row.
{% endstep %}

{% step %}
### Choose the new client

Click **Change** and search for the client.
{% endstep %}

{% step %}
### Save

Click **Save**. The change only takes effect when you save.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
You can't change the client once the appointment has been paid or has a package attached.
{% endhint %}

## Related

* New Appointment Wizard
* Appointment Status
* Appointment Photos & Markup
* [Managing Packages](../packages/managing-packages "relative-link")
* [Visit Records](../forms/visit-records "relative-link")
