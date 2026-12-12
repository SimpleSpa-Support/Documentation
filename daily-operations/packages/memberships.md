---
description: >-
  Create recurring memberships with packages, discounts and a payment profile,
  and manage client memberships.
icon: id-card
---

# Memberships

This page explains how to create, sell and manage recurring memberships.

Memberships are available if your account is connected with Stripe. Once your account is connected, a **Memberships** tab appears on the **Packages** page. A membership has two parts:

* The items that are credited (packages and a discount profile)
* The payment profile

## Creating your first Membership <a href="#first-memberships" id="first-memberships"></a>

{% stepper %}
{% step %}
### Add the packages and discount

Assign the packages to credit. Packages are credited each time a payment on this membership succeeds. You can also add a discount, which applies universally based on the discount profile you choose. Discount profiles are created on the **Discounts** page.

<figure><img src="https://my.simplespa.com/img/docs/membership-add.webp" alt="The Add Membership window after pressing + Membership"><figcaption><p>The Add Membership window after pressing + Membership</p></figcaption></figure>
{% endstep %}

{% step %}
### Create the payment profile

Click the membership in the list, then select the **Payment Profile** tab. It lists the existing profiles with their price, interval and plan. Press **+ Payment Profile** and set:

* **Method**: the processor that charges the membership (for example, Stripe).
* **Price**: the amount charged each billing period (frequency × interval).
* **Frequency**: how many intervals pass between charges.
* **Interval**: the unit for recurring charges. You can choose Daily, Weekly, Monthly or Yearly.

Examples:

* Price: $10, Frequency: Every 1, Interval: Month(s). The membership charges $10 every 1 month.
* Price: $10, Frequency: Every 6, Interval: Month(s). The membership charges $10 every 6 months.

{% hint style="warning" %}
- Payment profiles can't be edited. To change one, create a new profile.
- Clients subscribed to a payment profile/membership must still be cancelled, even if the profile has been deleted.
{% endhint %}

<figure><img src="https://my.simplespa.com/img/docs/membership-payment-profiles.webp" alt="The Payment Profile tab of a membership"><figcaption><p>The Payment Profile tab of a membership</p></figcaption></figure>

<figure><img src="https://my.simplespa.com/img/docs/membership-payment-profile-add.webp" alt="Adding a payment profile: method, price, frequency and interval"><figcaption><p>Adding a payment profile: method, price, frequency and interval</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Selling a Membership <a href="#viewing-client-memberships" id="viewing-client-memberships"></a>

Once you have created a membership, you sell it to clients in the POS from the **Memberships** tab, just like any other item in SimpleSpa (services, products, packages, gift certificates). Press **Select** on the membership you want to sell.

<figure><img src="https://my.simplespa.com/img/docs/pos-memberships-tab.webp" alt="The Memberships tab in the POS"><figcaption><p>The Memberships tab in the POS</p></figcaption></figure>

{% hint style="warning" %}
A common mistake is creating a membership for a single client (for example, "Jane Doe Membership") on the Memberships page. Memberships should be generic, for example:

* **Membership Name:** Monthly 60min Massage
* **Package to use:** Monthly 60min Massage, with an expiration of 1m or 2m so unused credits carry over if not used in the first month
* **Service to use:** 60min Massage
* **Price:** the price the membership is sold for. This overrides the service price and package price; only the membership price is used.
{% endhint %}

## Viewing Clients with Memberships <a href="#viewing-client-memberships" id="viewing-client-memberships"></a>

To see clients with standing memberships, go to the **Clients** page and click the **Clients / Memberships** tab. The cards at the top show your active members, monthly recurring revenue, past-due members, memberships that are canceling and cards that expire before the next renewal. Below them, filter by status (Active, Trialing, Past due, Canceling, Paused, Canceled, Scheduled), search by name, email or plan, filter by plan or renewal date, or press **Export CSV**. Press the arrow on a row to see its details and payment history.

You can also view memberships directly in the client profile, and pause or cancel them there if needed.

<figure><img src="https://my.simplespa.com/img/docs/clients-memberships.webp" alt="The Clients / Memberships tab on the Clients page"><figcaption><p>The Clients / Memberships tab on the Clients page</p></figcaption></figure>

## Pausing or Cancelling a Membership <a href="#pausing-client-memberships" id="pausing-client-memberships"></a>

Open the client's profile and find the membership card.

* **Pause:** press **Pause billing**. The client is not charged while the membership is paused. When you unpause it, billing resumes on the scheduled billing cycle. If a billing date passed while paused, the next billing cycle is charged when it resumes.
* **Cancel:** press **Cancel membership**. Cancelled memberships can't be restored and must be sold again in the POS.

## Membership Status in the Client Profile

Each membership in the client profile shows a status and a plain-language billing line, for example when the next payment is due.

| Status               | Meaning                                                     |
| -------------------- | ----------------------------------------------------------- |
| **Active**           | Billing normally.                                           |
| **Paused**           | Billing is paused until you resume it.                      |
| **Ends \[date]**     | Set to end on that date.                                    |
| **Payment failed**   | The last payment didn't go through. Check the card on file. |
| **Trial**            | In a free trial period.                                     |
| **Cancelled**        | No longer active.                                           |
| **Setup incomplete** | Setup wasn't finished, so billing hasn't started.           |

Use **Pause billing** or **Cancel membership** on the membership card.

{% hint style="warning" %}
**Cancel membership** takes effect immediately and can't be undone. To stop billing for a while, use **Pause billing** instead.
{% endhint %}

On the **Clients / Memberships** tab you can filter memberships by status, expand a row to see its payment history from your card processor, and cancel several memberships at once.
