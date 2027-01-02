# Ledger & Estimates

**A local-first accounting and estimating kit for small businesses: documents written in English, French and Spanish, an interface in 76 languages, no account, no subscription.**

**Live tool:** https://oviainc.github.io/ledger-estimate/

![Workflow: estimate, invoice, ledger, reports](assets/workflow.svg)

![Preview of the tool: estimate editor and profit-and-loss view side by side](assets/preview.svg)

## What we built

We built this kit for the two jobs every small business runs side by side: pricing the work before it starts, and knowing afterwards what the work actually made. Estimates and the ledger usually live in different tools, so the number quoted and the number earned drift apart. Here they share one record.

With this tool, we:

- Create an **estimate** for a saved client, with lines priced as quantity × rate, in minutes
- Apply **our own tax rates**, we define each tax ourselves, by name and rate, and apply it per line or once for the whole document, so the kit works wherever we work and never assumes a jurisdiction
- Move every estimate through a clear **status flow**, draft, sent, accepted, declined, so the list always shows what is still waiting on an answer
- Turn an accepted estimate into an **invoice in one click**, same lines, same taxes, no retyping
- Give every invoice a **due date**: a default payment term saved on the business record sets it when an estimate becomes an invoice, and any invoice's date can be set or cleared on its own row, so an invoice is only ever overdue against a date that was actually agreed
- **Post an invoice to the ledger** when the money is agreed: one entry per tax group, so the tax portion of every sale is exact on the record from the day it lands
- Keep a **simple ledger**: money in and money out, dated, against a chart of accounts we can edit, sensible defaults for income, expenses, assets, liabilities, and equity, and room to add our own
- Record the **tax portion inside each entry**, the note that explains it, and a receipt reference, so every line in the ledger can be traced back to its paper
- Set **recurring entries**, rent, retainers, subscriptions, and post every due occurrence in one click, each landing on its own date
- See **profit & loss by period**: pick the dates, and income and expenses read out by account, converted into our base currency, with the profit line at the bottom
- See **tax collected vs tax paid** for the same period, per tax, with the balance still owed, the number the tax line has to answer for
- See **account balances** across the whole chart, all time, in the base currency
- Keep **bills owed** on one list: every bill from a supplier, with their reference, the bill date, the date it is due, and the amount, posted to the ledger when the cost is agreed and marked paid when the money leaves, so what the business owes is read from the same record as what it is owed
- **Settle a bill in parts**: record each part payment as it leaves, with its date, and each supplier credit as it is granted, with the credit note reference, and the balance due drops at once, so a partly paid bill shows what is actually still owed, never the original total, and a bill is settled when its payments and credits together cover it
- See **supplier credits** in the reports: every credit recorded on a bill, totalled per currency with the count of credits and the bills they touch, so the year-end list of open credits is read from the record instead of rebuilt from supplier statements
- **Check every supplier balance against their statement**: record the date and the balance on the statement each supplier sent, in that statement's currency, and the kit works out what the bills say was owed to that supplier on that same date, from the bills and the part payments and credits recorded against them, and shows the difference, so a bill one side is missing, or a payment or a credit one side never recorded, stays visible until a later check clears it
- **Check every client balance against their confirmation**: record the date of the confirmation and the balance each client confirms they owed on that date, in the currency of the invoices, and the kit works out what the invoices say was owed by that client on that same date, counting an invoice paid after that date as still owed then, and shows the difference, so an invoice one side is missing, or a payment one side never recorded, stays visible until a later check clears it. Marking an invoice paid now stamps the date it was paid, so a later payment never rewrites a check already recorded
- See **payables aging** in the reports: every bill still owed placed by its due date, at the balance still due after its part payments and supplier credits, into the same buckets as the receivables, per currency, with bills carrying no due date totalled apart, and the dashboard counts the bills owed beside the open invoices
- See **bills by supplier** in the reports: every bill still open grouped by the supplier on it, per currency, with the open bill count, the balance still due after part payments and supplier credits, the overdue count, and the oldest due date, largest balance first, and a bill carrying no supplier counted apart, so the year-end supplier review starts with the largest suppliers and the ones already late, not with a pile of statements
- See **receivables aging** in the reports: every open invoice placed by its due date, not its invoice date, into not yet due, 1 to 30, 31 to 60, 61 to 90, and over 90 days past due, per currency, with invoices carrying no due date totalled apart, and the dashboard counts the overdue invoices beside the open total
- See **invoices by client** in the reports: every invoice still open grouped by the client on it, per currency, with the open invoice count, the balance still due, the overdue count, and the oldest due date, largest balance first, and an invoice carrying no client counted apart, so the year-end receivables review starts with the largest clients and the ones already late, not with the aging total
- See **open estimates by age** in the reports: every estimate still marked sent, and not yet past its valid-until date, grouped by the age of its sent date (the last 7 days, 8 to 14 days, 15 to 30 days, and over 30 days), with the oldest wait named and an estimate carrying no sent date counted apart, so the follow-up each one is due, a check in the first days, a useful word inside two weeks, a closing message after a month of silence, is read from the record itself
- See **estimates by client** in the reports: every estimate still marked sent, and not yet past its valid-until date, grouped by the client on it, per currency, with the open estimate count, the open value, and the oldest sent date, largest value first, then the longest wait, and an estimate carrying no client counted apart, so the weekly estimate review starts with the clients holding the largest and oldest decisions, not with the open total
- See **entries by month** in the reports: every ledger entry grouped by the calendar month of its date, per currency, with the entry count and its share of all entries, the money in, the money out, and the net for that month in that currency only, newest month first, and an entry carrying no usable date counted apart, so the monthly review compares month against month from the record itself, not from a total assembled by hand
- See **entries by weekday** in the reports: every ledger entry grouped by the weekday of its date, per currency, all seven weekdays always shown Monday to Sunday, with the entry count and its share of all entries, the money in, the money out, and the net for that weekday in that currency only, and an entry carrying no usable date counted apart, so the weekly review compares day against day from the record itself, not from a total assembled by hand
- See **entries by year** in the reports: every ledger entry grouped by the calendar year of its date, per currency, with the entry count and its share of all entries, the money in, the money out, and the net for that year in that currency only, newest year first, and an entry carrying no usable date counted apart, so the year-end review compares year against year from the record itself, not from a total assembled by hand
- See **estimate outcomes** in the reports: accepting or declining an estimate stamps the date of the decision, declining asks for the reason the client gave (price or budget, timing, another provider, scope, project cancelled, or none given), an estimate still marked sent past its valid-until date counts as expired apart from a stated decline, and the view reads out both conversion rates (among decided estimates, and among every estimate ever sent), the value conversion per currency, the average time to a decision, and the declines by reason, all from the record itself
- See the **cash outlook for the next 90 days**: starting from the book balance today, the open invoices placed by their due date and every recurring entry placed on its own date roll forward in three periods of 30 days, each period closing into the next, with the bills still owed placed by their due date, at their balance due, on the money-out side, the tightest closing named, and invoices or bills with no due date set or due past the 90 days totalled apart instead of placed on a date that was never agreed
- **Reconcile every account against its statement**: record the date and the balance on the bank, card, or processor statement (in the base currency), and the kit works out the book balance to that same date from the entries on record and shows the difference, so a balance that only matches the books is never mistaken for a balance that matches the statement, and any difference stays visible until a later reconciliation clears it
- Work in **several currencies** with a rate table we set ourselves: each document and entry keeps its own currency, and every total that mixes currencies is converted with our rates
- Print or save any estimate or invoice as a clean PDF from the browser
- Export the ledger and the documents as **CSV** for any spreadsheet, and export or import a **JSON backup** of everything
- **Import the Receipt to Sheet CSV** as expense entries: the sheet headings are read in English, French or Spanish, the totals row is skipped, and each receipt row lands as one money-out entry at its total, with its two tax columns kept as the tax portion, in the currency named on the row, or in the base currency when the row names none, and importing the same sheet twice adds nothing the second time
- **Re-importing a month adds only new receipts**: a row that already matches an entry on date, amount, tax portion, store and note is skipped, so the same month can come in again after new receipts are added and only the new ones land
- Open the kit for the first time and find a **fictional demo business already loaded**, plainly labelled as demo data, so every view shows real numbers before the first record exists; one click clears it and it never returns

