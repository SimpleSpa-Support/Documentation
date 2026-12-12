---
description: >-
  How the Reconcile Drawer modal works, how expected cash is calculated, and how
  to read drawer entries.
icon: scale-balanced
---

# Cash Reconciliation

This guide explains how the **Reconcile Drawer** modal works in SimpleSpa, how expected cash is calculated, and how to read the entries.

***

## 📋 Overview

Cash drawer reconciliation lets you:

* Open and close your cash drawer
* Track cash amounts at opening and closing
* See how much cash should be on hand based on the day's transactions
* Identify cash overages or shortages

***

## 🔄 Drawer entry types

Each drawer action is logged as an entry. There are two entry types:

* **Opening Entry**
* **Closing Entry**

## How expected cash is calculated

SimpleSpa uses the most recent valid opening entry to work out how much cash you should have at closing.

Formula:

```
Expected Closing Cash = Opening Amount + Cash Received Today
```

If a closing entry exists after that opening, it is also displayed for comparison.

***

## 📘 Example entries

Here’s an example set of entries for one day:

```
[
  { "type": 0, "cash": "100.00", "date": "09:00", "activity_by": "manager" },
  { "type": 1, "cash": "150.00", "date": "15:00", "activity_by": "manager" }
]
```

In this example:

* Opening Cash: $100.00
* Cash Received Today: $50.00
* Expected Closing Cash: $150.00
* Actual Closing Cash: $150.00
* ✅ No difference

***

## 🧾 What the modal shows

When the modal opens, you’ll see:

1. **Opening Entry** — time, amount, notes, and user
2. **Closing Entry** _(if one exists)_ — the same details
3. **Expected Closing Cash** — calculated from today’s transactions
4. **Difference** — highlights any cash over or short

***

## 🔒 When is the drawer considered open?

SimpleSpa considers the drawer _open_ if:

* There is an opening entry, and
* No closing entry exists _after_ it

This controls whether the **Close Drawer** tab is enabled.

## Accessing the Reconciliation Modal

<figure><img src="https://my.simplespa.com/img/docs/daily-report-reconcile.webp" alt="Open reconciliation with the cash drawer button in the Daily Report on the Dashboard"><figcaption><p>Open reconciliation with the cash drawer button in the Daily Report on the Dashboard</p></figcaption></figure>

<figure><img src="https://my.simplespa.com/img/docs/cash-reconcile.webp" alt="Open or close the register with the opening or closing amount and any notes"><figcaption><p>Open or close the register with the opening or closing amount and any notes</p></figcaption></figure>

## Related

* [Viewing Transactions](viewing-transactions.md)
* [Cash drawer / Till](../hardware/cash-drawer-till.md)
