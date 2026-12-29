# Duet inbox actions

This file lists every request your assistant (Duet) can put in the Google Sheet **"Awards USA – Duet inbox (for Duet)"**. The app reads the sheet's first tab when it opens and each time it syncs.

> This file is generated from the app's own action list (`DIN_ACTIONS` in `index.html`). The same table is written to the sheet's **Actions (read me)** tab, so the two always match. Regenerate it whenever an action changes.

## The sheet

| Column | What goes in it |
|---|---|
| Request ID | Any unique text, e.g. `duet-2026-12-16-001`. Each ID is used **once**. The app never applies the same ID twice, even if Status is cleared. |
| Date | The date the change is for (`YYYY-MM-DD`). Used as the record date when Details has no `date`. |
| Action | One of the actions below, e.g. `inventory.adjust`. |
| Details (JSON) | One JSON object with the fields for that action. Field names are the same as the app's data. |
| Status | Leave blank. The app fills it: `Applied`, `Waiting for Parker`, `Needs review`, `Failed`, `Rejected`, `Undone` or `Handled by Parker`. |
| Applied at | Filled by the app (ISO time). |
| Result | Filled by the app: a short summary (e.g. `GRA68 on hand 28 -> 4`) or the reason it wasn't applied. |

## How records are found

Any field that points at a record (`match`, `customerId`, `itemId`, `vendorId`, `invoiceId`, accounts such as `fromAcct` or `depositTo`, and line refs) can be the **App ID**, then the **invoice/estimate number**, then the **SKU**, then the **exact name**, not case sensitive. If nothing matches, or more than one record matches, the request is **not** applied: Status = `Needs review` with the reason. Use the App ID to be exact.

## What happens

- **Applies right away:** anything that only adds or edits a record.
- **Waits for Parker** (Status = `Waiting for Parker`; he approves or rejects it in the app under *From Duet*): any delete, void, emailing or sending anything to a customer, and any change dated in a closed period (*Books closed through* in the app) or in a sales-tax period that is already filed.
- **Needs review:** unknown action, bad JSON, unknown field, no match / more than one match, or a value that doesn't make sense. Fix the row and clear Status to try again (only requests that were never applied are retried).
- **Filled out by Parker:** he can open a `Needs review` request in the app, complete the form himself and save it. Status becomes `Applied` and Result ends with "(filled out by Parker)". `Handled by Parker` means he took care of it another way; don't send it again.
- **Failed:** something went wrong while applying. Nothing is left half-done.
- Every applied change is logged in the app with an **Undo**.

## Reading the books

- **`Awards USA – Duet snapshot.json`** (in Drive, updated a few seconds after each change): every product (App ID, name, SKU, on hand, reorder at, cost, price, supplier) and every open estimate and unpaid invoice with its lines.
- **`Awards USA Backups/`** folder: the full backup JSON, saved after changes.

## Actions

### `inventory.adjust`

Put in or take out stock (same as Took out / Put in).

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** itemId (App ID, SKU or name), qty (whole number, + puts in, - takes out), date, memo

Example Details:

```json
{
  "itemId": "GRA68",
  "qty": -2,
  "memo": "Used on bowling plaques"
}
```

### `product.add`

Add a product.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** name, sku, type, category, desc, price, cost, openQty, openDate, reorder, taxable, vendorId, notes, location, boxQty, incomeAcct, expenseAcct

Example Details:

```json
{
  "name": "Red alder plaque 6x8",
  "sku": "RA68",
  "type": "inventory",
  "price": 32,
  "cost": 11.5,
  "openQty": 10,
  "reorder": 4,
  "vendorId": "Example Supplier",
  "category": "Plaques"
}
```

### `product.edit`

Change a product. Only the fields you send change.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match + any of name, sku, type, category, desc, price, cost, openQty, openDate, reorder, taxable, vendorId, notes, location, boxQty, incomeAcct, expenseAcct

Example Details:

```json
{
  "match": "RA68",
  "price": 34,
  "reorder": 5
}
```

### `customer.add`

Add a customer or lead.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** name, contact, type, source, email, phone, address, billingAddress, status, stage, terms, taxable, taxRate, exemptNo, outOfState, oosState, noEmail, billingCc, contacts, payPref, payNote, know

Example Details:

