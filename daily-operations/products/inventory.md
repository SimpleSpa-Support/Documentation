---
description: Track stock for each product and record inventory purchases and adjustments.
icon: warehouse
---

# Inventory

This page explains how to add and remove stock for a product.

Each product can have its own inventory (the number of units in stock). For each inventory purchase you record, you can add the cost per unit and the date of purchase.

## Adding Inventory

When stock is turned on, you can set the initial inventory on hand for the product. To add more inventory after that:

{% stepper %}
{% step %}
### Open the purchase prompt

Edit the product and click **Record a purchase**, in the Edit tab or the Inventory Purchases tab.
{% endstep %}

{% step %}
### Choose a vendor

Search for the **Vendor** (or click **Add Vendor**), or click **adjustment** to record it as an adjustment with no vendor.
{% endstep %}

{% step %}
### Enter the quantity, cost and date

* **QTY**: the quantity is added to the existing quantity. A negative quantity reduces the existing quantity.
* **Cost per unit**: the cost of each new unit you are adding.
* **Date**: the date this inventory was added (for example, when you received the order).
{% endstep %}
{% endstepper %}

<figure><img src="https://my.simplespa.com/img/docs/product-record-purchase.webp" alt="Adding 10 items at $9.00 each"><figcaption><p>Adding 10 items at $9.00 each</p></figcaption></figure>

## Removing Inventory

1. Edit the product and click **Record a purchase**.
2. Click **adjustment**, enter a negative quantity, and pick a reason such as **Damaged** or **Expired** (optional).

<figure><img src="https://my.simplespa.com/img/docs/product-record-adjustment.webp" alt="Removing 10 items: adjustment, a quantity of -10 and the reason Damaged"><figcaption><p>Removing 10 items: adjustment, a quantity of -10 and the reason Damaged</p></figcaption></figure>

## Related

* [Orders](orders.md)
* [Vendors](vendors.md)
* [Fields and Products Settings](product-fields-and-settings.md)
