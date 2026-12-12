---
description: >-
  Add tips in the POS by percentage or amount, show an on-screen tip prompt,
  send a prompt to the terminal, or add a tip-only line item.
icon: hand-holding-heart
---

# Prompting and Collecting Tips

This page explains the ways to add and collect tips in the SimpleSpa POS.

## Tip menu

Press **+ Tip** in the POS to open the tip section. It includes:

* **Tip percentages:** Select the percentage of tip to apply.
* **Tip adjust (half-moon button):** Below the percentages. See [Tip adjust](prompting-and-collecting-tips.md#tip-adjust).
* **Terminal buttons:** If your terminal supports tip prompting, dedicated buttons send the tip prompt to the terminal.
* **Tip prompt (window button):** Shows an in-app tip prompt.

Tips are calculated and assigned per tippable item (services). You can also set any tip amount manually by entering it directly in the tip input area.

<figure><img src="https://my.simplespa.com/img/docs/pos-tip-section.webp" alt="The tip section: percentages, tip adjust (half-moon), your terminal and the tip prompt (window)"><figcaption><p>The tip section: percentages, tip adjust (half-moon), your terminal and the tip prompt (window)</p></figcaption></figure>

## Tip prompt

The POS can show an on-screen tip prompt with the cart total and the items being sold, plus large buttons for choosing the tip to apply. To open this prompt, press the window button in the tip section.

<figure><img src="https://my.simplespa.com/img/docs/pos-tip-prompt.webp" alt="The tip prompt the client sees"><figcaption><p>The tip prompt the client sees</p></figcaption></figure>

## Tips on card terminals

When you send the tip prompt to a card terminal, the tip is worked out on the services in the sale that can be tipped. Products, and services where **Clients can tip on this service** is unticked, are left out. If nothing in the sale can be tipped, the terminal skips the tip screen.

**Clover terminals:** when a sale has both products and services, the tip prompt shows the sale amount and works the tip out on the services only. If the client doesn't choose a tip, the terminal asks again.

## Tip adjust

If you need to collect a tip for a staff member/provider without selling a service or product, add a tip adjust line item to the cart. This is a zero-value item that you assign to a staff member, with the tip amount set underneath it.

1. Press the **half-moon** icon to add the tip adjust item.
2. Assign the staff member.
3. Set the tip amount directly.

In the example below, a tip adjust item has been added to the cart and the tip amount is set to 25.00.

<figure><img src="https://my.simplespa.com/img/docs/pos-tip-adjust.webp" alt="A Tip Adjust line in the cart"><figcaption><p>A Tip Adjust line in the cart</p></figcaption></figure>

## Related

* [Checkout Kiosk](../../appointments/checkout-kiosk.md)
* [Assigning Staff During Checkout](assigning-staff-during-checkout.md)
* [Processing Credit Cards](../processing-credit-cards.md)
