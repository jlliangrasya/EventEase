# EventEase — Data Model

This document defines all entities, their fields, types, relationships, and notes on production implementation. Based on the `data.js` mock and screen behaviors.

---

## Entity Overview

```
User ──────────────── Event (1:1 per account in prototype)
                        │
              ┌─────────┼──────────────────────┐
              │         │                      │
           Checklist  Rundown               BudgetCategory
           Items      Items                    │
                                            BudgetLine
                                            Items
Event ─── Guests ─── SeatingTable ─── ChairAssignment
        │
        ├── Suppliers (marketplace, saved, booked)
        │      └── SupplierPackage
        │      └── SupplierReview
        │
        └── MessageThreads
               └── Messages

Supplier ──── SupplierProfile
           ├── Inquiries
           ├── Clients
           ├── Contracts
           │     └── ContractClauses
           ├── Bookings
           ├── Portfolio
           └── Reviews
```

---

## Client-Side Entities

---

### User

The authenticated event planner.

| Field       | Type     | Notes                              |
|-------------|----------|------------------------------------|
| id          | string   | UUID                               |
| name        | string   | First name (used in greeting)      |
| initials    | string   | 2 chars, shown in avatar           |
| email       | string   | Login credential                   |
| createdAt   | datetime |                                    |
| role        | enum     | `client` \| `supplier`             |

---

### Event

One event per client account (v1). In production, a user may own multiple events.

| Field     | Type     | Notes                                              |
|-----------|----------|----------------------------------------------------|
| id        | string   | UUID                                               |
| userId    | string   | FK → User                                          |
| type      | enum     | `Wedding` \| `Debut` \| `Birthday` \| `Christening` \| `Anniversary` \| `Other` |
| title     | string   | Display name (e.g. "Bea & Miggy")                  |
| subtitle  | string   | Tagline (e.g. "An afternoon in the garden")        |
| date      | date     | ISO 8601 (YYYY-MM-DD)                              |
| location  | string   | City/venue area                                    |
| guests    | integer  | Estimated guest count                              |
| budget    | integer  | Total working budget in PHP                        |
| spent     | integer  | Computed from BudgetLine items                     |
| themeId   | string   | FK → ConceptTheme (optional)                       |
| colorId   | string   | FK → ColorTheme (optional)                         |
| onboarded | boolean  | Whether onboarding wizard was completed            |

---

### ChecklistItem

Pre-filled task list, seeded by event type. Client can add/edit/complete items.

| Field   | Type     | Notes                                                  |
|---------|----------|--------------------------------------------------------|
| id      | string   | UUID                                                   |
| eventId | string   | FK → Event                                             |
| phase   | enum     | `12mo` \| `9mo` \| `6mo` \| `3mo` \| `1mo` \| `week` \| `custom` |
| cat     | string   | Category label (Logistics, Vendors, Styling, etc.)     |
| title   | string   | Task name                                              |
| desc    | string   | Optional detail                                        |
| done    | boolean  |                                                        |
| due     | date     | Optional due date                                      |

**Phase labels:**
- `12mo` — 12+ months out · Foundations
- `9mo` — 9–12 months · Lock the big vendors
- `6mo` — 6–9 months · Locking everything else
- `3mo` — 3–6 months · Details & invites
- `1mo` — 1–3 months · Confirmations
- `week` — Final 2 weeks · Day-of prep
- `custom` — User-added items

---

### RundownItem

A single moment in the day-of program.

| Field   | Type    | Notes                          |
|---------|---------|--------------------------------|
| id      | string  | UUID                           |
| eventId | string  | FK → Event                     |
| time    | string  | "HH:MM" 24-hr format           |
| dur     | integer | Duration in minutes            |
| name    | string  | Moment name (e.g. "First dance") |
| who     | string  | Person(s) responsible          |
| order   | integer | Sort order (drag-and-drop)     |

---

### BudgetCategory

High-level spending bucket. Pre-seeded based on event type.

