---
description: >-
  Put a sale on a client's balance, use client credits, and collect deposits in
  the POS or through online booking.
icon: piggy-bank
---

# Balances & Deposits

This page explains how to record sales on a client's balance, apply credits and balances at checkout, and collect and find deposits.

## Balances

### Enabling balances

Go to **Settings → Locations → (your location) → Payments** and, under **Accepted at checkout**, add the payment option labeled **Balance**.

### Putting a cart on a client's balance

During checkout, select the **Balance** payment option. This puts the entire cart on the client's profile as a balance.

<figure><img src="https://my.simplespa.com/img/docs/pos-balance-method.webp" alt="The Balance payment option in the POS"><figcaption><p>The Balance payment option in the POS</p></figcaption></figure>

### Finding client balances

Clients with a balance or a credit are listed in two places: **Balances** in the Dashboard's Daily Report, and the **Clients** page, which you can sort by the balance on each client's profile:

* Amounts greater than 0 are credits.
* Amounts less than 0 are balances.

<figure><img src="https://my.simplespa.com/img/docs/balances-list.webp" alt="Clients with an open balance or a credit, from Balances in the Dashboard&#x27;s Daily Report"><figcaption><p>Clients with an open balance or a credit, from Balances in the Dashboard's Daily Report</p></figcaption></figure>

### Checking out with a client's credit or balance

When you add a client in the POS, or if the client is already filled in, SimpleSpa shows any credit or balance the client has.

<figure><img src="https://my.simplespa.com/img/docs/pos-apply-credit.webp" alt="Applying a client&#x27;s credit or balance as a line in the cart"><figcaption><p>Applying a client's credit or balance as a line in the cart</p></figcaption></figure>

* **Credits** can be applied toward a cart, which reduces the amount due.
* **Balances** can be applied to a cart as a new line item, so the client can pay off the balance.

## Deposits

### Online booking deposits

Clients can pay a deposit when they book online, for one service or several. To enable it, go to **Settings → Locations → (your location) → Online booking**, and in the **Deposits** card turn on **require payment** for online bookings and set the deposit as a percentage of the booking total. Stripe, PayPal, Dejavoo Online or CardPointe must be connected. See [Accepting Deposits for Bookings](../../reports-and-marketing/online-booking/accepting-deposits-for-bookings.md).

### Collecting a deposit in the POS

You can also capture deposits manually in the POS. This works best for single-service appointment bookings with a simple checkout. For example, a $10 deposit against a $20 receipt shows on both the receipt and the client's appointment.

{% hint style="warning" %}
Discounts cannot be applied when closing out a deposit. Tax is calculated during checkout.
{% endhint %}

<figure><img src="https://my.simplespa.com/img/docs/pos-deposit.webp" alt="Accept Deposit: $50 is charged now and $70 stays as a balance"><figcaption><p>Accept Deposit: $50 is charged now and $70 stays as a balance</p></figcaption></figure>

### Finding deposits

There are two places to find deposits in the system.

#### The client's appointment

If a deposit was captured online or in the POS, it shows on the client's appointment.

#### The Dashboard

In the Dashboard's Daily Report, **Open receipts** shows the total of receipts with money still owed, such as deposits. Click it to see the list, with how much each client has paid and what is left. Click **Pay** to collect the rest and close the receipt.

<figure><img src="../../.gitbook/assets/open-receipts.png" alt="The Open receipts window with the amount due and the amount already paid on each receipt"><figcaption><p>Open receipts, with what is still due and what is already paid</p></figcaption></figure>

For searching, filtering by age and closing a receipt without payment, see [Open receipts](../dashboard/viewing-transactions.md#open-receipts).

## Checking Out an Appointment With a Deposit

When you check out an appointment that has a deposit, the cart always reflects the appointment as it is now:

* If the service, price or staff member changed after the deposit was taken, checkout uses the current service and the remaining balance, so the amount due is always correct.
* If a client booked several appointments with separate deposits, every service appears at checkout.
* The final receipt always follows the appointment's current staff member, even if the deposit was taken under someone else.

### Deposit Under a Different Staff Member

If a deposit was taken under one staff member and the appointment has since moved to another, an amber **Deposit under different staff** banner appears when you open the sale.

{% stepper %}
{% step %}
### Review the deposit

Click **Review Receipt**. The deposit line opens with the appointment's current staff member already selected.
{% endstep %}

{% step %}
### Save

Save the change to move the deposit to the current staff member.
{% endstep %}
{% endstepper %}

{% hint style="info" %}
The banner never blocks the sale. You can dismiss it and continue checking out.
{% endhint %}
