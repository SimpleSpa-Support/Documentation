---
description: >-
  Take a deposit or save a card when clients book online, with Stripe, PayPal,
  Dejavoo Online or CardPointe, for single and multi-service bookings.
icon: hand-holding-dollar
---

# Accepting Deposits for Bookings

This page explains how online booking deposits and card capture work.

## Set it up

Go to **Settings → Locations → (your location) → Online booking**, and in the **Deposits** card turn on **require payment** for online bookings and set the deposit as a percentage. Stripe, PayPal, Dejavoo Online or CardPointe must be connected.

{% hint style="info" %}
Our team sets up Dejavoo Online and CardPointe with you. Email [support@simplespa.com](mailto:support@simplespa.com) to get started.
{% endhint %}

## Which payment service is used

If more than one is connected for the location, the booking page uses the first one in this order:

1. **Stripe**
2. **Dejavoo Online** (US dollars)
3. **CardPointe** (US and Canadian dollars)
4. **PayPal**

The same order applies to your online store (products, gift certificates and packages) when **Online sales** is turned on.

## How deposits work

| Deposit setting                               | What the client does                  | What you get                                         |
| --------------------------------------------- | ------------------------------------- | ---------------------------------------------------- |
| **1% to 99%**                                 | Pays that share of the booking today. | The deposit, and the rest is due at the appointment. |
| **100%**                                      | Pays the full booking total.          | The full amount.                                     |
| **0%** (Stripe, Dejavoo Online or CardPointe) | Saves a card. No charge today.        | A card on file for no-shows or checkout.             |

* The deposit is a percentage of the **total of all services** in the booking, including tax when tax is added on top. Multi-service bookings are supported.
* The client sees the amount due today and the amount remaining before paying.
* With Stripe, Dejavoo Online or CardPointe, the client's card is stored securely, so you won't need to ask for it again at checkout unless they pay another way. See [Cards on File](../../daily-operations/pos/cards-on-file.md).
* With Dejavoo Online, the client pays on Dejavoo's secure page, which opens over the booking page. With CardPointe, the client types the card in CardPointe's secure card form.

{% hint style="info" %}
If a deposit is below Stripe's minimum charge, the client's card is saved instead and nothing is charged today.
{% endhint %}

{% hint style="warning" %}
PayPal supports deposits and full payment, but not card capture. With PayPal, a 0% deposit means no payment is required.
{% endhint %}

## What the client sees before paying

On the new online booking page, the bottom of the **Your info** step shows exactly what the client pays, right above the button:

| Your setting        | Shown above the button                                   | Button                               |
| ------------------- | -------------------------------------------------------- | ------------------------------------ |
| Deposit (1% to 99%) | **Due today** $8.00 · **At your appointment** $72.00     | **Pay $8.00 deposit**                |
| Full payment (100%) | **Due today** $80.00                                     | **Pay $80.00**                       |
| Card on file (0%)   | **Due today** No charge · **At your appointment** $80.00 | **Secure booking · no charge today** |

* If you hide prices online, a card-on-file booking shows only **Due today: No charge**, so your prices stay hidden.
* A short line under the button tells the client the payment is secure and which ways they can pay.

{% hint style="info" %}
If your online booking terms say "By pressing Confirm…", change them to "By booking…", since the button now shows the amount.
{% endhint %}

## Paying in one tap

With Stripe, the payment window shows one-tap buttons at the top, with the card form below:

* **Apple Pay** on iPhone, iPad and Mac in Safari.
* **Google Pay** in Chrome and on Android.
* **Link**, Stripe's saved payment details, for clients who have used Link before. Clients get a code on their phone to confirm it's them.

Only the buttons the client's device and browser support are shown. The email the client entered on the booking page is passed to the payment window, so returning Link users are recognized and can pay with their saved card.

{% hint style="info" %}
One-tap buttons appear when the client pays a deposit or full amount. When only a card is saved (0% deposit), Apple Pay and Link are offered inside the card form.
{% endhint %}

## Payments are protected

* **Staff are checked before payment.** If every service can't be assigned a staff member at the chosen time, no payment is taken and the client picks another time.
* **Bank verification is safe.** The payment window stays open with a _Please wait, confirming your payment…_ message during 3D Secure or a Link sign-in.
* **Closing the payment window isn't an error.** If a client closes the payment window without paying, they see _Payment cancelled. Your appointment is not booked yet._ with a **Try again** button that reopens payment for the same booking. **Back** returns to their details, already filled in. Nothing is charged until they pay.
* **Nothing is lost if the page is interrupted.** If the client leaves to approve in their banking app and the page reloads, the booking is finished when they return. If the appointment still couldn't be created, the deposit is recorded and you get an email with the booking details so you can add it or refund.
* **No double charges.** If the chosen time is taken or the connection drops after paying, the client picks a new time and the same payment is reused.
* **Dejavoo Online and CardPointe payments are checked.** Before the booking or order is saved, SimpleSpa confirms with Dejavoo or CardPointe that the payment went through for the right amount.

## Online deposits without an appointment

If a client paid but the appointment couldn't be created, the **Appointments** page shows how many **online deposits** are **without appointment**. Click it to open the list, then choose what to do with each one:

| Button                 | When to use it                                                                                             |
| ---------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Create appointment** | The client still needs the booking. The deposit is attached to the new appointment.                        |
| **Link to existing…**  | You already booked the client by hand. Pick that appointment and the deposit is attached to it.            |
| **Already handled…**   | You already gave the client a credit or a refund. Add a note if you like, then click **Remove from list**. |
| **View payment**       | You want to check the payment first.                                                                       |

**Already handled** only takes the deposit off the list. The payment and the receipt don't change, and you can click **Undo** if you removed it by mistake.

Deposits also leave the list by themselves once the booking date has passed.

{% hint style="warning" %}
If you already credited or refunded the client, use **Already handled**. Creating or linking an appointment would count the same deposit twice.
{% endhint %}

## Related

* [Multiple Bookings](multiple-bookings.md)
* [The Online Booking Page](the-online-booking-page.md)
* [Cards on File](../../daily-operations/pos/cards-on-file.md)
* [Processing Credit Cards](../../daily-operations/pos/processing-credit-cards.md)
* [Balances and Deposits](../../daily-operations/pos/balances-and-deposits.md)