| Field   | Type    | Notes                          |
|---------|---------|--------------------------------|
| id      | string  | Slug (e.g. "venue", "catering") |
| eventId | string  | FK → Event                     |
| name    | string  | Display name                   |
| alloc   | integer | Allocated amount in PHP        |
| icon    | string  | Icon name from theme-icons     |

Common categories: Venue, Catering, Photography, Videography, Florals, Attire, Styling, Entertainment, Invitations, Coordination, Transportation, Accommodation, Miscellaneous.

---

### BudgetLine

Individual expense record.

| Field      | Type     | Notes                          |
|------------|----------|--------------------------------|
| id         | string   | UUID                           |
| eventId    | string   | FK → Event                     |
| cat        | string   | FK → BudgetCategory.id         |
| item       | string   | Item/expense name              |
| supplier   | string   | Supplier name (free text or FK)|
| date       | date     | Payment date                   |
| amount     | integer  | Amount in PHP                  |
| paid       | boolean  | Whether payment has been made  |

---

### Guest

An invited attendee.

| Field   | Type    | Notes                                        |
|---------|---------|----------------------------------------------|
| id      | string  | UUID                                         |
| eventId | string  | FK → Event                                   |
| name    | string  | Full name                                    |
| email   | string  |                                              |
| phone   | string  |                                              |
| group   | string  | Grouping label (Family, College Friends, etc.) |
| side    | enum    | `Bride` \| `Groom` \| `Both` (wedding-specific) |
| status  | enum    | `Confirmed` \| `Pending` \| `Declined`       |
| plusOne | boolean | Whether guest is bringing a +1               |
| table   | string  | FK → SeatingTable.id (nullable)              |

---

### SeatingTable

A table on the floor plan canvas.

| Field       | Type   | Notes                                   |
|-------------|--------|-----------------------------------------|
| id          | string | UUID                                    |
| eventId     | string | FK → Event                              |
| label       | string | Display name (e.g. "Table 1", "Sweetheart Table") |
| shape       | enum   | `round` \| `rect` \| `sweetheart`      |
| seats       | integer| Number of seats                         |
| x           | float  | Canvas X position (0–1000)              |
| y           | float  | Canvas Y position (0–680)               |
| color       | string | Hex color for table marker              |
| assignments | object | `{ chairIndex: guestId }` map           |

---

### FloorPlanFixture

Non-interactive canvas elements (stage, dance floor, bar).

| Field   | Type   | Notes                  |
|---------|--------|------------------------|
| id      | string |                        |
| eventId | string | FK → Event             |
| type    | string | "stage", "dancefloor", "bar" |
| label   | string | Display label          |
| x       | float  |                        |
| y       | float  |                        |
| w       | float  | Width                  |
| h       | float  | Height                 |

---

### MessageThread

A conversation between client and a supplier or collaborator.

| Field     | Type     | Notes                        |
|-----------|----------|------------------------------|
| id        | string   | UUID                         |
| eventId   | string   | FK → Event                   |
| name      | string   | Contact display name         |
| avatar    | string   | 2-char initials              |
| preview   | string   | Last message preview text    |
| time      | string   | Relative time ("2h ago")     |
| unread    | integer  | Unread message count         |
| linkedTo  | string   | Optional FK to Supplier or BudgetLine |

---

### Message

An individual message within a thread.

| Field | Type   | Notes                              |
|-------|--------|------------------------------------|
| id    | string | UUID                               |
| threadId | string | FK → MessageThread              |
| who   | enum   | `me` \| `them`                     |
| at    | string | Timestamp string ("10:32", "Yesterday") |
| text  | string | Message body                       |

---

## Marketplace Entities

---

### Supplier

A vendor listed in the marketplace (visible to clients).

| Field    | Type    | Notes                                     |
|----------|---------|-------------------------------------------|
| id       | string  | UUID                                      |
| name     | string  | Studio/business name                      |
| cat      | string  | Category (Photography, Videography, etc.) |
| loc      | string  | City (Tagaytay, BGC, Cebu, etc.)          |
| tag      | string  | Style tagline                             |
| price    | integer | Starting price in PHP                     |
| rating   | float   | Average rating (0–5)                      |
| reviews  | integer | Review count                              |
| tone     | array   | [color1, color2] — brand palette           |
| booked   | boolean | Whether current client has booked them    |
| saved    | boolean | Whether current client has saved them     |
| packages | array   | SupplierPackage[]                         |
| portfolio| array   | Image/video items                         |