```json
{
  "name": "Example Youth Soccer",
  "contact": "Jane Doe",
  "email": "jane@example.org",
  "phone": "303-555-0100",
  "type": "Club / league",
  "status": "lead",
  "stage": "new",
  "source": "Duet"
}
```

### `customer.edit`

Change a customer. Only the fields you send change.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match + any of name, contact, type, source, email, phone, address, billingAddress, status, stage, terms, taxable, taxRate, exemptNo, outOfState, oosState, noEmail, billingCc, contacts, payPref, payNote, know

Example Details:

```json
{
  "match": "Example Youth Soccer",
  "phone": "303-555-0199",
  "stage": "interested"
}
```

### `vendor.add`

Add a supplier (vendor).

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** name, contact, phone, email, terms, defaultAcct, address, website, contractor, w9, memo, contacts

Example Details:

```json
{
  "name": "Example Supplier",
  "email": "orders@example.com",
  "terms": "Net 30"
}
```

### `vendor.edit`

Change a supplier.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match + any of name, contact, phone, email, terms, defaultAcct, address, website, contractor, w9, memo, contacts

Example Details:

```json
{
  "match": "Example Supplier",
  "phone": "800-555-0100"
}
```

### `invoice.create`

Create an invoice. Prices, tax (the Lakewood rate for the invoice date, e.g. 8.58% from Jan 1, 2027, unless the customer is exempt or out of state), terms and the next invoice number fill in like the app.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** customerId, num, date, terms, due, po, neededBy, jobStatus, taxRate, memo, privNote, lines, payLink. lines: [{itemId or desc, qty, rate, taxable}]

Example Details:

```json
{
  "customerId": "Example Youth Soccer",
  "date": "2026-12-16",
  "lines": [
    {
      "itemId": "RA68",
      "qty": 12
    },
    {
      "desc": "Engraving setup",
      "qty": 1,
      "rate": 0,
      "taxable": false
    }
  ],
  "neededBy": "2027-01-10",
  "privNote": "Names in the email from Jane"
}
```

### `invoice.edit`

Change an invoice. Sending lines replaces all lines.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match (number or App ID) + any of customerId, num, date, terms, due, po, neededBy, jobStatus, taxRate, memo, privNote, lines, payLink

Example Details:

```json
{
  "match": "1012",
  "neededBy": "2027-01-12",
  "lines": [
    {
      "itemId": "RA68",
      "qty": 14
    }
  ]
}
```

### `estimate.create`

Create an estimate.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** customerId, num, date, terms, due, po, neededBy, taxRate, memo, privNote, lines, status. lines like invoice.create

Example Details:

```json
{
  "customerId": "Example Youth Soccer",
  "lines": [
    {
      "itemId": "RA68",
      "qty": 12
    }
  ],
  "neededBy": "2027-01-10"
}
```

### `estimate.edit`

Change an estimate.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match + any of customerId, num, date, terms, due, po, neededBy, taxRate, memo, privNote, lines, status

Example Details:

```json
{
  "match": "E1004",
  "status": "accepted"
}
```

### `payment.record`

Record a customer payment on one or more invoices.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** customerId, date, method, ref, depositTo, applied, tip, fee. applied: [{invoiceId (number or App ID), amount}]. depositTo defaults to checking.

Example Details:

```json
{
  "customerId": "Example Youth Soccer",
  "date": "2026-12-16",
  "method": "Check",
  "ref": "4417",
  "applied": [
    {
      "invoiceId": "1012",
      "amount": 250
    }
  ]
}
```

### `invoice.mark_paid`

Mark an invoice paid in full (records a payment for the open balance).

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match, date, method, ref, depositTo

Example Details:

```json
{
  "match": "1012",
  "date": "2026-12-16",
  "method": "Square",
  "ref": ""
}
```

### `bill.add`

Enter a bill from a supplier.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** vendorId, ref, date, terms, due, lines. lines: [{ref "i:<product>" or "a:<account>", qty, rate, memo}]

Example Details:

```json
{
  "vendorId": "Example Supplier",
  "date": "2026-12-16",
  "ref": "INV-5521",
  "terms": "Net 30",
  "lines": [
    {
      "ref": "i:RA68",
      "qty": 10,
      "rate": 11.5
    },
    {
      "ref": "a:Shipping",
      "qty": 1,
      "rate": 18
    }
  ]
}
```

### `bill.edit`

