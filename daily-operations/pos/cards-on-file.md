---
description: >-
  View, charge and remove a client's saved cards, including cards saved with
  Dejavoo Online or CardPointe, duplicate cards, card history and the safety
  check before charging a card.
icon: credit-card
---

# Cards on File

Saved cards let you charge a client without them presenting a card, for example for a balance, a no-show fee or a membership.

## View a client's saved cards

Open the client and expand **Cards on file**. Each card shows its brand, last four digits and when it was added.

To remove a card, click remove next to it and confirm. Cards saved through older versions of SimpleSpa can be removed in the same way.

## Duplicate cards

When the same card is saved again for a client with Stripe, for example from a booking deposit, a card request email or the POS, SimpleSpa keeps one copy and removes the extra one automatically. A card that is holding a deposit or paying a membership is never removed.

If a client already has the same card listed more than once, a bar above the list offers **Merge duplicates**. It shows which copy will be kept (the one charged most recently) before anything changes. Users with a view-only role can't merge cards.

## Card history

Press **History** on the Stripe cards panel to see the client's card payments with Stripe: date, amount, card and status, 50 at a time with **Load more**.

## Card requests

When a client adds a card from the link in the appointment email, it appears in **Messages** and you get a notification in SimpleSpa.

## Charge a saved card

At checkout, choose the saved card button for the card you want to charge. The charge always goes to the exact card shown on that button, even when the client has several cards saved.

## The card safety check

Before charging a saved card, SimpleSpa compares the client's email and phone with the details saved on the card's payment profile.

* Differences in capitals, spacing or country codes are ignored. For example, `+353 87…` and `087…` count as the same number.
* A warning only appears when both sides have contact details and they clearly don't match.
* If either side has no email or phone, no warning is shown.

{% hint style="warning" %}
If you see the warning, check you have the right client before continuing. It usually means the card was saved to a different client with a similar name.
{% endhint %}

## Cards saved with Dejavoo Online or CardPointe

If your location takes card-not-present payments with Dejavoo Online or CardPointe, cards are saved with that service, and the card details never reach SimpleSpa.

* **Dejavoo Online.** The client's card is saved on Dejavoo's secure page with a $0 card check, so nothing is charged. In the client's profile it shows as **Saved with Dejavoo Online**. In the POS, a **Card on file** button with the card brand and last four digits appears next to the Dejavoo Online button. If a charge is declined, you can send a pay link for another card instead.
* **CardPointe.** Tick the box to save the card in the CardPointe card window. The card is saved for the client and appears as a card on file button you can charge with one tap.
* **Online booking.** When a deposit or card is required to book online, the client's card is saved automatically.

{% hint style="warning" %}
Only charge a saved card for amounts the client has agreed to, such as a balance, a no-show fee or a membership.
{% endhint %}

{% hint style="info" %}
Our team sets up Dejavoo Online and CardPointe with you. Email [support@simplespa.com](mailto:support@simplespa.com) to get started.
{% endhint %}

## Related

* [Processing Credit Cards](processing-credit-cards.md)
* [Accepting Deposits for Bookings](../../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
* [Memberships](../packages/memberships.md)
