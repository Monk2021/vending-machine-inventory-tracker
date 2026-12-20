# Changelog

All notable changes to Vending Machine Inventory Tracker, reconstructed from the
archived release packages. The earliest archived package is unnumbered (listed
here as 1.0); the next archived package is 1.9, so changes in the 1.0 → 1.9
entry may have landed across intermediate releases that were not archived.
Entries are by version number only.

## 2.3

- **Multi-provider AI assistant** — the assistant is no longer Gemini-only.
  Bring your own key for Google Gemini, OpenAI, Anthropic Claude, Groq,
  OpenRouter, or xAI Grok; multiple keys can be saved and tested in Settings.
- **Automatic model selection** — models are picked automatically, newest
  first, with a manual override; an optional "fastest answer" mode asks all
  configured AIs at once and uses the first reply.
- **Import history** — every vNetra report import, automatic pull, refill pull
  and document import is recorded (Sales → History, or Settings → Your data),
  including imports made before history was kept, and an import can be deleted
  from the history.
- **Assistant record access** — the assistant can list records across more
  collections (sales, purchases, loads, wastage, expenses, price changes,
  batches, imports), and its built-in manual now documents the app screen by
  screen and how the numbers work.

## 2.2

- **vNetra live connection** — optionally connect the machine directly
  (through your own Supabase Edge Function) so sales and refills are pulled
  automatically instead of importing report files by hand. Includes machine
  selection, coil/compartment mapping, automatic cost filling for pulled
  sales, machine-stock reconciliation against vNetra counts, and a setup
  wizard that generates the bridge function and lists the secrets to add.
  Disconnecting stops automatic pulls; everything already imported stays.

## 2.1

- **Agentic assistant** — the assistant gained tools: it can read your data
  (products, purchases, sales, expenses, wastage, insights, payback), navigate
  the app, and propose write actions (add/edit/delete products, purchases,
  sales, expenses and wastage, price and low-stock changes, exports and
  backups) as confirmation cards. Nothing is saved until you confirm.
- Assistant replies are formatted for phone reading (short paragraphs,
  Markdown), with a built-in manual describing how the app works.

## 2.0

- **Visual redesign** — "liquid glass" interface: a living colour field,
  glass surfaces and floating chrome, refraction effects, and cinematic
  count-up numbers.
- **Machine showcase** — the home screen shows your vending machine with
  products in their slots, counts sitting on the coils.

## 1.9

Changes since the earliest archived (1.0) package; see the note at the top.

- **Sync across devices (optional)** — bring your own Supabase project; every
  change appears on your other devices, and additional devices join with a
  link code. Each device keeps a full local copy, so the app still works
  offline.
- **vNetra report import** — import the vNetra Transactions Log (CSV or
  Excel): products, stock and sales are set up for you, product matching and
  per-piece costs are remembered between imports, overlapping reports are
  de-duplicated, paid-but-not-dispensed rows are not counted, and test vends
  are skipped. Refills, stock counts, price changes and gateway fees in the
  report are handled too.
- **Documents in the assistant** — attach or drag-and-drop a photo, PDF,
  Excel, CSV or text file; the assistant reads bills and machine reports into
  a summary card you confirm before anything is saved.
- **Product photos** — automatic background photo lookup for new and
  photo-less products (via your Gemini key, Indian shop/brand pages), plus
  pick-from-results, paste-an-image-link, upload, or remove. Photos are
  stored in IndexedDB.
- **In-app updates** — the app notices new versions and offers to update;
  `check.html` and `version.txt` support verifying a hosted deployment.
- **Sales refinements** — edit sales by day, refill history, price-change
  records, mixed-price handling, and stock-count reconciliation.
- **Redesign** — Inter/SF Pro typography (replacing Fraunces/Instrument
  Sans), iMessage-style assistant chat, and motion throughout.

## 1.0 (earliest archived package, unnumbered)

- Single-file, offline-first PWA (vanilla HTML/CSS/JS, service worker,
  web app manifest) that runs from one `index.html` with no build step.
- **Inventory** — products with cost price and MRP/selling price, machine
  stock vs storage stock, expiry tracking, low-stock and attention lists,
  restock list, product history.
- **Purchases** — multi-item purchase entry with landed per-piece cost,
  supplier tracking and supplier rate comparison.
- **Sales & machine loading** — record sales and refills with stepper lists;
  FIFO cost engine so margins use the actual batch cost.
- **Margins & insights** — profit/margin per product and period, margin
  ranking and trend, sales velocity, stock value split, and a payback card
  showing how long until the machine pays for itself.
- **Expenses & wastage** — expense categories and wastage/damage tracking.
- **AI assistant (optional)** — bring your own Gemini API key; type or
  photograph a bill and confirm the parsed entry before anything is saved,
  with undo.
- **Your data** — everything stored locally in the browser, JSON
  backup/restore, three automatic daily copies, CSV ledger and Excel
  workbook export, and sample data to explore with.
