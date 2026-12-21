# A1 Solar Solution Platform

Production-oriented TypeScript monorepo for **A1 Solar Solution**, combining a responsive public website, CRM, customer/staff portals, a versioned Express REST API, shared Zod validation contracts, and Supabase PostgreSQL migrations.

---

## Monorepo Architecture

```text
A1-solar-solution/
├── apps/
│   ├── web/               # React + Vite + TypeScript public site & portals
│   └── api/               # Express + TypeScript versioned REST API (/api/v1)
├── packages/
│   └── validation/        # Shared Zod schemas & request/response contracts
├── supabase/              # PostgreSQL migrations, RLS policies, and seed data
├── docs/                  # Architecture, security, Supabase setup & operations docs
├── tests/                 # Integration, RLS, and Playwright E2E test suites
└── package.json           # Root workspace scripts
```

---

## Tech Stack

- **Frontend (`apps/web`):** React, TypeScript, Vite, React Router, TanStack Query, React Hook Form, Zod, Recharts, Lucide React, Sonner
- **Backend (`apps/api`):** Node.js, Express, TypeScript, Zod, Helmet, CORS, Compression, Express Rate Limit, Morgan
- **Database & Auth:** Supabase (PostgreSQL, Auth, Storage, Row-Level Security)
- **Testing & Quality:** Vitest, Supertest, Playwright, ESLint, Prettier, TypeScript

---

## Quick Start

1. Copy `.env.example` to `.env` and fill in your Supabase project credentials:

```bash
cp .env.example .env
```

2. Install dependencies:

```bash
npm install
```

3. Run database migrations and seed data:

```bash
npm run db:migrate
npm run db:seed
```

4. Start the development servers:

```bash
npm run dev
```

- Web app: `http://localhost:5173`
- API server: `http://localhost:5000/api/v1`

> **Security Note:** Never expose `SUPABASE_SERVICE_ROLE_KEY` to the frontend (`apps/web`).

---

## Environment Variables

See [`.env.example`](.env.example) for the complete list. Key variables include:

| Variable | Scope | Purpose |
| :--- | :--- | :--- |
| `PORT` / `API_URL` | API | Express server port and base URL |
| `WEB_URL` | API / Web | Frontend origin for CORS |
| `SUPABASE_URL` / `SUPABASE_ANON_KEY` | API / Web | Supabase project URL and public anon key |
| `SUPABASE_SERVICE_ROLE_KEY` | API only | Server-side privileged Supabase access |
| `DATABASE_URL` / `DIRECT_URL` | DB | PostgreSQL connection strings |
| `VITE_API_URL` / `VITE_SUPABASE_URL` / `VITE_SUPABASE_ANON_KEY` | Web | Public client-side Vite environment variables |

---

## Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start web and API development servers concurrently |
| `npm run build` | Build all workspace packages and apps |
| `npm run lint` | Run ESLint across the workspace |
| `npm run typecheck` | Run TypeScript type checks |
| `npm run test` | Run unit tests (Vitest) |
| `npm run test:integration` | Run API integration tests |
| `npm run test:rls` | Verify Supabase Row-Level Security policies |
| `npm run test:e2e` | Run Playwright end-to-end tests |
| `npm run secret:scan` | Scan repository for exposed secrets |

---

## Documentation

For detailed setup, security, and architecture notes, start with [`docs/README.md`](docs/README.md), [`docs/SUPABASE_SETUP.md`](docs/SUPABASE_SETUP.md), and [`docs/SECURITY.md`](docs/SECURITY.md).
