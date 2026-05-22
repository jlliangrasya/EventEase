# EventEase — Setup & Development Guide

---

## Current Prototype State

The existing codebase (`EventEase.html`) is a **single-file React prototype** that runs entirely in the browser. It uses:

- **React 18** loaded via CDN (no build step)
- **ReactDOM.createRoot** for rendering
- All scripts inlined via `<script>` tags
- Mock data in `data.js` (window.EE_DATA global)
- CSS variables in `styles.css`

This is suitable for design review and stakeholder demos, but **not for production**. The following sections cover migrating to a production-ready stack.

---

## Recommended Tech Stack

### Frontend
| Layer | Choice | Rationale |
|-------|--------|-----------|
| Framework | React 18 | Already used in prototype |
| Build tool | Vite | Fast HMR, ESM-native, easy setup |
| Routing | React Router v6 | File-based routes match screen structure |
| State management | Zustand or Jotai | Lightweight, no boilerplate |
| Styling | CSS Modules + existing CSS variables | Preserve design system |
| Forms | React Hook Form | Lightweight, validates naturally |
| Drag-and-drop | @dnd-kit/core | Modern, accessible, works for seating + rundown |
| PDF generation | react-pdf/renderer | Program card PDF export |
| Date handling | date-fns | Lightweight, tree-shakable |
| HTTP client | axios or fetch | Supplier API calls |

### Backend
| Layer | Choice | Notes |
|-------|--------|-------|
| Runtime | Node.js (Express) or Python (FastAPI) | Either works; FastAPI preferred for ML features |
| Database | PostgreSQL | Relational, suits the data model |
| ORM | Prisma (Node) or SQLAlchemy (Python) | Type-safe queries |
| Auth | Clerk or Auth0 | Managed auth with role support |
| File storage | AWS S3 or Cloudflare R2 | Portfolio photos, PDF outputs |
| Email | Resend or SendGrid | Invitation emails, notifications |
| Real-time | Pusher or Supabase Realtime | Messages, notifications |
| PDF export | Puppeteer (server-side) | Digital program PDF |

### Infrastructure
| Service | Choice |
|---------|--------|
| Hosting | Vercel (frontend) + Railway or Render (backend) |
| CDN | Cloudflare |
| Database | Supabase (managed Postgres) or PlanetScale |
| Monitoring | Sentry |

---

## Project Structure (Production)

```
eventease/
├── apps/
│   ├── web/                          # React frontend (Vite)
│   │   ├── src/
│   │   │   ├── app/                  # App shell, router
│   │   │   │   ├── App.tsx
│   │   │   │   └── router.tsx
│   │   │   ├── portals/
│   │   │   │   ├── client/           # Client portal screens
│   │   │   │   │   ├── Dashboard/
│   │   │   │   │   ├── Checklist/
│   │   │   │   │   ├── Theme/
│   │   │   │   │   ├── Program/
│   │   │   │   │   ├── Print/
│   │   │   │   │   ├── Guests/
│   │   │   │   │   ├── Seating/
│   │   │   │   │   ├── Suppliers/
│   │   │   │   │   ├── Budget/
│   │   │   │   │   └── Messages/
│   │   │   │   └── supplier/         # Supplier portal screens
│   │   │   │       ├── Dashboard/
│   │   │   │       ├── Inquiries/
│   │   │   │       ├── Clients/
│   │   │   │       ├── Contracts/
│   │   │   │       ├── Calendar/
│   │   │   │       ├── Portfolio/
│   │   │   │       ├── Reviews/
│   │   │   │       └── Profile/
│   │   │   ├── onboarding/           # Onboarding wizard
│   │   │   ├── components/           # Shared UI primitives
│   │   │   │   ├── ui/               # Base components (Button, Card, Avatar...)
│   │   │   │   ├── layout/           # Sidebar, TopNav, PageHead
│   │   │   │   └── domain/           # Domain components (SupplierCard, BudgetBar...)
│   │   │   ├── hooks/                # Custom React hooks
│   │   │   ├── stores/               # Zustand stores
│   │   │   ├── api/                  # API client functions
│   │   │   ├── theme/                # Design tokens, applyTheme()
│   │   │   ├── types/                # TypeScript types (mirrors data model)
│   │   │   └── utils/                # Formatters (peso, dates, etc.)
│   │   ├── public/
│   │   ├── index.html
│   │   ├── vite.config.ts
│   │   └── package.json
│   │
│   └── api/                          # Backend API
│       ├── src/
│       │   ├── routes/
│       │   │   ├── auth.ts
│       │   │   ├── events.ts
│       │   │   ├── checklist.ts
│       │   │   ├── rundown.ts
│       │   │   ├── guests.ts
│       │   │   ├── budget.ts
│       │   │   ├── seating.ts
│       │   │   ├── suppliers.ts
│       │   │   ├── messages.ts
│       │   │   └── supplier/
│       │   │       ├── inquiries.ts
│       │   │       ├── contracts.ts
│       │   │       ├── portfolio.ts
│       │   │       └── profile.ts
│       │   ├── middleware/
│       │   ├── db/
│       │   │   ├── schema.prisma
│       │   │   └── seed.ts
│       │   └── services/
│       │       ├── pdf.ts            # Digital program PDF generation
│       │       ├── email.ts          # Invitation emails
│       │       └── storage.ts        # File uploads
│       └── package.json
│
├── packages/
│   ├── types/                        # Shared TypeScript types
│   └── theme/                        # Shared design tokens
│
├── turbo.json                        # Turborepo config
└── package.json
```

