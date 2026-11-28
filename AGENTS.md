# Repository Guidelines

## Stack

ShopLedger is a Node.js application using Express 4 and CommonJS modules. The UI is plain HTML, CSS, and browser JavaScript. The app stores records in `data/db.json`. Runtime dependencies are Express and body-parser.

## Module Map

- `server.js` starts the Express app; `config.js` contains shop and business settings.
- `routes/` contains the products, orders, customers, and reports API routers.
- `lib/` contains inventory, pricing, tax, coupon, order, ledger, invoice, report, date, and JSON-store logic.
- `public/` contains the browser UI and styles; `data/db.json` contains the local datastore.

## Commands

- `npm start` runs `node server.js` on `PORT` or port `3000`.
- `npm test` currently only prints an error and exits unsuccessfully; no test runner is configured.
- There is no build or lint command configured.

## Change Rules

- Before changing behavior, write characterization tests that capture the current behavior.
- Change only the module the ticket is about. Do not make unrelated cleanup or edits in other modules.
- Tests must never read or write `data/db.json`; use isolated in-memory fixtures instead.
- Do not add dependencies. Use the existing runtime and packages.
