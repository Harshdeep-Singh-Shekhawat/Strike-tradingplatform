# Strike — Consumer Trading Platform

A full-stack trading and portfolio management platform for Crypto, Stocks, and Real-World Assets (RWA).

- **Live App:** https://wallet-app-phi-rouge.vercel.app/
- **Backend API:** https://wallet-app-backend.netlify.app

## Features

- **Portfolio Overview:** Track invested amount, total portfolio value, returns, available cash, and asset allocation.
- **Multi-Asset Trading:** Trade Crypto, Stocks, and RWA with live market pricing (`yahoo-finance2`).
- **Watchlist & Price Alerts:** Monitor target assets and set price alerts.
- **Wallets & Transactions:** Manage cash balances and review activity.
- **Demo & Admin Access:** Built-in Demo User and Demo Admin sign-in options on the login screen.

## Architecture

- **Frontend (`/frontend`):** Next.js (App Router, TypeScript) deployed on **Vercel**.
- **Backend (`/backend`):** Express + Prisma ORM + PostgreSQL (**Neon**) deployed as a serverless function on **Netlify Functions** (`backend/netlify/functions/api.ts`).

## Environment Variables

### Frontend (Vercel)
- `NEXT_PUBLIC_API_URL` — Live backend URL (e.g. `https://wallet-app-backend.netlify.app`)

### Backend (Netlify)
- `DATABASE_URL` — Neon PostgreSQL connection string
- `JWT_SECRET` — Secret key for signing JWT auth tokens
- `FRONTEND_URL` — Live frontend URL (e.g. `https://wallet-app-phi-rouge.vercel.app`)
- `BACKEND_URL` — Live backend URL (e.g. `https://wallet-app-backend.netlify.app`)
- `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` — *(Optional)* Google OAuth credentials

## Local Development

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend
cd frontend
npm install
npm run dev
```