---

## Frontend Setup (Vite + React)

### Install

```bash
npm create vite@latest eventease-web -- --template react-ts
cd eventease-web
npm install
```

### Key Dependencies

```bash
# Routing
npm install react-router-dom

# State
npm install zustand

# Forms
npm install react-hook-form

# Drag and drop (seating + rundown)
npm install @dnd-kit/core @dnd-kit/sortable @dnd-kit/utilities

# Date utilities
npm install date-fns

# Icons (or keep custom SVG library from prototype)
npm install lucide-react

# PDF
npm install @react-pdf/renderer

# HTTP client
npm install axios
```

### Migrating Prototype to Vite

1. **Convert `window.EE_DATA` globals to TypeScript modules:**
   ```ts
   // src/data/mockData.ts
   export const EE_DATA = { ... };
   ```

2. **Convert each `screen-*.jsx` to a proper component file:**
   ```
   screen-dashboard.jsx → src/portals/client/Dashboard/index.tsx
   ```

3. **Convert global `window.XYZ = XYZ` exports to ES module exports:**
   ```ts
   // Before (prototype)
   window.ScreenDashboard = ScreenDashboard;
   
   // After (Vite)
   export default ScreenDashboard;
   ```

4. **Move CSS variables to a global stylesheet:**
   ```ts
   // vite.config.ts
   css: { modules: { ... } }
   ```

5. **Replace `useTweaks()` hook with Zustand store + Settings screen.**

6. **Replace CDN React with npm React.**

---

## Backend Setup (Node + Express + Prisma)

### Install

```bash
mkdir eventease-api && cd eventease-api
npm init -y
npm install express prisma @prisma/client typescript ts-node
npm install -D @types/express @types/node nodemon
npx prisma init
```

### Environment Variables

```env
# .env
DATABASE_URL="postgresql://user:pass@localhost:5432/eventease"
JWT_SECRET="your-secret"
CLERK_SECRET_KEY="sk_..."
AWS_BUCKET_NAME="eventease-uploads"
AWS_ACCESS_KEY_ID="..."
AWS_SECRET_ACCESS_KEY="..."
RESEND_API_KEY="re_..."
```

### Prisma Schema (core tables)

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  role      String   @default("client") // "client" | "supplier"
  createdAt DateTime @default(now())
  event     Event?
  supplier  Supplier?
}

model Event {
  id        String   @id @default(uuid())
  userId    String   @unique
  user      User     @relation(fields: [userId], references: [id])
  type      String
  title     String
  subtitle  String?
  date      DateTime
  location  String
  guests    Int
  budget    Int
  themeId   String?
  colorId   String?
  onboarded Boolean  @default(false)
  createdAt DateTime @default(now())
  
  checklist    ChecklistItem[]
  rundown      RundownItem[]
  budgetCats   BudgetCategory[]
  budgetLines  BudgetLine[]
  guestList    Guest[]
  tables       SeatingTable[]
  threads      MessageThread[]
}

