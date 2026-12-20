# Vending Machine Inventory Tracker

A single-file, offline-first PWA for running a smart vending machine business: track inventory, purchases, sales, margins and refills from your phone or laptop. Originally built for a real vending business in Jaipur, India; open-sourced as-is.

## Features

- **Inventory & stock** — products with cost price, MRP/selling price, machine stock vs storage stock, expiry tracking, low-stock awareness
- **Purchases** — record stock buys (quantity, total cost, supplier); per-piece cost and margins are calculated automatically
- **Sales** — manual entry plus **vNetra report import** (CSV/Excel transactions log) with de-duplication, test-vend skipping and product matching that is remembered between imports
- **Margins & reports** — profit/margin per product and per period, sales and refill history
- **Refills** — move stock from storage to machine and reconcile machine stock against machine reports
- **AI assistant (optional)** — bring your own Gemini API key; type or photograph a bill ("bought 24 protein bars for ₹1,200, MRP ₹80") and confirm the parsed entry before anything is saved. Also reads machine transaction reports (PDF/Excel/CSV)
- **Sync (optional)** — bring your own Supabase project to sync across devices; link devices with a code
- **Offline-first PWA** — installable on home screen, works fully offline, data lives in your browser (localStorage), with backups/export and automatic daily copies
- **Product photos** — optional lookup via your Gemini key, or upload your own

## Run it

No build step, no dependencies. Either:

- Open `index.html` directly in Chrome/Safari, or
- Serve the folder with any static host (Netlify, GitHub Pages, `python3 -m http.server`) to get PWA install + offline support via `sw.js` and `manifest.webmanifest`

## Privacy & keys

- No accounts, no tracking, no server of ours. Your data stays in your browser unless you enable sync.
- API keys (Gemini) and sync credentials (Supabase) are **entered by you in Settings and stored only on your device** — nothing is hardcoded in this repo. Never commit your keys or backups.
- If you enable the AI assistant, what you send goes to Google under their terms; on the free tier Google may use it to improve their products.

## Tech

Vanilla HTML/CSS/JavaScript in one `index.html` (~850 KB), service worker for offline caching, Web App Manifest for installability. Version is tracked in `version.txt`; `check.html` is an update-check page for hosted deployments.

## Licence

MIT — see [LICENSE](LICENSE).
