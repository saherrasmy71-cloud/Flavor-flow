# FlavorFlow

**FlavorFlow** is a full-stack food-delivery web application built for **CSE251 – Software Engineering**. It supports five roles (customer, restaurant owner, support agent, driver, admin) and implements functional requirements FR1–FR27.

- **Frontend:** responsive vanilla HTML / CSS / JavaScript (`public/`)
- **Backend:** ES-module REST API (`src/backend.mjs`)
- **Database:** SQLite locally, Cloudflare D1 when hosted (`drizzle/0000_flavorflow.sql`)
- **Tests:** automated end-to-end API test (`tests/api.test.mjs`)

> Academic prototype with demo data only. Payments, refunds and payouts are simulated. Do not enter real personal information.

## Team Members

| Name | Responsibility | Branch |
|------|----------------|--------|
| Saher Rasmy | FR1–FR4: restaurant discovery, orders, addresses, incoming orders | `saher-fr1-fr4` |
| Youssef Sheta | FR5–FR8: registration, login, password reset, profile | `youssef-fr5-fr8` |
| Loay Ali Mohmed | FR9–FR12: favorite restaurants, history, reorder, customer support | `loay-fr9-fr12` |
| Ahmed Yasser | FR13–FR16: payments, tracking, ratings, notifications | `ahmed-yasser-fr13-fr16` |
| Ismail Khaled | FR17–FR22: menus, search, cancellation, availability, group and flash deals | `ismail-fr17-fr22` |
| Ahmed Elsayed Megahed | FR23–FR27: driver, admin, reports, refund, receipt | `ahmed-elsayed-fr23-fr27` |

## How to Run

**Requirements:** [Node.js](https://nodejs.org) 22.13 or newer (24 recommended) and Git. No `npm install` is needed; there are no external dependencies.

1. Clone the repository:
   ```bash
   git clone https://github.com/saherrasmy71-cloud/Flavor-flow.git
   cd Flavor-flow
   ```
2. Start the app:
   ```bash
   npm start
   ```
3. Open **http://localhost:3000** in your browser and click a demo role.
   The local database `flavorflow.sqlite` is created and seeded automatically on first run.
4. Run the tests (uses a separate temporary database):
   ```bash
   npm test
   ```
5. Optional, build the deployable Worker bundle (output in `dist/server/index.js`):
   ```bash
   npm run build
   ```

## Demo Accounts

All accounts use the password `Flavor123!`.

| Role | Email |
|------|-------|
| Customer | customer@flavorflow.demo |
| Second customer | friend@flavorflow.demo |
| Restaurant | restaurant@flavorflow.demo |
| Support | support@flavorflow.demo |
| Driver | driver@flavorflow.demo |
| Admin | admin@flavorflow.demo |

The clickable prototype is also available at `/prototype`.

## Project Structure

```
public/        Responsive UI (index.html, style.css, app.js)
src/           backend.mjs: authorization, REST actions, SQL data access
drizzle/       Database schema
scripts/       local-server.mjs, build.mjs, inspect-db.mjs
tests/         api.test.mjs: end-to-end API checks
docs/          FR traceability and demo video script
```

See `docs/FR-TRACEABILITY.md` for how each functional requirement maps to the UI, API and data.

## Demonstration Limits

Card authorization, refunds and payouts are simulated records, not real money. Password reset shows a demo inbox link instead of sending email. Driver documents are fictional references. Nearest-driver matching uses stored demo coordinates, not live GPS. Do not deploy this to production with the shared demo accounts.
