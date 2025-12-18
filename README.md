# PixelApps Draft

Draft front-end & documentation bundle for the internal **PixelApps** ecosystem by Pixel Solusindo. The folder contains static Tailwind proposals plus system-mapping notes for every internal department (core operations, warehouse, sales, account, marketing, store). Use this repo to review flows, print proposal-ready PDFs, or hand them to engineering for implementation.

## Repository Layout

```
/README.md                     → this file
/.htaccess                     → rewrite rules for Apache deployment
/index.html                    → landing hub that links to all modules
/core-management/              → technician & PM flow (HTML + TXT notes)
/warehouse-management/         → stock & warehouse flow (HTML)
/sales-dept/
  ├─ sales-team/               → sales app mapping (HTML + TXT)
  └─ account-management-team/  → government/strategic account flow (HTML + TXT)
/digitalAndMarketing/          → digital marketing platform (HTML + TXT)
/store-app/                    → store/POS operations (HTML + TXT)
```

Each HTML file is self-contained (Tailwind via CDN) and print-safe for proposal decks. Complementary `.txt` files expand on the architecture, hierarchy, or flow decisions behind the visuals.

## Module Highlights

### Core & Operations (`core-management/`)
- End-to-end mapping from Sales Order → Work Order → Project → Technician evidence.
- Separates Project SLA (PM-level) vs Worker SLA (per technician) with GPS/photo proofing.
- Text notes (`core.txt`, `Rapi.txt`) capture backlog items such as task calendars, assignment rules, and integration with warehouse movement events.

### Warehouse Management (`warehouse-management/`)
- Movement-ledger model for multi-store/multi-brand inventory, including project sites treated as virtual warehouses.
- Includes UI helpers (expand/collapse, print) for discussing ERD, stock snapshots, and audit policies.

### Sales Department (`sales-dept/`)
- `sales-team/` focuses on field sales, pipeline + SLA metrics, and SO creation as the single execution trigger.
- `account-management-team/` covers presales-driven workflows for government/strategic accounts, technical proposal hand-offs, and RAB ownership.

### Digital & Marketing (`digitalAndMarketing/`)
- Demand/brand/data engine that bridges content, paid channels, CRM funneling, and operations integration.
- Highlights lead capture, qualification, reporting, and campaign governance for B2B/B2C/B2B2C cases.

### Store App (`store-app/`)
- POS + store daily operations, shift control, daily close, and event-driven sync to Inventory Core.
- Text spec (`storeapp.txt`) doubles as a mini-PRD for backend/frontend separation, state management, and audit flow.

## Previewing the Drafts

1. Use any static server (e.g. `npx serve`, `python -m http.server`, or `php -S 0.0.0.0:8080`) from the `pixelappsDraft` folder.
2. Open `http://localhost:PORT/` to access the landing hub (`index.html`).
3. Navigate via the cards to each module; use the built-in **Print / Save PDF** buttons to export proposal-ready documents.

> Tip: The bundled `.htaccess` already enforces clean URLs, disables directory listing, and sends all unknown paths back to `index.html` when deploying under Apache.

## Contributing & Next Steps

- Keep modules self-contained (HTML + inline Tailwind) for portability during early stakeholder reviews.
- Update the accompanying `.txt` notes first whenever flow decisions change, then sync the visual HTML afterward.
- Future iterations can convert each module into a React/Vue micro-frontend or integrate directly with the production PixelApps stack.
