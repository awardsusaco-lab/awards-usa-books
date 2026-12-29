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

## Books & Records folder (read this for accounting, tax or audit questions)
- The app writes the books as small CSV files into a Google Drive folder named **"Awards USA - Books and Records"** (made by the app, so it is in Parker's normal Drive).
- Start with `00 START HERE - README.txt`, then `00 Records checkup.txt`. `Lists/` holds customers, suppliers, products, chart of accounts. Each year folder (e.g. `2026/`) holds one file per topic: `01 Profit and loss by month`, `02 Balance sheet`, `03 Trial balance`, `04 General ledger`, invoices, payments, expenses (with receipt links), bills, bank lines, reconciliations, sales tax returns, mileage log, 1099s, owner draws, journal entries, POs.
- Open only the file you need. App IDs link rows across files.
- These files are **read-only output**. The app rewrites them (only the ones that changed) about a minute after any save. Never edit them to change the books, and never put customer data from them into the GitHub repo.
- Receipts, bill copies and exemption certificates live in `<year>/Receipts`, `<year>/Bill copies` and `Exemption certificates`; records store them as `receipts:[{id,name,at}]` (Drive file IDs).
- Code: `recFiles()` builds the file list, `REC.sync()` uploads changed files (hashes in localStorage `aub-rech`), `recCheckup()` is the audit checklist, `attachDoc(col, id, file)` attaches a receipt.

## iPhone look (CSS under "iPhone: look and feel like a built-in iOS app")
- Phone styles live in one `@media (max-width:860px)` block at the end of the main `<style>`; the `IOS` object at the end of the script runs the nav bar title, Back button, left-edge swipe back and swipe-down sheets. Keep new phone styling in that block.

## Out-of-state customers (sales tax)
- Set on the customer, not per product: `customer.outOfState` (true/false) and `customer.oosState` (e.g. "WY").
- When an invoice or estimate is saved for that customer, it gets `oos:"WY"` and `taxRate:0`; `invTotals()` charges no tax when `oos` is set. Old invoices keep the setting they were saved with.
- Returns: out-of-state sales go on DR 0100 Schedule A line 2 and the Lakewood "delivered outside Lakewood" deduction. Proof of shipping attaches to the invoice (Drive folder `<year>/Shipping proof`).

## Square payments, fees and tips
- A payment can carry `tip` (booked to the "Tips received" income account, id `a4095` unless an income account with "tip" in its name exists) and `fee` (card processing expense). Bank gets invoices + tip − fee.
- Sales → Payments → "Bring in Square payments" reads Square's **Transactions CSV** (Dashboard → Transactions → Export → Transactions CSV). Each row is matched to an invoice or an already-entered payment, and Parker confirms before saving. Imported payments store `sqId` (Square Payment ID) so re-importing the same file adds nothing.
- `S.company.sqCust` maps Square customer IDs to app customer IDs. Square sales with no invoice become a paid invoice under "Square sales (walk-in)" (or the matched customer).
- Don't put Square customer names or emails into the repo.

## Screenshots of the Navy Federal app (bank/card import)
- Banking accepts images as well as statements. `handleShots()` reads each picture with Tesseract.js (loaded on demand from jsDelivr), `shotParse()` turns the word positions into date / description / Navy Federal category / amount / running balance, and the rows go through the normal `stageImport()` review.
- Amounts are checked against Navy Federal's running balance; rows are flagged if they don't add up. Lines from screenshots carry `shot:true`, and a later statement line with the same amount within 3 days is treated as the same charge.
- `smartCat()` suggests categories (vendor history first, then merchant names, then the Navy Federal category). Bank rules and learned choices still win. Gas and car upkeep are never auto-filed when there's a mileage log for that year.
- Duplicates vs. repeats (`importCheck()`): a line is skipped as a duplicate only if the same account already has it (same running balance for screenshots, or same amount within 3 days when one side is a screenshot). Same store + same amount 20–40 days apart is a monthly repeat (kept, sorted like last time via `priorCat()`). Same store + amount within 7 days, or twice on one day, sets `dupWarn` and is never auto-sorted; "Not a double charge" clears it.
- Banking is for checking only. Everything about the credit card (paying it, statements, sorting charges, starting over) lives on the Credit card page (route `card`); `#/banking/<card id>` opens that page.
- Audit checkup items can be marked OK (`S.company.recOk[title] = detail`); they come back if the detail changes.
- "Start over since last payment" (`clearSheet()` / `cardClearRun()`): clears card lines, the charges sorted from them, and hand-typed card charges dated after the last card payment (`cardLastPaid()`). Payments and anything on or before the last payment are never touched. The removed records are kept in localStorage `aub-lastclear` for Undo.

## Credit card page (route `card`, `cardHubView()`)
- A statement = exactly the charges a payment covered. When a card payment is saved, the payment expense stores `ccCovers` (ids of the card-charge expenses it paid) and `ccCarry` (a "balance from before tracking" amount, posted as a journal with `ccCarryFor`). Everything not covered by a recorded payment is the **current statement**, whatever its date, so charges that were pending when Parker paid roll over by themselves.
- Paid statements are locked as soon as the payment is recorded. "Edit this statement" reopens the same checklist (`payBillForm(card, null, paymentId)`).
- Pay card bill (`payBillForm`, FORMS.payBill = `pbSave`): amount, date and paid from, then a checklist of charges. It pre-ticks charges on or before the date, and if Navy Federal's balance after the payment is known it leaves exactly those newest charges unticked. Save only works when the ticked total matches the payment and every ticked charge has a category. It pairs with Navy Federal's payment line and the checking withdrawal.
- Older payments without `ccCovers` are grouped automatically (`cardBlocks()`): charges up to the payment date, minus the newest ones that add up to Navy Federal's after-payment balance, or to the gap from the payment amount.
- Type in charges (`ccTypeForm`, FORMS.ccType = `ctSave`): phone-first rows with Store → Amount → Date → Category. A store fills its category from past card charges or learned choices, there's a duplicate warning, and a draft is kept in localStorage `aub-ctdraft`.
- "Start over" clears only the current statement. Imports never skip a charge because of a locked statement; anything new is simply uncovered.

## Pre-qualifying checklist (route `prequal`)
- Collection `prequals`: {customerId, name, org, phone, email, date, needByDate, notes, answers:{event, needby, budget, count, divisions, places, special, style, engraving, logo, shipping, billing, contact}}. The questions are in `PQ_Q`.
- Saving (FORMS.prequal = `pqSave`) finds or creates the customer (stage "interested"), adds a timeline note with the answers, then offers Start estimate / Start invoice (`pqStart`, which fills the private note and needed-by date).
- `pqPDF(rec, fillable)` draws the checklist with the logo. Fillable = AcroForm text fields named `pq_<key>` (MiniPDF `field()`); `pqFromPDF()` reads them back with pdf.js. `pqParseReply()` reads numbered answers out of a pasted email reply.
- The checklist email asks about budget and never mentions a quote. Keep it that way.

## Update 1209b: job lists, 3-step pre-qualifying, get to know them
- New collection `jobsheets` {customerId, title, needBy, docId ("e:<id>" estimate or "i:<id>" invoice), parts[{itemId,name,qty,price}], engraving, steps[{t,done}], notes, status "open"/"done"}. Page `#/jobsheets` (menu: Customers & sales → Job lists). Draft autosaves to localStorage `aub-jbdraft`.
- Make estimate / Make invoice turns parts into lines and links the new doc. "Job finished" posts `S.adjustments` only for inventory parts not already billed on the linked invoice.
- Pre-qualifying questions grouped by `PQ_STEP` into 3 steps (`PQ_STEPS` hold the phone script). Email picks the customer's next unfinished step; PDF attachment is optional (off). "Copy for a text" button. Imported replies merge into the customer's latest checklist.
- Customer `know` object {person,birthday,family,interests,work,likes,dates,remember}; private, never on documents. Home shows birthdays 7 days ahead and open job lists due within 7 days.

## Update 1211a: sales tax always defaults to 7.5%
- `custTax` now returns the Lakewood/company rate (7.5%) for every customer EXCEPT: marked out-of-state, or tax-exempt WITH an exemption number on file. A customer rate of 0 or a "tax-exempt" flag without a number (common on QuickBooks imports) no longer zeroes tax. `coRate` never returns 0 (falls back to 7.5).
- Ticking Taxable on a line while the rate is 0% sets the rate to the default. Notices under the totals (`txWarn`) explain exempt/no-number cases with a "Make this invoice tax-free" button (`txFree`), or "Charge 7.5% tax instead" (`txFix`) for exempt customers with a number.
- Saving an invoice or estimate is blocked while Taxable lines have a 0% rate (not out-of-state).

## Update 1216a: one Square deposit = several payments; how each customer pays
- `sqdForm(dep)` sheet ("Square deposit"): tick open invoices and/or recorded card payments that made up one bank deposit. `sqdGuess` pre-ticks the 1–4 item combination whose implied fee is closest to Square's 2.6% + 15¢ each. Fee is split per payment the same way (`sqdCalc`). Saves payments with `depGroup`, method Square, fee + feeAcct; links the bank line with `link.srcIds` (linkedKeys now understands srcIds). Undo removes created payments and restores edited ones.
- Entry points: Banking "To review" deposit rows ("Square deposit: pick the payments…" / "Several payments in one deposit…"), Sales → Payments "Split a Square deposit" (manual; when the bank line arrives later it offers "Match: Square deposit you split").
- `payPref(c)`: usual payment method learned from the customer's payments, or set by hand (`c.payPref`, `c.payNote`). Shown on the customer page ("💳 How they pay"), on the invoice form, and pre-fills Receive payment's method. Invoice email pay links put their usual method first.

## Update 1216b: pick invoices on the Invoices list for one Square deposit
- Sales → Invoices toolbar: "💳 Paid in one Square deposit" turns on picking mode (`UI.sqSel` Set). Rows become checkboxes (`ACT.sqPick`); a sticky bar shows count/total with Next.
- Next offers unmatched bank deposits that are a little smaller than the picked total (`sqBankDeps`), or "not in Banking yet" (manual amount). Opens `sqdForm(dep, preKeys)` with the picked invoices ticked.
- Home to-do lists Square payout deposits still waiting (opens `sqdOpen`).

## Update 1216c: Square deposit picking on the Home "Current invoices" board
- Board header button "💳 Paid in one Square deposit" turns on `UI.sqSel` picking: unpaid cards become tap-to-tick (`.bcard.bpick`, data-act sqPick), the "waiting on payment" column comes first, empty columns and stage pills hide, all stages show on phones. Fixed bar (`sqSelBar`) with Next → same flow as the Invoices list.

## Update 1216d: Duet inbox, Duet snapshot, low stock card
- `DIN` reads the sheet "Awards USA – Duet inbox (for Duet)" (first tab; columns Request ID, Date, Action, Details (JSON), Status, Applied at, Result) after every Google sync (30 s minimum gap) and on "Check now". The app creates the sheet itself (Settings → Duet → Set up the Duet inbox, or From Duet page) because its Google permission (drive.file) only sees files it made. The sheet gets an "Actions (read me)" tab built from `dinDocRows()`.
- Actions live in `DIN_ACTIONS` (each has doc, ex, fields, optional `hold`, and `plan(details, ctx)` that validates and returns `{dates, sales, run}`). ACTIONS.md is generated from the same list (`dinDocRows()`); regenerate it when actions change.
- Matching: `dinFind(col, value)` = App ID, then number (invoices/estimates/accounts), then SKU (items), then exact name; case-insensitive; 0 or 2+ matches = Needs review.
- Holds (Status "Waiting for Parker"): actions with `hold` (deletes, invoice.void, invoice.email, estimate.email, email.send) and any dated change on/before `S.company.closedThrough` or inside a filed sales-tax period (taxfilings with filedAt). Approve/Reject on #/duet (`dinDecide`).
- `duetlog` collection (id `dq-<request id>`): status applied/waiting/review/failed/rejected/undone, summary, `changes` [{col,id,before}] recorded by `dPut`/`dDel`. Applied/waiting/rejected/undone IDs are never run again; review/failed rows are retried if Duet clears Status. Undo restores `before` (or removes created records) and writes Status "Undone".
- Sheet write-backs that fail are queued in localStorage `aub-dinq` and flushed on the next run.
- `DSNAP` writes "Awards USA – Duet snapshot.json" to Drive ~12 s after changes to products, stock, estimates, invoices, payments, bills, customers, vendors: products (id, name, sku, type, onHand, reorderAt, low, cost, price, supplier), open estimates and unpaid invoices with lines. Full backups still go to "Awards USA Backups" (BK).
- Home: "🤖 From Duet" notice (last run; `aub-dinnote`) and "📦 Low stock" card (`isLow`). Product field relabeled "Reorder at".
- Invoices can be `voided` (lines moved to `voidLines`, total $0) via invoice.void.

## Update 1221a: sales tax by date (Lakewood 2027 increase)
- `S.company.taxSchedule` = [{from, parts, note}] (oldest first). `taxPartsOn(date)` / `coRate(date)` / `custTax(c, date)` give the rate in effect on a date; `partsFor(rate, date)` stores the matching parts on an invoice. `S.company.taxParts/taxRate` mirror today's entry (`taxRoll()` on Home render).
- One-time setup `taxSchedInit()` (flag `taxSched2027`): entry from 2000-01-01 = the parts in use (7.5%), entry from 2027-01-01 = same + West Metro Fire Protection District 0.75% + Front Range Passenger Rail District 0.33% (both state-collected, agency "dor") = 8.58% for Lakewood addresses.
- Invoice/estimate forms: changing the date (or opening a form whose standard rate doesn't match its date) switches between standard rates (`taxDateSync`); custom/out-of-state/exempt rates are left alone. Saving re-checks. `isStdRate` = any rate in the schedule (or 7.5), never saved as a customer's own rate (`rememberTaxRate(cid, rate, date)`).
- DR 0100 model uses the parts in effect for the period (`taxPartsOn(period.from)`) and has a new code "SPD" (special districts: fire, rail) next to State/RTD/CD/County. Lakewood return unchanged (city 3%).
- Settings → Company → "Rate changes by date" lists/edits entries (`taxSched` form). Home warns about 2027-dated invoices still at an old standard rate.

## Update 1222a: startup save guard, settings restore, print = PDF
- BUG FIXED (from 1221a): the tax-schedule setup ran on the first render, before `start()` loaded data, and `saveCompany` wrote default settings (and an empty local copy) every launch. Now `AUB_READY` is false until `start()` finishes; `localSaveRaw` defers until then (`AUB_PEND`), non-local `saveCompany` is ignored until ready, and the tax setup waits for `AUB_READY && S.accounts.length`. RULE: never call put/saveCompany from a view render or at script load.
- Settings → (and a Home warning when phone/address/invoice digits look reset): "Restore settings from a backup" (`setRestoreForm`) reads a backup .json and restores only `company` fields that are blank/default now (records untouched; nextInvoice/nextEstimate take the larger number).
- Print button (`ACT.printDoc`) now prints the same PDF as email/Save PDF (`docPDF`) through a hidden iframe; on iPhone/iPad it opens the PDF for Share → Print. Print CSS gets `@page letter portrait` and full-width doc as a backup for Ctrl+P.

## Update 1222b: settings protection (so the Dec 21 reset can't happen again)
- RULES for anyone changing this app: (1) never call put/remove/saveCompany from a VIEWS render function or at script load — only from user actions, timers, or after `AUB_READY`; (2) run the startup-safety test (seed data + custom settings, reload 3x, settings and records must be identical, `localStorage["aub-earlywrite"]` must stay empty) before every release.
- Early-write alarm: `put`/`saveCompany` before `AUB_READY` are blocked from storage and logged to `aub-earlywrite`.
- Settings history: every `saveCompany` that touches business settings (`CO_KEEP`) records a snapshot in the synced `cohist` collection (last 40, so it's inside every Drive backup) and in localStorage `aub-cohist` (last 20). Settings → Backups → "Settings history" restores any version (business settings only).
- Watchdog (`coCheck`, after start and every Google sync): compares current settings with the newest history entry from any device; if saved values went blank/default (or next invoice number went down) without a save, Home shows "Some settings changed by themselves" with "Put them back" / "I changed them".
- Drive backups: keep newest 4 + the first backup of each day for 30 days + one per month for 12 months + last 10 "(before update)" backups (~50 files). "Update now" makes a "(before update)" backup first (up to 9 s).

## Update 1223a: sync reliability
- `GSync.run`: join() → pull() → upload. `merge()` returns true when this device has anything the shared copy lacks, which marks it dirty so it re-uploads (heals two devices uploading at once). `seq` detects saves made during an upload; `again` reruns. Never set `dirty=false` without the seq check.
- `join()`: if more than one `awards-usa-books.json` exists in appDataFolder, all devices move to the oldest one and merge the others in (`aub-joined` remembers versions).
- Settings merge per key: `S.company._ts[key]` = time that key changed (set in saveCompany). Always change settings through `saveCompany(patch)`.
- `put`/`remove` times are always later than the version they replace (slow clocks).
- Checks every 25 s while visible, plus on focus/pageshow. Banner and `syncText()` say "not syncing" with the last sync time when the Google sign-in has expired (it lasts about an hour; there is no server to renew it silently). `syncLine()` on Home and Inventory has Sync now.
- Windows on the same computer share saves over BroadcastChannel "aub-books". `aub-jr` is a small journal of saves not yet in IndexedDB, replayed at load.
- Before release run test_safety (reload + instant-close) and test_sync2 (two devices on one fake Drive).

## Update 1229a: low stock links, Duet items open in the books, check numbers save
- Low stock card rows use `ACT.goItem` (resets Inventory filters, searches that item, highlights it; on phones also opens `stockSheet`). `data-href` only works on `<tr>`; other elements need `data-act`.
- `ACT.dinOpen(id)`: applied requests open the real record on its page (`dinOpenRec`, `dinRecOf`); review/failed/closed-period requests open the normal form prefilled by `dinFill` (nothing is saved until Save). Forms carry `data-dinfill`; the FORMS wrapper records changes (`DCAP`), marks the request applied and writes the sheet. New status "handled" (Mark handled). New actions need a `dinFill` branch and a `DIN_NAMEOF` label.
- BUG FIXED: `val(f, name)` returned "" when a form header field shared its name with line fields (check/ref no. on checks and bills). It now reads the header field.
- Detailed check form has "Print this check" (sets `toPrint`, then opens printChecksForm).

## Update 1229b: quick add a vendor from any vendor box
- Every `select[name=vendorId]` (and `data-mail-vend`) is a type-to-search picker. Typing a name that isn't listed shows an add row (`vqAdd`); with nothing typed, sheet forms show "+ Add a new vendor…" (`vqPanel`). New vendor selects named `vendorId` get this automatically.
- `vqCreate(name)` never makes a duplicate name. `vqDone` shows the strip with details and Undo; `vqCommit(f)` runs before every form save, so typed details aren't lost.
- Plain payee/store text boxes (datalists listed in `BOX`) get a floating "Add to my vendors" button (`.vq-chip`). Don't give it class `ss-list`: the picker cleanup removes those.
- FIXED: search pickers in a form restored after the app closed are rebuilt (`revive`).

## Update 1229c: printing rebuilt, dead email-rule button fixed
- `printPages(make, filename)` prints any MiniPDF document: `pdfPageSVG` redraws each PDF page as SVG in `#printRoot`, then `window.print()`. Don't print PDFs through a hidden iframe; Chrome can ignore it silently. If no `beforeprint` fires, `printHelp` offers the PDF.
- Used by `printDoc`, `printPO`, `pqPrint`, `stmtPrint` and checks (`checkOut`; iPhone still gets the check PDF because it adds its own margins).
- Width media queries must be `@media screen and (...)`. Paper is narrower than 860px, so without `screen` the phone layout prints.
- Statements are now PDFs (`statementPDF`). Reports print their dates (`.printonly`).
- `delRule` is bank rules, `delMailRule` is email rules. Keys in `ACT` must be unique: a duplicate silently replaces the first.

## Update 1229d: printouts always fill the page
- `.prpage` is sized to the paper (`100%` x `99.9vh`, SVG `meet`), never in inches. Fixed inches shrank when Chrome had a custom Scale saved, saved margins, or a wide browser add-on on the page.
- Test printing through Chrome's real print window with a printer that has margins, at Scale 60 and Margins Minimum. `page.pdf()` alone misses these.