## Who we built it for

Freelancers, trades, consultants, studios, and small service teams who quote work and keep their own books, especially teams who work with clients in more than one language and are tired of keeping the quote, the invoice, and the accounts in three different places.

## Languages, properly

The interface carries a **76-language picker**: English is the source, French and Spanish are hand-written in full, and the other languages run through the same translate flow as our site. The documents themselves stay written in **English, Français, and Español**. Each estimate and invoice also carries its own document language: a client who receives French documents gets a French estimate, even if we keep the books in English day to day. The interface and the document wording are written in each language, not passed through word-for-word machine translation.

## How the moat works

- **Your data accumulates here.** Every client we save, every estimate we send, and every entry we post makes the next month-end faster. That growing, structured history is a switching cost no blank spreadsheet can match.
- **Language depth is the niche.** Global accounting tools often add languages as a thin translation layer. We wrote the full workflow and the documents in English, French, and Spanish from the start, and the interface carries 76 languages.
- **The quote and the books share one record.** An estimate that converts in one click, and posts to the ledger grouped by its own taxes, ties the price promised to the money earned, a link separate tools never make.
- **The tax record compounds.** Every entry carries its tax portion, so the collected-vs-paid picture builds itself through the year instead of being reconstructed at the deadline.
- **The due dates compound too.** Every invoice carries the date its money was agreed for, so the aging view reads lateness from the record itself: which client is drifting, and by how much, is visible before the money goes stale, not reconstructed from memory at month-end.
- **The clients compound too.** Every invoice keeps the client it was sent to on the record, so the by-client view reads who owes what from the record itself: which client holds the largest open balance, which is already overdue, and since when, is visible before the year-end statement check begins, not reconstructed from the aging total.
- **The suppliers compound too.** Every bill keeps the supplier it came from on the record, so the by-supplier view reads who is owed what from the record itself: which supplier holds the largest open balance, which is already overdue, and since when, is visible before the year-end statement check begins, not reconstructed from a pile of supplier statements.
- **The bills owed compound too.** Every bill recorded stays on the list with its due date, so the payables aging and the money-out side of the outlook read lateness and timing from the record itself: which supplier is waiting, and by how long, is visible before a hold or a late fee arrives, not reconstructed from inboxes and statements at year-end.
- **The settlements compound too.** Every part payment and supplier credit stays on the bill it settled, so the balance still owed is read from the record itself: which supplier was paid in part, which credit was granted, and what is genuinely left to pay is visible before the year-end clean-up, not reconstructed from bank lines and credit notes in a folder.
- **The supplier checks compound too.** Every statement balance recorded stays beside the bills it was checked against, per supplier and per currency, so the year-end supplier check starts from the last agreed balance instead of from a pile of statements, and a difference one side still owes an answer for is carried forward in plain sight until it is found.
- **The client checks compound too.** Every confirmed balance recorded stays beside the invoices it was checked against, per client and per currency, so the year-end client check starts from the last agreed balance instead of from a pile of statements and replies, and a difference one side still owes an answer for is carried forward in plain sight until it is found.
- **The week is read back, not averaged.** Every entry keeps its date on the record, so the by-weekday view reads the shape of the week from the record itself: which weekday brings the money in, which weekday sends it out, and what each weekday keeps, per currency, is visible before the weekly review begins, not assembled by hand from a weekly total.
- **Years are read back, not totalled.** Every entry keeps its date on the record, so the by-year view reads the shape of the years from the record itself: which year brought the money in, which year spent it, and what each year kept, per currency, is visible before the year-end review begins, not assembled by hand from a lifetime total.
- **Time is read back, not totalled.** Every entry keeps its date on the record, so the by-month view reads the shape of the year from the record itself: which month brought the money in, which month spent it, and what each month kept, per currency, is visible before the monthly review begins, not assembled by hand from a period total.
- **The decisions compound too.** Every estimate keeps the client it was sent to on the record, so the by-client view reads who is holding what from the record itself: which client holds the largest open value, which has waited the longest, and since when, is visible before the weekly review begins, not reconstructed from sent mail.
- **The open waits compound too.** Every estimate still waiting keeps its sent date on the record, so the age view reads how long each one has waited from the record itself: which estimate is due a first check, which a useful word, and which a closing message is visible before the work is won by someone else, not reconstructed from inboxes at month-end.
- **The outcomes compound too.** Every estimate that ends leaves its ending on the record, the decision date and, on a decline, the reason the client gave, so the conversion picture sharpens with every estimate sent instead of being rebuilt from memory at year-end, and a decline with no reason recorded stays visible as exactly that.
- **The outlook compounds too.** The outlook is read from the due dates and recurring entries already on the record, so the tight period ahead is visible from the business's own numbers, and it sharpens every time an invoice is dated or a recurring entry is set, instead of being rebuilt from guesses at the moment the cash runs short.
- **The reconciliations compound too.** Every statement balance recorded stays on the account record beside the entries it was checked against, so the month-end tie-out starts from the last agreed balance instead of from memory, and an uncleared difference is carried forward in plain sight until it is found.
- **It embeds in the monthly workflow.** Estimating, invoicing, posting, and reading the month are not one-off tasks; they are the rhythm of running the business. A tool that sits in that rhythm stays.
- **Clients see it.** Every estimate and invoice a client receives came from here, counterparties discover the kit through the documents themselves.

## Local-first and private

There is no account and no server. Everything is stored only in the browser's local storage on the device where it is used. Nothing is sent anywhere. Export a backup regularly, and import it on another device whenever needed.

Multi-currency (USD, EUR, GBP, CAD, MXN, CHF, AUD) with a rate table and tax rates we set ourselves, we define our own numbers, so the kit works wherever we work.

## Use it

Open the tool, add the business details and our own tax rates once, save the first client, and send the first estimate. No sign-up step stands in the way.

## Licence

MIT, see `LICENSE`.
