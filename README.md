# EasyEvents — Project Documentation

> **A dual-portal event planning platform for the Philippine market**, serving both event clients (couples, debutantes, families) and suppliers (photographers, caterers, florists, venues). Built as a React SPA with a theming engine, marketplace, and operational tools for both sides of the market.

---

## Table of Contents

1. [Product Overview](#product-overview)
2. [Architecture Overview](#architecture-overview)
3. [User Roles & Portals](#user-roles--portals)
4. [Feature Modules](#feature-modules)
5. [Data Model](#data-model)
6. [File Reference](#file-reference)
7. [Setup & Development](#setup--development)
8. [Design System](#design-system)

---

## Product Overview

EventEase is a web application that helps first-time event planners (primarily weddings, debuts, and birthdays in the Philippines) plan their entire celebration from a single dashboard. It also provides a professional portal for event suppliers to manage their business.

**Core value propositions:**

- **Client side:** One calm place for themes, suppliers, rundown, budget, guests, and seating — without spreadsheets.
- **Supplier side:** A professional studio portal to manage inquiries, contracts, calendar, portfolio, and client relationships.

**Target market:** Philippine event industry. All monetary values are in PHP (₱). Suppliers and locations are PH-flavored (Tagaytay, BGC, Cebu, etc.).

---

## Architecture Overview

```
EventEase (React SPA — single HTML file shell)
│
├── app.jsx                  ← Root shell, router, tweak system, role gate
├── supplier-app.jsx         ← Supplier portal shell (separate nav/routes)
│
├── CLIENT PORTAL
│   ├── screen-onboarding    ← 4-step first-run wizard
│   ├── screen-dashboard     ← Event hero, stats, moodboard, budget snapshot
│   ├── screen-checklist     ← Phase-grouped task planner
│   ├── screen-theme         ← Concept/color/custom theme picker
│   ├── screen-program       ← Drag-to-reorder day-of rundown builder
│   ├── screen-print         ← Digital program generator (themed PDF/share)
│   ├── screen-guests        ← Guest list, RSVP tracker, invitation sender
│   ├── screen-seating       ← Drag-and-drop floor plan + seat assignments
│   ├── screen-suppliers     ← Marketplace with filters, save, messaging
│   ├── screen-supplier-detail ← Full supplier profile page
│   ├── screen-budget        ← Budget planner with category breakdown
│   └── screen-messages      ← Threaded inbox linking suppliers + bookings
│
├── SUPPLIER PORTAL
│   ├── screen-sup-dashboard ← Revenue hero, stats, upcoming bookings
│   ├── screen-sup-inquiries ← Lead inbox with reply/quote flow
│   ├── screen-sup-clients   ← Active client list
│   ├── screen-sup-contracts ← Contract builder, templates, e-sign flow
│   ├── screen-sup-calendar  ← Booking calendar view
│   ├── screen-sup-portfolio ← Photo/video portfolio manager
│   ├── screen-sup-reviews   ← Client reviews and responses
│   └── screen-sup-profile   ← Storefront/listing editor
│
├── SHARED
│   ├── components.jsx       ← Reusable UI primitives (Card, Avatar, Stat, etc.)
│   ├── theme.jsx            ← applyTheme(), CSS variable injection
│   ├── theme-icons.jsx      ← Icon component + SVG library
│   ├── tweaks-panel.jsx     ← Dev/demo tweak panel (role, palette, font, layout)
│   ├── program-card.jsx     ← Themed rundown card renderer
│   └── data.js              ← Full mock dataset (EE_DATA)
│
└── styles.css               ← Design token CSS variables + global layout
```

The app is currently a **prototype/mockup** delivered as a single HTML file (`EventEase.html`) that inlines all scripts via CDN React. Production implementation should migrate to a proper build system (Vite + React).

---

## User Roles & Portals

### Role: Client
A person planning an event. Enters through a 4-step onboarding wizard. Has access to all 10 client screens. Identified by `role === "client"` in tweak state.

### Role: Supplier
An event vendor (photographer, caterer, florist, etc.) with a professional studio account. Bypasses client onboarding and lands directly on the supplier dashboard. Identified by `role === "supplier"`.

Role switching in the prototype is done via the Tweaks panel. In production, this maps to auth/account type.

---

## Feature Modules

See `FEATURES.md` for full feature breakdown per screen.

---

## Data Model

See `DATA_MODEL.md` for entity definitions and relationships.

---

## File Reference

See `FILE_REFERENCE.md` for per-file purpose and exported symbols.

---

## Setup & Development

See `SETUP.md` for environment setup, commands, and migration notes.

---

## Design System

See `DESIGN_SYSTEM.md` for tokens, palette, typography, and component patterns.
