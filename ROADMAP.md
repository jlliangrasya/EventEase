# EventEase — Production Roadmap

This document outlines the phased plan to take the prototype to a production application.

---

## Phase 0 — Foundation (Weeks 1–3)

**Goal:** Establish the project structure and development environment.

### Tasks

- [ ] Initialize monorepo (Turborepo or Nx)
- [ ] Set up Vite + React + TypeScript frontend project
- [ ] Set up Node/Express + Prisma backend project
- [ ] Configure PostgreSQL database (local + staging)
- [ ] Migrate CSS variables and design tokens from `styles.css`
- [ ] Migrate icon library from `theme-icons.jsx`
- [ ] Implement `applyTheme()` as a React Context provider
- [ ] Set up authentication (Clerk or Auth0) with client + supplier roles
- [ ] Set up CI/CD pipeline (GitHub Actions → Vercel/Railway)
- [ ] Configure ESLint, Prettier, TypeScript strict mode
- [ ] Write Prisma schema (all entities from DATA_MODEL.md)
- [ ] Create seed script from `data.js` mock data
- [ ] Set up Sentry for error monitoring

**Deliverable:** Blank app shell with auth, DB, and design system in place.

---

## Phase 1 — Client Core 

**Goal:** Build all client portal screens with real API data.

### Milestone 1.1 — Onboarding + Dashboard 
- [ ] Onboarding wizard (4 steps) — UC-C01
- [ ] Event creation API (`POST /events`)
- [ ] Dashboard screen with real event data — UC-C02
- [ ] Checklist pre-seed from event type on onboarding completion

### Milestone 1.2 — Planning Tools
- [ ] Checklist screen with full CRUD — UC-C03
- [ ] Rundown/Program screen with drag-to-reorder (@dnd-kit) — UC-C05
- [ ] Budget screen with category breakdown and line item CRUD — UC-C12
- [ ] Budget overshoot warnings

### Milestone 1.3 — Guest Management
- [ ] Guest list screen with RSVP tracking — UC-C07
- [ ] Add/edit/delete guests
- [ ] CSV import with column mapping — UC-C07
- [ ] Bulk select

### Milestone 1.4 — Seating 
- [ ] Seating floor plan with drag-and-drop tables — UC-C09
- [ ] Guest rail with drag-to-chair assignment
- [ ] Sync guest.table with guest list

**Deliverable:** Functional client planning workspace.

---

## Phase 2 — Theme + Print 

**Goal:** Theme picker and digital program generator.

- [ ] Theme screen: Concept tab with 15+ themes — UC-C04a
- [ ] Theme screen: Color tab with 16 palettes — UC-C04b
- [ ] Theme screen: Mix & Match tab — UC-C04c
- [ ] Theme screen: Custom theme builder + save — UC-C04d
- [ ] Program card renderer (migrate from `program-card.jsx`) — UC-C06
- [ ] Digital program: live theme-switched preview
- [ ] Digital program: size options (card, poster, story)
- [ ] Share link: generate public guest URL (no auth required)
- [ ] PDF export: server-side render via Puppeteer

**Deliverable:** Clients can create and share a styled digital program.

---

## Phase 3 — Supplier Marketplace 

**Goal:** Suppliers in the database, marketplace browsable by clients.

- [ ] Supplier entity and API — UC-C10
- [ ] Marketplace screen: filters, search, sort
- [ ] Supplier detail screen — UC-C11
- [ ] Save/unsave suppliers (persist to user account)
- [ ] Basic inquiry flow (client → supplier message)
- [ ] Supplier approval workflow (admin approves new listings)

**Deliverable:** Clients can browse and contact suppliers.

---

## Phase 4 — Messaging

**Goal:** Threaded inbox for client-supplier communication.

- [ ] Message thread model
- [ ] Messages screen: thread list + conversation view — UC-C13
- [ ] Send message
- [ ] Real-time updates (Pusher or Supabase Realtime)
- [ ] Unread count badge in nav
- [ ] Link threads to supplier bookings and budget items
- [ ] Email notification on new message

**Deliverable:** Client and supplier can message in real time.

---

## Phase 5 — Supplier Portal 

**Goal:** Full supplier-side portal.

### Milestone 5.1 — Inquiries + Clients 
- [ ] Supplier dashboard — UC-S01
- [ ] Inquiry inbox with status tracking — UC-S02
- [ ] Client list — UC-S03
- [ ] Inquiry-to-booking conversion

