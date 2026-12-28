---
icon: file-invoice
---

# Receipts and e-invoicing

Many countries now require every sale to be reported to the tax authority (e-invoicing, fiscal receipts). SimpleSpa does not talk to tax authorities itself. Instead, an e-invoicing app (yours, or a local provider's) reads each receipt through the API, sends it on, and stores the result back on the receipt. The e-invoice number and QR code then appear on the SimpleSpa receipt: on screen, when printed, and on the client's receipt link.

## How it fits together

1. Subscribe to the `sale.completed` and `sale.refunded` [webhooks](webhooks.md), or poll `GET /receipts`.
2. Send the receipt to the tax authority or your e-invoicing provider.
3. Store the outcome with `POST /receipts/{id}/einvoice`.

Sale webhooks normally arrive 1 to 2 minutes after the sale. If the number must be on the receipt the client is handed, the business can make the checkout wait for it, as described below.

## Wait for the number at checkout

Once an app that gets `sale.completed` and has the `einvoice:write` permission is connected, an admin finds **Tax authority receipts** in **Settings > Apps & API**, with one choice for each location:

| Choice                    | What happens                                                                                                                         |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| Off                       | Receipts still reach the app 1 to 2 minutes after the sale. Nobody is told when a number is missing                                  |
| Send receipts             | Same timing. The card lists receipts without an official number, and admins get an email when one is still missing after an hour     |
| Send and wait at checkout | The receipt is sent at once. The checkout waits up to 15 seconds for the number, so it is on the printed, emailed and shared receipt |

If the app does not answer in time, staff can print and share anyway, and the number is added to the receipt when it arrives. **Send again** sends a receipt to the app once more.

For developers: answer the webhook with `2xx` straight away, then store the result as soon as you have it. If your country asks for special wording when the tax authority can't be reached, send it as `outage_notice`. SimpleSpa keeps it for the location and prints it on receipts whose number is late.

## Scopes

| Scope            | Allows                                                           |
| ---------------- | ---------------------------------------------------------------- |
| `sales:read`     | `GET /receipts`, `GET /receipts/{id}` and the sale webhooks      |
| `clients:read`   | Adds the client's invoice details (`client.billing`) to receipts |
| `clients:write`  | Save a client's invoice details                                  |
| `einvoice:write` | `POST /receipts/{id}/einvoice`                                   |

## List receipts

```bash
curl "https://my.simplespa.com/api/v2/receipts?start_date=2026-12-01&end_date=2026-12-31" \
  -H "Authorization: Bearer sspa_live_..."
```

`start_date` and `end_date` are required (location dates, at most 366 days). Optional filters: `location_id`, `client_id`, `status` (`open`, `paid`, `partially_paid`, `refund`, `refunded`) and `number` (the printed receipt number). Results are oldest first and paged with `limit` and `cursor`.

## A receipt

```json
{
  "object": "receipt",
  "id": "rct_8Hn2Kd4Lp6Qr8St0",
  "number": "INV-2026-001042",
  "location_id": "loc_...",
  "issued_at": "2026-12-01T10:00:00+02:00",
  "refunded_at": null,
  "status": "paid",
  "refund_of": null,
  "refunded_by": null,
  "currency": "EUR",
  "currency_symbol": "€",
  "prices_include_tax": true,
  "seller": { "name": "Main St Spa", "tax_id": "EL123456789", "address": { "line1": "1 Main St", "city": "Athens", "region": null, "postal_code": "10557", "country": "GR" }, "phone": "+30 210 000", "email": "hello@mainst.example" },
  "client": { "id": "cli_...", "name": "Ann Alpha", "billing": { "company": "Alpha Studio Ltd", "tax_id": "EL998877665", "email": "accounts@alpha.example", "address": { "line1": "5 Side St", "line2": null, "city": "Athens", "region": null, "postal_code": "10558", "country": "GR" } } },
  "walk_in": false,
  "sold_by": "Maria",
  "lines": [
    { "sale_id": "sal_...", "type": "service", "description": "Deep Tissue", "item": { "object": "service", "id": "svc_..." }, "quantity": 1,
      "unit_price": { "amount": "70.00", "cents": 7000 }, "discount": { "amount": "0.00", "cents": 0 }, "tax_rate": 24,
      "tax": { "amount": "13.55", "cents": 1355 }, "net": { "amount": "56.45", "cents": 5645 }, "amount": { "amount": "70.00", "cents": 7000 } }
  ],
  "taxes": [ { "rate": 24, "net": { "amount": "56.45", "cents": 5645 }, "tax": { "amount": "13.55", "cents": 1355 } } ],
  "payments": [ { "type": "card", "amount": { "amount": "70.00", "cents": 7000 } } ],
  "totals": { "net": {"amount": "56.45", "cents": 5645}, "tax": {"amount": "13.55", "cents": 1355}, "discount": {"amount": "0.00", "cents": 0}, "tip": {"amount": "0.00", "cents": 0}, "total": {"amount": "70.00", "cents": 7000}, "paid": {"amount": "70.00", "cents": 7000}, "due": {"amount": "0.00", "cents": 0} },
  "receipt_url": "https://checkout.simplespa.com/invoice.php?print=false&rid=...",
  "einvoice": null
}
```

`currency` is the ISO 4217 code of the location's currency, or `null` when it is not known.

A refund creates a separate receipt with `status: "refund"`, negative amounts and `refund_of` pointing at the original; the original becomes `refunded`. A refund receipt keeps the original sale's time in `issued_at`; `refunded_at` says when the refund was made (`null` for refunds before 23 December 2026).

## Deposits and later payments

A deposit and the payment that settles it are on the same receipt, with the same `id`. You get `sale.completed` for each: first with `status: "partially_paid"`, then with `status: "paid"`. Store a result each time. The deposit's own number moves to `earlier` inside `einvoice`, and both numbers are shown on the receipt.

## Store the e-invoice result

```bash
curl https://my.simplespa.com/api/v2/receipts/rct_8Hn2Kd4Lp6Qr8St0/einvoice \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: einv-rct_8Hn2Kd4Lp6Qr8St0" \
  -d '{ "status": "issued", "number": "A-1001", "government_id": "400001234567890", "government_id_label": "MARK", "provider": "Example e-invoicing", "qr": "https://tax.example/check?sig=ABC", "pdf_url": "https://einv.example/a1001.pdf" }'
```

Use a different `Idempotency-Key` for each result you store, also when a deposit and its final payment share a receipt id.

| Field                 | Notes                                                                                                                                  |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `status`              | Required: `issued`, `pending`, `failed` or `canceled`                                                                                  |
| `number`              | Your e-invoice number (up to 80 characters)                                                                                            |
| `government_id`       | The id the tax authority gave, for example MARK (Greece) or CUFE (Colombia). An issued e-invoice needs a `number` or a `government_id` |
| `government_id_label` | What to call that id on the receipt, for example `MARK`                                                                                |
| `provider`            | Name of the e-invoicing service                                                                                                        |
| `qr`                  | Text or link to show as a QR code on the receipt (up to 1000 characters)                                                               |
| `pdf_url`             | An `https://` link to the official document                                                                                            |
| `message`             | For `pending` or `failed`: why                                                                                                         |
| `outage_notice`       | Wording to print on this location's receipts when a number is late (up to 300 characters). Kept for later receipts                     |

Only `issued` e-invoices are shown on the receipt. Sending again replaces the stored result. Once issued, an e-invoice can only be sent again as `issued` (a correction) or `canceled`; anything else gets `409 einvoice_issued`. Open (unpaid) receipts get `409 receipt_open`. Test keys check everything but store nothing.

Once a receipt has an official number, staff can no longer change its payment method. They refund it and make a new sale instead, so the tax record stays correct.

## Client invoice details

Business clients often need their company name and tax id on the invoice. Clients now have a `billing` object (`null` when empty), returned with `clients:read` and saved with `POST /clients` or `PATCH /clients/{id}`:

```json
{ "billing": { "company": "Alpha Studio Ltd", "tax_id": "EL998877665", "email": "accounts@alpha.example", "address": { "line1": "5 Side St", "city": "Athens", "postal_code": "10558", "country": "GR" } } }
```

Sending `billing` replaces all of it; send `"billing": null` to remove it. `country` is a 2-letter code. `tax_id` may contain letters, digits, spaces and `. / -`, and is stored in capitals.
