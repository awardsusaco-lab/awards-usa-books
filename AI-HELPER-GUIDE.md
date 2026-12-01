# Awards USA Books: guide for AI helpers (Duet, Claude, etc.)

This repo is the **code** for Parker's business app. It is public on GitHub Pages.
**None of Parker's business data lives here.** Customers, invoices and money stay on his
devices and in his own Google Drive. Keep it that way.

## Hard rules
1. **Never put customer names, emails, phone numbers, addresses, or any money amounts from
   his books into this repo.** That includes test data, examples and comments.
2. Never commit passwords, API keys or tokens.
3. Don't send emails or messages for Parker without his clear yes.
4. Test on a phone-size screen (iPhone) and a computer screen before he uploads anything.

## How the app is built
- `index.html` is the whole app (HTML + CSS + JavaScript in one file). `sw.js` is the offline
  cache. `manifest.webmanifest` and the icons make it installable.
- Pages live in `VIEWS.<name>`, button clicks in `ACT.<name>` (`data-act="name"`), and form saves
  in `FORMS.<name>` (`data-form="name"`).
- Data is in the `S` object (`S.customers`, `S.invoices`, `S.estimates`, `S.pos`, `S.expenses`, ...).
  Save with `put(collection, record)`.
- Customers have `status` (`lead`, `active`, `past`, `inactive`). Leads also have `stage`
  (`new`, `contacted`, `interested`, `quoted`, `won`, `lost`) and `source`.

## Every time you change index.html
- Change the `APP_BUILD = "..."` value to a new 10-character code.
- Change the `aub-...` value at the top of `sw.js` to the same code, or phones keep the old version.
- Parker uploads both files on GitHub and taps **Update now** in the app.

## Giving Parker new leads (no code change needed)
Add rows to his Google Sheet **"Awards USA – Leads inbox (for Duet)"** with the columns:
Business name, Contact person, Email, Phone, Type, Notes, Source.
The app pulls new rows into Customers → Pipeline → New lead.
Type is one of: School, Business, Club / league, Nonprofit, Government, Individual.
Outreach emails go to a named person, never "Dear team".

## Duet's customer list (read it before prospecting)
Google Sheet **"Awards USA – Customer list (for Duet)"** in Parker's Drive. The app rewrites it when it
opens and about 15 seconds after customers, estimates, invoices or payments change. Don't edit
these tabs, because your edits get overwritten:
- **Customers**: App ID, Name, Status (`lead`/`active`/`past`/`inactive`), Stage, Type, Source, contact
  info, invoice dates and totals, Open balance, Last touched, Latest note.
  **Skip anyone already in this list when prospecting.**
- **Estimates**, **Invoices**: one row each. **About**: last refresh time and app build.

To send changes back, add rows to the **Updates from Duet** tab and leave **Applied** blank:
| App ID | Customer name | Field | New value | Date | Applied |
- Field `stage`: `new`, `contacted`, `interested` or `quoted` (never `won`; an invoice sets that).
- Field `status`: `lead` or `inactive` only.
- Field `note`: free text. Start it with "Emailed …" to log it as an email.
- Use the App ID when you have it; otherwise the exact customer name.
The app fills in **Applied** with `yes <date>` or `skipped: <reason>`. It never changes money,
invoices, estimates or payments from this tab, and never deletes anything.
