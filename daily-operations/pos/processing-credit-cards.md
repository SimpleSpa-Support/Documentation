---
description: >-
  Take card payments in the SimpleSpa POS with an integrated terminal, or
  without the card present with Stripe, Dejavoo Online or CardPointe.
---

# Processing Credit Cards

This page explains the ways to take credit card payments in SimpleSpa: an integrated POS terminal, and card-not-present payments with Stripe, Dejavoo Online or CardPointe.

## Integrated POS terminal

SimpleSpa has partnered with leading credit card processors\* in the US to offer you competitive rates for processing credit cards directly in our checkout and POS. SimpleSpa is certified to work with a wide range of POS terminals, so your business can accept the new EMV standard. [Contact us](https://www.simplespa.com/contact) to get a quote from our sales team for an integrated solution.

When you press the ![](https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2Fh1eqAWTN0FfIVSzeWmsG%2FUse%20Terminal.webp?alt=media\&token=fe7ca625-ecac-4442-b19b-4adabb2659cb) button, the payment is sent to your terminal automatically.

### Terminal manual sale override

**Dejavoo Spin:** To take a manual payment without recording it in SimpleSpa, follow these steps on your terminal:

1. Tap **TURN SPIN BYPASS ON**.
2. The terminal displays **CREDIT / SALE ... ENTER AMOUNT**.
3. Enter the dollar amount and press **OK**.
4. Insert the card.

**Clover:** On the Clover Terminal, Mini and Flex devices, you can run a manual transaction with the **Sale** app.

\* If you have connected your SimpleSpa account with Stripe, you can process credit card payments quickly and easily directly in SimpleSpa.

## Card-not-present payments

When the client isn't at the counter, for example for a phone booking, a no-show fee or a balance, you can take the payment without a terminal.

| Service            | How it works                                                                                                                                                                        |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stripe**         | Type the card in SimpleSpa's Stripe window, or charge a card on file. See [Stripe](processing-credit-cards.md#stripe) below.                                                        |
| **Dejavoo Online** | Press **Dejavoo Online** in the POS. Dejavoo's secure payment page opens and the card is typed there, never in SimpleSpa. When the client pays, the sale is recorded automatically. |
| **CardPointe**     | Type the card in the CardPointe card window, or charge a card on file. Tick the box to save the card for the client.                                                                |

* **Refunds.** Void or refund these payments from the receipt like any card payment. Before the batch settles the payment is voided; after it settles, it's refunded.
* **Cards on file.** Dejavoo Online and CardPointe can save a client's card so you can charge it later with one tap. See [Cards on File](cards-on-file.md).
* **Online booking and your online store** can take payments with the same services. See [Accepting Deposits for Bookings](../../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md).

{% hint style="info" %}
SimpleSpa is certified with Dejavoo, CardPointe, Stripe and PayPal. Our team sets each integration up with you. To get started, email [support@simplespa.com](mailto:support@simplespa.com).
{% endhint %}

## Stripe

Once your Stripe account is connected, **Credit Card** is selected automatically as the payment method when you complete an appointment or make a sale in the POS.

1. Press the ![](https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2FNLfcO1rbcZnADzSU5e5X%2FUse%20Stripe.webp?alt=media\&token=b5896c0a-c730-49f1-8285-cd270b61fd57) button. A new window opens.
2. Enter the card information for the transaction.

When the transaction is complete, the receipt shows both the Stripe transaction number and the customer ID. Depending on your Stripe settings, Stripe may also send your client a receipt confirming the payment. Funds become available according to your Stripe account.

{% hint style="info" %}
To use Stripe directly with SimpleSpa, we charge a transaction fee of 0.10USD or local currency, depending on where your Stripe account was created and the business's physical presence.
{% endhint %}

<figure><img src="https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2FMzohCdmGIzjUjw0zuSqZ%2FScreenshot%202024-07-04%20at%203.55.18%E2%80%AFPM.png?alt=media&#x26;token=309c5e59-3005-4813-99d7-645c8767f515" alt=""><figcaption><p>Capturing a credit card via the Stripe integration</p></figcaption></figure>

<figure><img src="https://695085455-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2Fa9tSKQ7Cexg8YEba5Evb%2Fuploads%2FQLOsrLgitCYuXhxhGC5q%2FScreenshot%202024-07-04%20at%204.06.35%E2%80%AFPM.png?alt=media&#x26;token=35c63a8c-e777-4920-a970-89b25e2b9e14" alt=""><figcaption><p>Using a card on file via the Stripe integration</p></figcaption></figure>

## Related

* [Cards on File](cards-on-file.md)
* [Accepting Deposits for Bookings](../../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md)
* [PCI Compliance](pci-compliance.md)
* [POS Terminal](../hardware/pos-terminal.md)