Change a bill.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** match (App ID) + any of vendorId, ref, date, terms, due, lines

Example Details:

```json
{
  "match": "<bill App ID>",
  "due": "2027-01-20"
}
```

### `card.charge`

Record a credit card charge.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** fromAcct (card; optional if you have one card), date, vendorId or payee, ref, lines [{ref, qty, rate, memo}] or amount + account + memo

Example Details:

```json
{
  "date": "2026-12-15",
  "payee": "Example Hardware",
  "account": "Shop supplies",
  "amount": 42.17,
  "memo": "Glue and tape"
}
```

### `expense.add`

Record a check, debit or cash expense.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** fromAcct (bank; defaults to checking), date, vendorId or payee, ref (check no.), lines or amount + account + memo

Example Details:

```json
{
  "fromAcct": "Business Checking (Navy Federal)",
  "date": "2026-12-15",
  "payee": "Example Office Store",
  "account": "Office supplies",
  "amount": 23.5
}
```

### `mileage.add`

Log a business drive.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** date, miles, to, purpose, round

Example Details:

```json
{
  "date": "2026-12-15",
  "miles": 18.4,
  "to": "Supplier pickup",
  "purpose": "Picked up plaques",
  "round": true
}
```

### `outreach.log`

Log an email Duet already sent (nothing is sent by the app).

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** customerId, subject, date, note

Example Details:

```json
{
  "customerId": "Example Youth Soccer",
  "subject": "Ideas for your spring awards",
  "date": "2026-12-16"
}
```

### `customer.note`

Add a note to a customer's timeline.

- **Applies:** Right away (waits if the date is in a closed/filed period)
- **Details fields:** customerId, text, kind (note or call)

Example Details:

```json
{
  "customerId": "Example Youth Soccer",
  "text": "Season ends March 8. Wants medals in gold."
}
```

### `invoice.void`

Void an invoice (keeps the number, sets it to $0). Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match, reason

Example Details:

```json
{
  "match": "1012",
  "reason": "Customer cancelled"
}
```

### `invoice.email`

Email an invoice to the customer. Waits for Parker, who sends it from the app.

- **Applies:** Waits for Parker
- **Details fields:** match, to, subject, body (optional; the app's normal email is used otherwise)

Example Details:

```json
{
  "match": "1012",
  "to": "jane@example.org",
  "subject": "Invoice #1012",
  "body": "Hi Jane, ..."
}
```

### `estimate.email`

Email an estimate. Waits for Parker, who sends it from the app.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "E1004"
}
```

### `email.send`

Send a plain email to a customer. Waits for Parker; sends with the usual undo countdown.

- **Applies:** Waits for Parker
- **Details fields:** customerId, to (defaults to the customer's email), subject, body

Example Details:

```json
{
  "customerId": "Example Youth Soccer",
  "to": "jane@example.org",
  "subject": "Your proof is ready",
  "body": "Hi Jane, ..."
}
```

### `product.delete`

Delete a product. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "RA68"
}
```

### `customer.delete`

Delete a customer. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "Example Youth Soccer"
}
```

### `vendor.delete`

Delete a vendor. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "Example Youth Soccer"
}
```

### `invoice.delete`

Delete a invoice. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "1012"
}
```

### `estimate.delete`

Delete a estimate. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "E1004"
}
```

### `payment.delete`

Delete a payment. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "<App ID>"
}
```

### `bill.delete`

Delete a bill. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "<App ID>"
}
```

### `expense.delete`

Delete a expense. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "<App ID>"
}
```

### `card.delete`

Delete a expense. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "<App ID>"
}
```

### `mileage.delete`

Delete a mileage trip. Waits for Parker.

- **Applies:** Waits for Parker
- **Details fields:** match

Example Details:

```json
{
  "match": "<App ID>"
}
```

## Example rows

| Request ID | Date | Action | Details (JSON) |
|---|---|---|---|
| duet-001 | 2026-12-16 | inventory.adjust | `{"itemId":"GRA68","qty":-2,"memo":"Used on bowling plaques"}` |
| duet-002 | 2026-12-16 | customer.note | `{"customerId":"Example Youth Soccer","text":"Season ends March 8"}` |
| duet-003 | 2026-12-16 | invoice.email | `{"match":"1012"}` (waits for Parker) |

All names in the examples are made up. No business data belongs in this repository.
