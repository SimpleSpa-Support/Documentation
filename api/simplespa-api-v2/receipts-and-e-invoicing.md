---
icon: file-invoice
---

# Receipts and e-invoicing

Many countries now require every sale to be reported to the tax authority (e-invoicing, fiscal receipts). SimpleSpa does not talk to tax authorities itself. Instead, an e-invoicing app (yours, or a local provider's) reads each receipt through the API, sends it on, and stores the result back on the receipt. The e-invoice number and QR code then appear on the SimpleSpa receipt: on screen, when printed, and on the client's receipt link.

## How it fits together

1. Subscribe to the `sale.completed` and `sale.refunded` [webhooks](webhooks.md), or poll `GET /receipts`.
2. Send the receipt to the tax authority or your e-invoicing provider.
3. Store the outcome with `POST /receipts/{id}/einvoice`.

Sale webhooks arrive 1 to 2 minutes after the sale, so a receipt printed at the desk straight away may not show the e-invoice yet. Reprint it, or send the client the receipt link, once the e-invoice is stored.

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
  "status": "paid",
  "refund_of": null,
  "refunded_by": null,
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

A refund creates a separate receipt with `status: "refund"`, negative amounts and `refund_of` pointing at the original; the original becomes `refunded`.

## Store the e-invoice result

```bash
curl https://my.simplespa.com/api/v2/receipts/rct_8Hn2Kd4Lp6Qr8St0/einvoice \
  -H "Authorization: Bearer sspa_live_..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: einv-rct_8Hn2Kd4Lp6Qr8St0" \
  -d '{ "status": "issued", "number": "A-1001", "government_id": "400001234567890", "government_id_label": "MARK", "provider": "Example e-invoicing", "qr": "https://tax.example/check?sig=ABC", "pdf_url": "https://einv.example/a1001.pdf" }'
```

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

Only `issued` e-invoices are shown on the receipt. Sending again replaces the stored result. Once issued, an e-invoice can only be sent again as `issued` (a correction) or `canceled`; anything else gets `409 einvoice_issued`. Open (unpaid) receipts get `409 receipt_open`. Test keys check everything but store nothing.

## Client invoice details

Business clients often need their company name and tax id on the invoice. Clients now have a `billing` object (`null` when empty), returned with `clients:read` and saved with `POST /clients` or `PATCH /clients/{id}`:

```json
{ "billing": { "company": "Alpha Studio Ltd", "tax_id": "EL998877665", "email": "accounts@alpha.example", "address": { "line1": "5 Side St", "city": "Athens", "postal_code": "10558", "country": "GR" } } }
```

Sending `billing` replaces all of it; send `"billing": null` to remove it. `country` is a 2-letter code. `tax_id` may contain letters, digits, spaces and `. / -`, and is stored in capitals.
