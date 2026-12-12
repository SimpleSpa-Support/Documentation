---
description: >-
  Add and edit clients, save a credit card on file, and merge duplicate client
  profiles.
icon: address-book
---

# Managing Clients

This page shows you how to add and edit clients, save a credit card on file, and merge duplicate client profiles.

## Adding Clients

To add a client, click **+ Client** at the top right of the **Clients** page. This opens the **Add Client** window.

<figure><img src="https://my.simplespa.com/img/docs/clients-list.webp" alt="The Clients page. The + Client button is at the top right."><figcaption><p>The Clients page. The + Client button is at the top right.</p></figcaption></figure>

<figure><img src="https://my.simplespa.com/img/docs/client-add.webp" alt="The Add Client window"><figcaption><p>The Add Client window</p></figcaption></figure>

The **Add Client** window has fields for contact details, address, birthday, notes and notification preferences. Use the **Check Duplicate** button to quickly check whether a client with the information you entered already exists.

## Editing Clients

To edit a client, click the pencil button on the right of that client's row. The client window opens on the **Edit** tab. The other tabs show the client's profile summary, files, images, notes, appointments, classes, transactions, packages and forms.

<figure><img src="https://my.simplespa.com/img/docs/client-edit.webp" alt="The client window, Edit tab"><figcaption><p>The client window, Edit tab</p></figcaption></figure>

## The client profile

The **Profile** tab shows a summary of the client: contact details, total sales, appointments, reliability (no-shows and cancellations), balance and loyalty points.

<figure><img src="https://my.simplespa.com/img/docs/client-profile.webp" alt="The client Profile tab"><figcaption><p>The client Profile tab</p></figcaption></figure>

## Adding a Credit Card

To save a credit card on file, your location must be connected to Stripe or CardPointe.

{% stepper %}
{% step %}
### Open your payment settings

Go to **Settings → Locations → (your location) → Payments**.
{% endstep %}

{% step %}
### Connect with Stripe

Connect Stripe, or contact us to set up CardPointe. Once connected, you can save cards in SimpleSpa.
{% endstep %}

{% step %}
### Add the card from the client

Edit the client. In the **Credit Card** box, choose **Stripe** or **CardPointe**, then click **+ Credit Card** (Stripe) or **Enter Manually** (CardPointe) and type the card.

<figure><img src="https://my.simplespa.com/img/docs/client-add-card.webp" alt="Adding a card with CardPointe"><figcaption><p>Adding a card with CardPointe</p></figcaption></figure>

<figure><img src="https://my.simplespa.com/img/docs/client-card-box.webp" alt="The Credit Card box in the Edit tab. Choose Stripe or CardPointe above it."><figcaption><p>The Credit Card box in the Edit tab. Choose Stripe or CardPointe above it.</p></figcaption></figure>
{% endstep %}
{% endstepper %}

## Merging

Client merging is run automatically by a job every 24 hours. You submit the merge from the **Clients** page, and the job completes it.

{% stepper %}
{% step %}
### Open the Clients page

Go to the **Clients** page.
{% endstep %}

{% step %}
### Click Merge

Click the **Merge** button (the arrows icon) in the buttons above the list.

<figure><img src="https://my.simplespa.com/img/docs/clients-toolbar.webp" alt="The list buttons: export, print and Merge"><figcaption><p>The list buttons: export, print and Merge</p></figcaption></figure>
{% endstep %}

{% step %}
### Follow the instructions

Follow the instructions that appear so the client profiles merge successfully.

<figure><img src="https://my.simplespa.com/img/docs/client-merge.webp" alt="The Merge window"><figcaption><p>The Merge window</p></figcaption></figure>
{% endstep %}
{% endstepper %}

To merge, the client profiles must match on:

1. First name and last name
2. Mobile number

{% hint style="info" %}
The older profile becomes the primary profile. If both profiles have notes, we recommend copying those notes over to both profiles.
{% endhint %}

## Related

* [Cards on File](../pos/cards-on-file.md)
* [Processing Credit Cards](../pos/processing-credit-cards.md)
