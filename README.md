# ShopLedger

ShopLedger is a small Node.js and Express point-of-sale app for a retail and wholesale shop. It provides product and inventory views, order checkout, customer Khata credit accounts and settlements, GST calculations, reports, and printable HTML invoices. Business data is stored in `data/db.json`.

## Requirements

- Node.js 22 or newer
- npm

## Project download

<!-- Replace the placeholder below with your Google Drive share link. -->

[![DOWNLOAD PROJECT ZIP FROM GOOGLE DRIVE](https://img.shields.io/badge/DOWNLOAD-PROJECT%20ZIP%20%E2%86%92%20GOOGLE%20DRIVE-1A73E8?style=for-the-badge&logo=googledrive&logoColor=white)](PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE)

**Download the ShopLedger project ZIP:** [Open the Google Drive download](PASTE_YOUR_GOOGLE_DRIVE_LINK_HERE)

## Run locally

From the directory containing `server.js`:

```powershell
npm install
npm start
```

The default port is `3190`. Open [http://localhost:3190](http://localhost:3190). To choose another port in PowerShell:

```powershell
$env:PORT = "3191"
npm start
```

Keep the terminal open while using the app. Stop the server with `Ctrl+C`.

## Tests

Run the built-in Node test runner:

```powershell
node --test
```

Tests use in-memory fixtures and do not require a database copy. The current `npm test` script is a placeholder; use `node --test`.

## Main areas

| Path | Responsibility |
| --- | --- |
| `server.js` | Express setup, static UI, API routers, printable invoice endpoint |
| `config.js` | Shop settings, GST/HSN slabs, coupons, inventory defaults, server port |
| `routes/` | Product, order, customer, and report APIs |
| `lib/` | Order, pricing, tax, coupon, inventory, ledger, date, report, and JSON-store logic |
| `public/` | Browser POS, order history, Khata, and audit screens |
| `data/db.json` | Local products, customers, orders, settlements, and audit log |
| `docs/architecture.svg` | Architecture overview and order-placement flow |

## Checkout and invoice calculations

Checkout totals are calculated in `lib/pricing.js`. HSN GST slabs are resolved by `lib/tax.js`; coupons are validated and calculated by `lib/coupons.js`. The printable invoice in `lib/invoice.js` uses the same pricing calculation so its subtotal, discount, tax split, and total stay aligned with checkout.

## Order history and Khata

Orders store dates as `DD/MM/YYYY`. `lib/dates.js` normalizes them to sortable calendar keys for filtering and newest-first ordering. Customer settlements are handled by `lib/ledger.js` and saved by `routes/customers.js`.

## Inventory and cancellation

Products and order line items identify products with `id`. Checkout validates sellable stock and deducts committed quantities. Cancelling an order restores those quantities to physical stock; a Khata order cancellation also reverses the customer debit.

## Known limitations

- `data/db.json` is a simple local JSON store, not a concurrent or transactional database.
- The admin key is currently hard-coded in `config.js`; do not expose this app to an untrusted network as configured.
- The `npm test` package script has not been wired to the built-in test runner.
