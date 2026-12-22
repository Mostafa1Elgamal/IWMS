# IWMS — Integrated Workshop Management System (Frontend)

[![CI](https://github.com/Mostafa1Elgamal/IWMS/actions/workflows/ci.yml/badge.svg)](https://github.com/Mostafa1Elgamal/IWMS/actions/workflows/ci.yml)

Dashboard UI for running a workshop end to end: job orders, inventory, sales and invoicing, accounting, employees and attendance — in one Arabic-friendly admin interface.

## Live demo

- **Live app:** https://iwms-wheat.vercel.app
- **API:** https://iwms-api.vercel.app

The live app opens on a sign-in screen; the API root returns a status response confirming it is running.

This repository is the **frontend**. The API lives in the companion [iwms-backend](https://github.com/Mostafa1Elgamal/iwms-backend) repository (Node.js/Express + MongoDB). The UI started from a Figma design bundle ([Workshop Manager Dashboard UI](https://www.figma.com/design/UvvSweUnAvZGagCeIW3EuN/Workshop-Manager-Dashboard-UI)) and was then wired to the real backend: JWT login, protected routes, and live API data.

## Modules

| Area | What it covers |
| --- | --- |
| Jobs | Job orders / job cards for workshop work |
| Inventory | Stock items and quantities |
| Sales | Customers, sales and invoices |
| Accounting | Financial pages and reports |
| People | Employees and attendance |
| Auth | Login with JWT session handling (`src/app/auth`, `src/app/api`) |

## Tech stack

- **React + TypeScript + Vite**
- **Tailwind CSS** with Radix UI components and Lucide icons
- **React Router** for navigation, **Axios** for API calls (JWT interceptor in `src/app/api/client.ts`)
- **Recharts** for dashboard charts, **React Hook Form** for forms

## Running locally

Prerequisites: Node.js 18+ and the [iwms-backend](https://github.com/Mostafa1Elgamal/iwms-backend) API running (default `http://localhost:5000`).

```bash
npm install
cp .env.example .env   # optional: only if the API is not on localhost:5000
npm run dev            # http://localhost:5173
```

Production build:

```bash
npm run build
```

## Configuration

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_API_BASE_URL` | `http://localhost:5000/api` | Base URL of the backend API (see `.env.example`) |

## CI

GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) installs dependencies and runs the production build on pushes and pull requests to `main`.

## Roadmap

- [x] Deployed demo (frontend + API), linked above
- [ ] Screenshots/GIFs of the main modules
- [ ] Component tests for the auth and jobs flows
- [ ] Normalize module folder naming (`INVENTORYY/`, `JOBS/`)
