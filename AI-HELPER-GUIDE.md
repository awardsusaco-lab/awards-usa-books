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

For leads you have **already emailed**, add three more columns after Source:
**Date emailed** (2026-11-30), **Subject**, and **Stage** (optional: New lead, Contacted,
Interested, Quote sent). With a date, the lead lands in **Contacted**, the email is logged on
their record, and the app's reply check watches for their answer. If the business is already
in Customers, the email is added to that record instead of making a new lead.