### Milestone 5.2 — Contracts 
- [ ] Contract list — UC-S04
- [ ] Contract template library (Photography, Catering, etc.)
- [ ] Clause-by-clause editor
- [ ] Send contract to client
- [ ] E-signature integration (HelloSign or DocuSign)
- [ ] PDF export of signed contract

### Milestone 5.3 — Calendar + Portfolio 
- [ ] Booking calendar — UC-S05
- [ ] Block off dates
- [ ] Portfolio upload + management — UC-S06
- [ ] Image compression/resizing on upload
- [ ] S3 storage integration

### Milestone 5.4 — Reviews + Profile 
- [ ] Reviews screen with response editor — UC-S07
- [ ] Profile editor — UC-S08
- [ ] Profile completeness score
- [ ] Changes live immediately on marketplace

**Deliverable:** Full supplier portal, suppliers can manage their business.

---

## Phase 6 — Notifications & Reminders 

**Goal:** Proactive communication keeps planners on track.

- [ ] In-app notification bell + dropdown
- [ ] Email notifications: new message, contract signed, inquiry received
- [ ] Smart planning suggestions on dashboard — UC-C16
- [ ] Overdue checklist item surfacing
- [ ] Budget overshoot alerts
- [ ] Upcoming payment due date reminders — UC-C18
- [ ] Supplier: 7-days-before-event reminder — UC-S11

---

## Phase 7 — Collaboration & Settings 

**Goal:** Co-planners and proper settings screen.

- [ ] Settings screen (replaces TweaksPanel)
- [ ] User preferences: palette, font, density, nav layout
- [ ] Dark mode
- [ ] Co-planner invite — UC-C17
- [ ] Permission levels: View / Comment / Edit
- [ ] Multiple events per user (v2)

---

## Phase 8 — Guest Portal 

**Goal:** Guest-facing public pages.

- [ ] Public digital program page (no auth) — UC-G01
- [ ] Online RSVP form — UC-G02
- [ ] RSVP links in invitation emails
- [ ] Real-time RSVP sync to client guest list
- [ ] Post-event photo upload — UC-G03

---

## Phase 9 — Analytics & AI Features 

**Goal:** Smarter product with data-driven insights.

**Supplier analytics:**
- [ ] Revenue trend chart — UC-S12
- [ ] Inquiry-to-booking conversion funnel
- [ ] Profile view count
- [ ] Most popular package analysis

**AI/smart features:**
- [ ] AI-powered supplier matching ("Get matched") — UC-C10
- [ ] Smart planning suggestions (GPT/Claude) — UC-C16
- [ ] Theme quiz → theme recommendation — UC-C04e
- [ ] Auto-follow-up for supplier inquiries — UC-S15

---

## Phase 10 — Polish & Launch 

- [ ] Full mobile responsive (client + supplier portals)
- [ ] Accessibility audit (ARIA, keyboard nav, color contrast)
- [ ] Performance audit (bundle size, image optimization, lazy loading)
- [ ] SEO for supplier public profiles
- [ ] Legal: Terms of Service, Privacy Policy
- [ ] Payment integration for supplier subscriptions (Stripe)
- [ ] Admin panel: supplier approval, review moderation, platform analytics
- [ ] Load testing
- [ ] Staging environment sign-off
- [ ] Production launch 🚀

---

## MVP Scope 

If launching an MVP, prioritize:

1. **Onboarding + Dashboard** (Phase 1.1)
2. **Checklist + Budget + Rundown** (Phase 1.2)
3. **Supplier Marketplace (read-only)** (Phase 3, browse only)
4. **Basic Messaging** (Phase 4)
5. **Digital Program Generator** (Phase 2)

Defer to v2: Seating, Supplier Portal, Guest RSVP, Analytics, AI features.

---

## Key Technical Decisions

| Decision | Choice | Reason |
|----------|--------|--------|
| Drag-and-drop | @dnd-kit | Best React DnD: accessible, touch, sortable |
| Auth | Clerk | Fast setup, role support, PH phone auth |
| PDF | Puppeteer server-side | Consistent rendering across themes |
| Real-time | Supabase Realtime or Pusher | Messages + RSVP sync |
| E-signature | HelloSign (now Dropbox Sign) | Most affordable for PH market |
| Payments | Stripe | International cards + GCash via third-party |
| Emails | Resend | Modern API, free tier generous |
| Storage | Cloudflare R2 | Cheaper than S3, same API |

---

*Roadmap version 1.0 — subject to revision based on team capacity and stakeholder feedback.*
