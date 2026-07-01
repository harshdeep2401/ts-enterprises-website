# T.S. Enterprises Website

Monorepo for a B2B catalogue, enquiry, and admin workflow platform for an industrial parts business.

The project is split into a customer-facing frontend, an admin workflow area, and a backend API. The first version focuses on browsing products, submitting enquiries, tracking orders, and giving admins a simple way to manage catalogue, leads, customers, payments, and order status.

## Tech Stack

- **Frontend:** Next.js, TypeScript
- **Backend:** Node.js, Express, TypeScript
- **Database:** PostgreSQL with Prisma
- **Images:** Cloudinary
- **Auth:** JWT/session-based auth planned
- **Deployment target:** Vercel for frontend, Railway for backend and database

## Repository Structure

```text
.
├── backend/        # Express API, Prisma schema, backend modules
├── frontend/       # Next.js app routes, frontend API helpers, UI code
├── docs/           # Planning, requirements, and technical reference docs
├── .env.example    # Example environment variable names only
├── package.json    # Root workspace scripts
└── README.md
```

## Current Status

This repository is in the initial scaffold stage.

- Frontend route structure is present.
- Backend module folders are present for auth, products, customers, leads, orders, payments, and uploads.
- Prisma is configured, but the database schema still needs to be designed.
- Most backend files are placeholders and will be implemented module by module.

## Getting Started

Install dependencies from the repository root:

```bash
npm install
```

Copy the example environment file and fill values locally:

```bash
cp .env.example backend/.env
```

Do not commit real environment files.

Run the frontend:

```bash
npm run dev:frontend
```

Run the backend:

```bash
npm run dev:backend
```

## Workspace Commands

```bash
npm run build
npm run lint
npm run typecheck
```

Backend-specific Prisma commands:

```bash
npm run prisma:generate --workspace=backend
npm run prisma:migrate --workspace=backend
```

## Environment Variables

Use `.env.example` for variable names only. Real values should live in local `.env` files or hosting provider environment variable dashboards.

## Security Notes

- Do not commit `.env`, `.env.local`, `.env.production`, API keys, tokens, database credentials, SSH keys, or private service credentials.
- Keep real secrets in Vercel, Railway, Cloudinary, or other provider dashboards.
- Use `.env.example` only for documenting required variable names.
- Review docs and mock data before publishing to make sure no private client/customer information is included.
