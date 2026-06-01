# Kasher POS

Production-oriented offline-first desktop POS starter for a fast-food restaurant.

## Stack

- Electron desktop shell
- React + TypeScript renderer
- TailwindCSS v4 theme entry with custom design tokens
- Zustand for fast POS state
- React Query for repository-backed data reads
- Framer Motion for subtle UI transitions
- Realm schema and client foundation for local storage

## Current MVP

- RTL Arabic-first responsive app shell
- Desktop sidebar, product catalog workspace, and cart/order summary panel
- Tablet cart slide-over and compact sidebar
- Mobile bottom navigation and bottom-sheet cart
- Product categories, search, product grid, selected state
- Cart quantity controls, discount, tax calculation, payment modal
- Submit order with local persistence fallback
- Orders, kitchen display, products, inventory, customers, employees, reports, backup, and settings foundation screens
- Realm DB schema coverage for users, roles, permissions, categories, products, variants, add-ons, orders, order items, payments, customers, inventory, stock movements, suppliers, backups, settings, and activity logs

## Run

```bash
npm install
npm run dev
```

For browser-only UI work:

```bash
npm run dev:web
```

## Build Targets

Web build for Vercel:

```bash
npm run build:web
```

Desktop build:

```bash
npm run build:desktop
```

Windows installer:

```bash
npm run dist:win
```

See `docs/deployment-options.md` for the customer delivery options.

## Verification

The current project has been checked with:

```bash
npm install
npm run typecheck
npm run build
```

The production preview was opened locally and the core cashier flow was verified: product grid renders, a product can be added to the cart, tax totals update, and the payment modal opens.

## Notes

The Realm schema and client are in `src/renderer/database`. The MVP repositories use a browser-safe local persistence fallback so the renderer can be previewed without native Realm being available. The next production step is to move repository writes behind Electron IPC and let the main process own the Realm instance.