---

### SupplierPackage

A bookable service package.

| Field       | Type    | Notes               |
|-------------|---------|---------------------|
| id          | string  |                     |
| supplierId  | string  | FK → Supplier        |
| name        | string  | Package name         |
| price       | integer | In PHP              |
| inclusions  | array   | String list         |
| addOns      | array   | Optional extras     |

---

### SupplierCategory

Taxonomy of supplier types.

Current categories (from data): Photography, Videography, Catering, Florals, Venue, Styling, Entertainment, Coordination, Lighting, Cake, Transportation, Invitations, DJ, Band, Photo Booth.

---

## Supplier Portal Entities

---

### SupplierProfile

Extended profile for authenticated suppliers.

| Field       | Type    | Notes                                |
|-------------|---------|--------------------------------------|
| id          | string  | UUID (same as Supplier.id)           |
| name        | string  | Studio name                          |
| cat         | string  | Category                             |
| loc         | string  | Primary location                     |
| about       | string  | Long bio                             |
| tone        | array   | Brand colors [color1, color2]        |
| rating      | float   |                                      |
| reviews     | integer |                                      |
| established | integer | Year established                     |
| stats       | object  | { mtdRevenue, mtdInquiries, replyTime, bookingRate } |

---

### Inquiry

A lead from a potential client.

| Field      | Type     | Notes                                          |
|------------|----------|------------------------------------------------|
| id         | string   | UUID                                           |
| supplierId | string   | FK → SupplierProfile                           |
| clientName | string   |                                                |
| eventType  | string   |                                                |
| eventDate  | date     |                                                |
| guestCount | integer  |                                                |
| budget     | integer  |                                                |
| message    | string   | Initial inquiry message                        |
| status     | enum     | `New` \| `Replied` \| `Quoted` \| `Booked` \| `Declined` |
| receivedAt | datetime |                                                |

---

### SupplierClient

An active or past client of the supplier.

| Field      | Type   | Notes                           |
|------------|--------|---------------------------------|
| id         | string | UUID                            |
| supplierId | string | FK → SupplierProfile            |
| name       | string | Client name                     |
| eventType  | string |                                 |
| eventDate  | date   |                                 |
| status     | enum   | `Active` \| `Completed` \| `Cancelled` |
| package    | string | Package name booked             |
| value      | integer| Contract value in PHP           |

---

### Contract

A service agreement between supplier and client.

| Field     | Type     | Notes                                      |
|-----------|----------|--------------------------------------------|
| id        | string   | UUID                                       |
| supplierId| string   | FK → SupplierProfile                       |
| clientId  | string   | FK → SupplierClient                        |
| eventDate | date     |                                            |
| package   | string   | Package name                               |
| value     | integer  | Total contract value in PHP                |
| status    | enum     | `Draft` \| `Sent` \| `Signed`             |
| clauses   | array    | ContractClause[]                           |
| createdAt | datetime |                                            |
| signedOn  | date     | Nullable                                   |

---

### ContractClause

An individual clause within a contract.

| Field    | Type   | Notes                        |
|----------|--------|------------------------------|
| id       | string |                              |
| contractId| string| FK → Contract               |
| heading  | string | Clause title                 |
| body     | string | Clause text                  |
| order    | integer| Sort order                   |
| required | boolean| Cannot be removed if true    |

---

### Booking

A confirmed event date on the supplier's calendar.

| Field      | Type   | Notes                          |
|------------|--------|--------------------------------|
| id         | string | UUID                           |
| supplierId | string | FK → SupplierProfile           |
| clientId   | string | FK → SupplierClient            |
| title      | string | Event name                     |
| date       | date   |                                |
| time       | string | "HH:MM"                        |
| location   | string |                                |
| type       | string | Event type                     |

