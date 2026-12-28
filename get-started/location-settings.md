---
description: >-
  The settings of each location: profile, hours, calendar, payments, taxes,
  online booking, online store, kiosks and emails.
icon: sliders
---

# Location Settings

Each location has its own settings: its contact details and opening hours, how clients pay, what your booking page shows and the emails clients receive.

Open **Settings** and choose a section under your location's name in the menu on the left. If you have more than one location, choose the location with the picker first. You can also go to **Settings → Locations** and open a location from the list.

Each section is a set of cards, with switches for settings you turn on or off. A bar at the bottom tells you when something hasn't been saved yet. Press **Save** to keep your changes, or **Cancel** to undo them.

{% hint style="success" %}
Looking for one setting? Type a word in **Find a setting** at the top of the menu. See [Settings & Features](settings-and-features.md).
{% endhint %}

## Sections

| Section               | What you'll find there                                                                                                                       |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Profile**           | **Business** (name, language, currency and time zone, used on your booking page, receipts and emails) and **Contact & address**, with a map. |
| **Hours & holidays**  | **Weekly hours** and **Holidays & special hours**. Online booking only offers times inside these hours.                                      |
| **Calendar**          | How the appointment calendar looks for everyone at this location: display options and status colours.                                        |
| **Payments**          | **Accepted at checkout** (each one becomes a button in the POS), checkout options, **Online payments** and **Terminals & pay links**.        |
| **Taxes & receipts**  | Your tax ID, rate and type, and what your receipts and invoices show.                                                                        |
| **Online booking**    | **Booking page**, **Add booking to your website**, **What clients see**, **Deposits**, **Messages** and **Tracking & thank-you page**.       |
| **Online store**      | **Sell online** (products, packages and gift cards from your booking page) and **Delivery options**.                                         |
| **Kiosks & check-in** | The **Check-in** link and QR code, the **New client sign-up** tablet, and the checkout kiosk.                                                |
| **Emails**            | **Reminders** (when clients get their reminder) and **Email templates**.                                                                     |

{% hint style="info" %}
Location settings were reorganised in December 2026, and now open in the Settings page instead of a separate **Edit location** window. If an older guide mentions a tab, look here instead:

* **Location Hours** → **Hours & holidays**
* **Settings** → **Calendar** (check-in links are now in **Kiosks & check-in**)
* **Payments & Tax Rates** → **Payments** and **Taxes & receipts**
* **Website Tools** → **Online booking** (selling online is now in **Online store**)
* **Email Notifications** → **Emails**
* **API access** → **Apps & API**, under **Your business** (one page for all locations)
{% endhint %}

## Language

Choose the location's language in **Profile → Business**. See [Supported Languages](supported-languages.md) for the full list.

## Your address on the map

**Profile** shows a map next to your address. It's the same map clients see on your booking page.

If the pin is in the wrong place, paste your location's Plus Code from Google Maps (for example `C8H4+RJ Chicago`), or its coordinates as latitude,longitude, into the **Plus Code** field below the address. The map and your booking page use the Plus Code first, so the pin lands right at your door.

## Deposits

In **Online booking → Deposits**, turn on **require payment** and set the deposit as a percentage. The card shows an example of what a client pays, for example how much of a $120 booking is due when they book and how much at the visit. At 0% the client's card is saved to hold the booking and nothing is charged. Deposits work with Stripe, PayPal, Dejavoo Online or CardPointe. See [Accepting Deposits for Bookings](../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md).

## Emails

The **Email templates** card lists each email the location sends:

* Appointment reminder
* Online booking confirmation
* Thank you
* Gift card
* Staff: new appointment
* Staff: confirm email

Click **Edit** to open a template in a large editor with its subject, its message and a live preview with a sample client. **Insert detail** adds details such as the client's name, the service or the time where your cursor is. Your changes are kept when you press **Save**. See [Email Notifications](../reports-and-marketing/notifications/email-notifications.md) for the tags you can use.

## Related

* [Settings & Features](settings-and-features.md)
* [Email Notifications](../reports-and-marketing/notifications/email-notifications.md)
* [Your Custom Booking URL](../reports-and-marketing/online-booking/your-custom-booking-url.md)
* [Conversion Tracking](../reports-and-marketing/online-booking/conversion-tracking.md)
* [Custom Payment Options](../daily-operations/pos/custom-payment-options.md)
* [Adding a Holiday](../reports-and-marketing/online-booking/adding-a-holiday.md)
* [Check-In Kiosk](../daily-operations/appointments/check-in-kiosk.md)
