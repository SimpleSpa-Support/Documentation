---
description: >-
  Download your daily sales as journal entries and import them into QuickBooks
  Online, with no connection to set up.
icon: book
---

# QuickBooks Export

**Export to QuickBooks** turns your sales into journal entries you can import into QuickBooks Online. Each day becomes one journal entry: the money you took in, split into services, products, gift cards, sales tax and tips. Your accountant can check it like any other entry.

There's nothing to connect. You download a file and import it in QuickBooks.

{% hint style="info" %}
Available to Managers and Admins. The export covers the location you're working in.
{% endhint %}

## Export your sales

{% stepper %}
{% step %}
### Open the export

Go to **Reports → Revenue** and click **QuickBooks** at the top of the report.
{% endstep %}

{% step %}
### Dates

Under **Which days should we send?**, choose the first and last day, then click **Next**. Days with no sales are left out.
{% endstep %}

{% step %}
### Accounts

Under **Match your QuickBooks accounts**, type each account exactly as it is in your QuickBooks **Chart of accounts**. For a sub-account, write **Parent:Sub**. Not sure? Ask your accountant.

* **Journal number starts with:** journal numbers look like `SS-20261211`, so the same day can't be imported twice. If several locations share one QuickBooks company, give each location its own start, such as `SS1` and `SS2`.
* **Date format:** MM/DD/YYYY, DD/MM/YYYY or YYYY-MM-DD.

SimpleSpa remembers your choices on this computer. **Reset to the usual QuickBooks names** puts the default account names back.
{% endstep %}

{% step %}
### Download

You get one file per month, because QuickBooks takes up to 1,000 rows per file. Click each month to download it.
{% endstep %}
{% endstepper %}

## Import into QuickBooks Online

1. Make sure every account you typed exists in your **Chart of accounts**. Add any that don't.
2. Click **Settings → Import data → Journal entries**.
3. Click **Browse** and pick the file you downloaded.
4. Match the columns (they have the same names) and choose the date format you picked in SimpleSpa.
5. Click **Start import**.

{% hint style="warning" %}
* If you use account numbers in QuickBooks, turn them off while importing (**Settings › Advanced › Chart of accounts**).
* Refunds are booked on the day of the original sale, so import each month once it's over.
* Card deposits reach your bank after fees. Record the fee when you match the deposit.
{% endhint %}

## Default account names

| Account                     | Used for                                                                                |
| --------------------------- | --------------------------------------------------------------------------------------- |
| **Payments to deposit**     | The money you took in: cash, card, check and other payments                             |
| **Gift card liability**     | Gift cards sold and gift cards used. The business owes this until the card is used.     |
| **Client prepayments**      | Client account balances used to pay                                                     |
| **Discounts given**         | Discounts on sales                                                                      |
| **Services**                | Service sales. Packages and memberships go here too, unless you choose another account. |
| **Sales of Product Income** | Product sales                                                                           |
| **Sales tax payable**       | Sales tax collected                                                                     |
| **Tips payable**            | Tips, until they're paid to staff                                                       |
| **Donations payable**       | Donations collected at checkout                                                         |
| **Other income**            | Anything else sold                                                                      |
| **SimpleSpa adjustments**   | Small differences, so every day's entry balances                                        |

For prepaid packages, you can use income, or a liability like **Client prepayments** if your accountant prefers.

{% hint style="info" %}
Expenses and card processing fees aren't included in the export.
{% endhint %}

## Related

* [Revenue & Sales Reports](revenue-and-sales-reports.md)
* [Reports](./)
