---
description: >-
  Put an iPad on the counter so clients see their cart, add a tip or donation,
  pay by QR code and see their loyalty points.
---

# Checkout Kiosk

Kiosk checkout turns a counter iPad into a client-facing screen. When you start a sale in the POS, the kiosk shows the client's cart. They can add a tip or a donation, pay with their phone by scanning a QR code, and see the loyalty points they earned. Staff never need to hand over their own device.

![The four kiosk screens: waiting, cart with tip and donation, scan to pay, and thank you with points](../../.gitbook/assets/kiosk-screens-light.webp)

{% hint style="info" %}
Kiosk checkout is included in the **Pro** and **Enterprise** plans. Open it from the tablet icon at the top of the dashboard.
{% endhint %}

***

## Overview

| Feature            | Details                                                                                                                   |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| **Device**         | Any iPad or tablet running Safari or Chrome                                                                               |
| **Connection**     | An internet connection (Wi-Fi is fine)                                                                                    |
| **Design**         | Light or dark, chosen when you set up the kiosk                                                                           |
| **Tips**           | 15%, 20%, 25%, a custom amount, or no tip                                                                                 |
| **Donations**      | Round up, $1, $5, $10 or another amount, when donations are turned on                                                     |
| **Payment**        | QR code with Stripe (card, Apple Pay, Google Pay and more), or your card terminal, cash or another payment taken by staff |
| **Loyalty points** | Points earned on the sale and the new balance, on the thank-you screen                                                    |

***

## How it works

{% stepper %}
{% step %}
### Staff build the sale

Add the client and their services or products in the POS. The kiosk changes from the waiting screen to the cart within a second or two.
{% endstep %}

{% step %}
### The client adds a tip or donation

The client chooses a tip, and a donation if you collect them. Their choice appears in the POS straight away.
{% endstep %}

{% step %}
### Staff take the payment

Start the payment in the POS. For a QR payment, the kiosk shows a code the client scans with their phone. For a terminal, cash or other payment, the kiosk asks the client to finish at the desk.
{% endstep %}

{% step %}
### Thank you

When the payment is complete, the kiosk thanks the client by name, shows any donation and the loyalty points they earned, then returns to the waiting screen.
{% endstep %}
{% endstepper %}

***

## Set up the kiosk

### 1. Open the kiosk setup window

Click the **tablet icon** at the top of the dashboard. The setup window shows:

* the **kiosk link** for your counter iPad, and a **QR code** you can scan with the iPad's camera,
* the **Light** or **Dark** design choice,
* which device the kiosk is locked to, with buttons to reset the lock or make a new link.

### 2. Choose light or dark

Pick the design that suits your space. The link and QR code update to match. You can change it later and open the new link on the iPad.

![The dark kiosk design: cart with tip and donation](../../.gitbook/assets/kiosk-cart-dark.webp)

### 3. Open the link on the iPad

On the counter iPad, scan the QR code with the camera or open the kiosk link in Safari.

{% hint style="success" %}
**Tip:** Add the kiosk to the iPad's home screen for a full-screen, app-like experience. In Safari, tap **Share › Add to Home Screen**.
{% endhint %}

The first device that opens the link is locked to it, so clients can't open the kiosk from their own phones.

{% hint style="info" %}
If your iPad uses a kiosk link from before December 2026, open the link from the setup window again to get the new light or dark design.
{% endhint %}

### 4. Run a test sale

1. In the POS, add a client and a service.
2. The kiosk shows the cart with the client's name and items.
3. Choose a tip on the kiosk and check that it appears in the POS.
4. Take the payment as usual.

***

## Kiosk screens

### Waiting

Shows your logo and business name while no sale is in progress. The kiosk returns here after every checkout.

### Cart, tip and donation

Shows the client's items and the total. When the sale includes services that can be tipped, the client can choose 15%, 20%, 25%, **No tip** or **Other tip amount**.

When donations are turned on for your location, the client can also add a donation: **Round up** (when the total has cents), $1, $5, $10 or another amount. Tapping a donation again removes it.

### Scan to pay

Shown when staff start a QR payment. The client scans the code with their phone camera and pays there. The screen shows the amount, a countdown and a **Cancel** button.

### Finish at the desk

Shown when staff take payment on a card terminal, in cash or another way.

### Thank you and points

Thanks the client by name and shows the amount paid and any donation. When the client earns loyalty points on the sale, the screen shows the points earned and their new balance. It returns to the waiting screen after a few seconds.

***

## Tips and donations stay in sync

* The client's tip appears in the POS tip field as they choose it.
* If a staff member types a tip in the POS, the kiosk can't overwrite it.
* If the client cancels a QR payment, the tip is reset so they can choose again.
* A donation added on the kiosk appears as a **Donation** line in the POS. Donations are never taxed, discounted or tipped.

{% hint style="info" %}
Donations are turned on by our team. Email [support@simplespa.com](mailto:support@simplespa.com) to collect donations for a charity or foundation.
{% endhint %}

***

## Lock and link controls

| Control        | When to use it                                                                               |
| -------------- | -------------------------------------------------------------------------------------------- |
| **Reset lock** | You replaced the iPad, or it moved to another network and the kiosk is now blocked           |
| **New link**   | The kiosk link was shared by mistake, or you want the old link to stop working straight away |

After you make a new link, open it again on the counter iPad.

***

## Frequently asked questions

**Can the client pay without staff?**\
Not yet. Staff always start the payment in the POS. The kiosk handles the tip, the donation and the QR payment screen.

**Does the kiosk work offline?**\
No. The kiosk needs an internet connection. It shows the waiting screen if the connection drops.

**Can I use an Android tablet or a computer?**\
Yes. The kiosk link works in any modern browser. On an iPad, **Add to Home Screen** gives the best full-screen experience.

**Can two locations share one iPad?**\
No. Each kiosk link belongs to one location and is locked to the first device that opens it.

**The kiosk is stuck on a payment screen after a cancelled sale.**\
It usually clears within a couple of seconds. If not, tap **Cancel** on the kiosk, or reload the page.

## Related

* [Check-In Kiosk](check-in-kiosk.md)
* [Prompting and Collecting Tips](../pos/common-checkouts-and-tutorial-walkthroughs/prompting-and-collecting-tips.md)
* [Processing Credit Cards](../pos/processing-credit-cards.md)