---

### PortfolioItem

A work sample in the supplier's portfolio.

| Field      | Type   | Notes                         |
|------------|--------|-------------------------------|
| id         | string | UUID                          |
| supplierId | string | FK → SupplierProfile          |
| type       | enum   | `photo` \| `video`            |
| url        | string | Asset URL                     |
| tags       | array  | Style/event type tags         |
| featured   | boolean| Show as cover image           |
| uploadedAt | datetime|                              |

---

### Review

A client review of a supplier.

| Field      | Type     | Notes                         |
|------------|----------|-------------------------------|
| id         | string   | UUID                          |
| supplierId | string   | FK → SupplierProfile          |
| clientId   | string   | FK → SupplierClient           |
| rating     | integer  | 1–5                           |
| text       | string   | Review body                   |
| date       | date     |                               |
| response   | string   | Supplier's public response    |

---

## Theme Entities

---

### ConceptTheme

A full event identity with motif, atmosphere, décor, and dress code.

| Field     | Type   | Notes                              |
|-----------|--------|------------------------------------|
| id        | string | Slug (e.g. "garden", "bond-007")   |
| name      | string | Display name                       |
| tagline   | string | Short descriptor                   |
| motif     | string | SVG motif key                      |
| palette   | array  | [color1, color2, color3, color4]   |
| dressCode | string | Dress code instruction             |
| decor     | array  | String list of décor elements      |
| outfits   | array  | Suggested outfit descriptions      |
| props     | array  | Suggested props                    |
| suppliers | array  | Recommended supplier categories    |

**Available concepts (16+):** Bond 007, Hollywood Oscars, Enchanted Forest, Under the Stars, Pink Flamingo Tropics, Masquerade Ball, Jungle Safari, Magic Academy, Garden Romance, Vintage Paris, Gatsby Glam, Boho Pampas, Noche Buena, Fiesta Filipina, Luau Paradise, Winter Wonderland.

---

### ColorTheme

A named color palette with dress code suggestion.

| Field    | Type   | Notes                              |
|----------|--------|------------------------------------|
| id       | string | Slug (e.g. "blush-sage")           |
| name     | string | Display name                       |
| palette  | array  | [color1, color2, color3, color4]   |
| dress    | string | Dress code hint                    |

**Available palettes (16):** Blush & Sage, Black & Gold, Black & White, Ivory & Champagne, Rose & Ivory, Burgundy & Blush, Emerald & Gold, Navy & Gold, Sage & Cream, Dusty Blue & Sand, Terracotta & Cream, Lavender & Sage, Sunset, Ocean, Pink & White, Onyx & Pearl.

---

## UI/Config Entities

---

### AppTweaks (Dev/Demo Config)

Ephemeral UI state for the prototype's tweaks panel. In production, maps to user preferences.

| Field           | Type    | Default        |
|-----------------|---------|----------------|
| palette         | string  | "blush-sage"   |
| font            | string  | "cormorant-dm" |
| density         | enum    | "comfy"        |
| navLayout       | enum    | "side"         |
| dark            | boolean | false          |
| eventType       | string  | "Wedding"      |
| skipOnboarding  | boolean | false          |
| role            | enum    | "client"       |

---

## Relationships Summary

```
User 1──1 Event
Event 1──* ChecklistItem
Event 1──* RundownItem
Event 1──* BudgetCategory
BudgetCategory 1──* BudgetLine
Event 1──* Guest
Event 1──* SeatingTable
SeatingTable 1──* Guest (via assignment)
Event 1──* MessageThread
MessageThread 1──* Message
Event *──* Supplier (saved / booked)

Supplier 1──1 SupplierProfile
SupplierProfile 1──* Inquiry
SupplierProfile 1──* SupplierClient
SupplierProfile 1──* Contract
Contract 1──* ContractClause
SupplierProfile 1──* Booking
SupplierProfile 1──* PortfolioItem
SupplierProfile 1──* Review
```

---

*Data model version 1.0 — derived from EventEase prototype (data.js + screen behavior analysis).*