// ... (additional models per data model spec)
```

---

## API Routes Reference

### Authentication
```
POST /auth/register
POST /auth/login
POST /auth/logout
GET  /auth/me
```

### Events
```
POST /events                    # Create event (onboarding)
GET  /events/:id                # Get event data
PATCH /events/:id               # Update event
```

### Checklist
```
GET  /events/:id/checklist
POST /events/:id/checklist
PATCH /checklist/:itemId
DELETE /checklist/:itemId
```

### Rundown
```
GET  /events/:id/rundown
POST /events/:id/rundown
PATCH /rundown/:itemId
DELETE /rundown/:itemId
PATCH /events/:id/rundown/reorder   # Body: { order: [id, id, ...] }
```

### Guests
```
GET  /events/:id/guests
POST /events/:id/guests
PATCH /guests/:guestId
DELETE /guests/:guestId
POST /events/:id/guests/import      # CSV upload
POST /events/:id/guests/invite      # Send invitations
```

### Budget
```
GET  /events/:id/budget
PATCH /events/:id/budget            # Update total budget
GET  /events/:id/budget/lines
POST /events/:id/budget/lines
PATCH /budget/lines/:lineId
DELETE /budget/lines/:lineId
```

### Seating
```
GET  /events/:id/seating
POST /events/:id/seating/tables
PATCH /seating/tables/:tableId
DELETE /seating/tables/:tableId
PATCH /seating/tables/:tableId/assign   # { chairIndex, guestId }
```

### Suppliers (Marketplace)
```
GET  /suppliers                     # With filters: cat, loc, maxPrice, minRating, sort, q
GET  /suppliers/:id
POST /events/:id/saved/:supplierId  # Save supplier
DELETE /events/:id/saved/:supplierId
POST /suppliers/:id/inquire
```

### Messages
```
GET  /events/:id/messages
GET  /messages/:threadId
POST /messages/:threadId
POST /events/:id/messages           # Start new thread
```

### Supplier Portal
```
GET  /supplier/dashboard
GET  /supplier/inquiries
PATCH /supplier/inquiries/:id
GET  /supplier/clients
GET  /supplier/contracts
POST /supplier/contracts
PATCH /supplier/contracts/:id
POST /supplier/portfolio
DELETE /supplier/portfolio/:itemId
GET  /supplier/reviews
POST /supplier/reviews/:id/respond
GET  /supplier/profile
PATCH /supplier/profile
```

---

## Authentication & Authorization

### Role-based access
- `client` role: access to all `/events/*`, `/suppliers`, `/messages` routes
- `supplier` role: access to all `/supplier/*` routes
- Some routes require ownership check (event belongs to user)

### Clerk integration (recommended)
```ts
import { ClerkExpressRequireAuth } from '@clerk/clerk-sdk-node';

app.use('/api', ClerkExpressRequireAuth());
```

---

## Running Locally

### Frontend
```bash
cd apps/web
npm install
npm run dev        # http://localhost:5173
```

### Backend
```bash
cd apps/api
npm install
npx prisma migrate dev --name init
npx prisma db seed
npm run dev        # http://localhost:3000
```

### Database (Docker)
```bash
docker run -d \
  --name eventease-db \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=eventease \
  -p 5432:5432 \
  postgres:15
```

---

## Environment Setup Checklist

- [ ] Node.js 18+ installed
- [ ] PostgreSQL running (local or cloud)
- [ ] `.env` file configured (copy from `.env.example`)
- [ ] `npx prisma migrate dev` run
- [ ] `npx prisma db seed` run (loads sample data)
- [ ] Frontend `npm run dev` running
- [ ] Backend `npm run dev` running
- [ ] Auth provider configured (Clerk dashboard)

---

## Notes on the Prototype HTML File

`EventEase.html` is a **fully functional standalone demo** that can be opened directly in a browser with no server needed. It is useful for:
- Stakeholder demos
- Design review sessions
- Developer reference (all screens in one file)

Keep it as a living reference during development. Do not use it as the production codebase.

---

*Setup guide version 1.0*
