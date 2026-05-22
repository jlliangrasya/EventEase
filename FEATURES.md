# EventEase — Feature Specifications

Per-screen feature breakdown with UI components, state, actions, and production notes.

---

## Client Portal

---

### Screen: Onboarding (`screen-onboarding.jsx`)

**Route:** `/onboarding` (shown automatically on first visit)

**Layout:** Two-column split — emotional hero (left) + form (right).

**Steps (wizard):**

| Step | Name     | Fields                                   |
|------|----------|------------------------------------------|
| 1    | Welcome  | First name (text input)                  |
| 2    | Event    | Event type (6-button grid: Wedding, Debut, Birthday, Christening, Anniversary, Other) |
| 3    | When/Where | Event title, date (date picker), city (text), guest count (number) |
| 4    | Budget   | Budget slider (₱100k–₱3M, step ₱25k) + preset chips |

**UI elements:** Step progress dots, Back/Continue buttons, Skip link, hero quote, progress bar.

**State:** Local `data` object mutated per step; `onComplete(data)` callback fires on step 4 completion.

**Production notes:**
- Validate required fields per step before allowing Continue.
- Persist partially completed onboarding to localStorage/API so user can resume.
- "Skip for now" should still create a default event record.
- Step 2 event type selection should pre-seed checklist items on completion.

---

### Screen: Dashboard (`screen-dashboard.jsx`)

**Route:** `/` or `/dashboard`

**Layout:** Full-width hero → 4-column stat row → 2-column main grid.

**Sections:**

| Section | Content |
|---------|---------|
| Hero | Event title, subtitle, date, location, guest count; smart summary ("You're on track…"); days-to-go countdown |
| Stats | Days to go, Budget used %, Suppliers booked (n of m), Tasks done (n of m) |
| Mood board | Theme color grid + 5-photo grid preview; links to Theme screen |
| Program preview | First 5 rundown items; links to Program screen |
| Budget snapshot | Total spent/budget bar + top 4 category bars; links to Budget screen |
| Booked suppliers | 4 booked supplier cards; links to Suppliers screen |
| Messages | 3 recent thread previews with unread badges; links to Messages screen |

**Actions:** Theme customize, Add to rundown, View full plan, Open budget, Browse suppliers, Open inbox.

**Production notes:**
- Smart summary text should be AI-generated based on checklist progress, upcoming due dates, and unconfirmed supplier bookings.
- Stats should be computed server-side or via real-time subscriptions.
- Mood board photos should use actual uploaded mood board images when available.

---

### Screen: Checklist (`screen-checklist.jsx`)

**Route:** `/checklist`

**Layout:** Full-width page with header, filter bar, and grouped list.

**Features:**
- Group by: Phase (default) or Category — toggle
- Filter: All / Open / Done — chips
- Search: Keyword search across title + desc + cat
- Phase groups: 7 phases with headers and task counts
- Per item: checkbox (toggle done), title, category badge, optional due date, delete button
- Add item: inline form (title, category select, due date)
- Bulk actions: not in prototype — proposed for production

**State:** `items[]`, `filter`, `groupBy`, `search`, `adding`, `draft`

**Production notes:**
- Pre-seed tasks from a template based on `event.type` and `event.date` at onboarding completion.
- Add collaborative view (shared with coordinator).
- Due date reminders: surface overdue tasks prominently.
- Export as PDF checklist.

---

### Screen: Theme (`screen-theme.jsx`)

**Route:** `/theme`

**Layout:** Full-width with tab navigation (4 tabs) + content area per tab.

**Tabs:**

| Tab | Content |
|-----|---------|
| Concept themes | Scrollable card grid of 15+ concepts. Selected concept shows full detail panel: motif illustration, palette, dress code, décor list, outfits, props, supplier recommendations |
| Color themes | Grid of 16 color palette swatches. Selected palette shows 4-color swatch + dress code |
| Mix & match | Side-by-side: pick a concept AND a color theme independently. Preview shows combined result |
| My themes | User-built custom themes. "Build my own" CTA → custom theme editor |

**Custom theme builder fields:** Name, base concept (optional), custom palette (color pickers), custom dress code, custom décor notes.

**State:** `tab`, `conceptId`, `colorId`, `palOverride`, `customThemes[]`

**Production notes:**
- Saving a theme should persist it to the event record.
- Theme selection should propagate to: program card renderer, print screen, CSS variables.
- Theme quiz (UC-C04e) is a proposed feature.
- AI-generated theme suggestions based on onboarding answers.

---

### Screen: Program (`screen-program.jsx`)

**Route:** `/program`

**Layout:** Split — timeline list (main) + detail edit panel (right, when item selected).

**Features:**
- Vertical timeline with time, duration, name, person indicators
- Drag-to-reorder (HTML5 drag API)
- Times auto-shift on reorder (not yet implemented — noted as future)
- Inline edit: click item → edit panel slides in
- Edit fields: time (HH:MM), duration (minutes), moment name, responsible person
- Delete item
- Add item: auto-increments time from last item
- Templates drawer: browse pre-built rundowns by event type
- Total duration computed and shown in header

**State:** `items[]`, `editId`, `dragId`, `overId`

**Production notes:**
- Auto-shift times on reorder needs implementation (currently reorders visually but times stay fixed).
- Templates should be event-type-specific (Wedding ceremony, Debut cotillion 18 roses, etc.).
- Export as: PDF timeline, shareable URL, printable card.
- Allow assigning rundown items to specific suppliers (photographer cues, caterer timing).

---

### Screen: Print / Digital Program (`screen-print.jsx`)

**Route:** `/print`

**Layout:** 3-column — theme picker rail (left) + live program preview (center) + options panel (right).

**Features:**
- Live preview of event rundown as a styled card
- Theme picker: select from 8+ visual themes (same themes as concept library)
- Size options: 5×7 card, Poster (11×17), Story (9:16)
- QR code toggle
- Paper tone: default / warm / cool
- Download PDF button
- Share link button
- Preview as guest button (public view)

**Theming engine:** Each theme has a unique motif illustration (SVG), color scheme, typography pairing, and layout style applied to the same data.

**Production notes:**
- PDF export requires server-side rendering (puppeteer/playwright or a PDF API).
- "Share link" generates a public URL that renders the program for guests — no login required.
- QR code should point to the guest-facing program URL.
- Add invite card generator (separate from program).

---

### Screen: Guests (`screen-guests.jsx`)

**Route:** `/guests`

**Layout:** Full-width — stats row + filter bar + data table.

**Features:**
- Stats row: Invited, Confirmed, Pending, Declined, Plus-ones
- Filter by RSVP status chips
- Keyword search (name, email, group, phone)
- Data table columns: Name, Email, Phone, Group, Side, Status, +1, Table, Actions
- Inline edit: click any field to edit in-place
- Row delete
- Add guest: modal form
- Bulk select: checkbox per row + select all
- Send invitations: Gmail compose modal for selected guests
- Import CSV: upload a spreadsheet of guests

**Gmail compose modal fields:** To (pre-filled), Subject, Body (includes event details + digital program link).

**State:** `guests[]`, `search`, `filter`, `editId`, `selected` (Set), `adding`, `sendOpen`

**Production notes:**
- CSV import needs column mapping step (name/email column detection).
- Real Gmail integration requires OAuth + Gmail API.
- RSVP tracking: generate unique RSVP links per guest for online RSVP.
- Table assignment in guest list should sync bidirectionally with Seating screen.
- Add dietary/meal preference field.
- Add RSVP deadline field.

---

### Screen: Seating (`screen-seating.jsx`)

**Route:** `/seating`

**Layout:** Split — canvas (main area) + guest rail (right sidebar) + table inspector (right panel when table selected).

**Canvas features:**
- SVG/HTML canvas (1000×680 virtual px, scaled to viewport)
- Tables rendered as SVG shapes (circle for round, rect for rectangle, heart for sweetheart)
- Chairs rendered as dots around table perimeter
- Fixtures rendered as labeled rectangles (stage, dance floor, bar)
- Drag tables by mouse/touch to reposition
- Click table to select → inspector panel opens

**Table inspector:** Label, shape, seat count, color picker, delete table.

**Guest rail features:**
- Unassigned guests list
- Search/filter guests
- Drag guest from rail → drop onto a chair
- Drag guest between chairs
- Drag guest back to rail (unassign)

**Add table:** Buttons for Round, Rectangle, Sweetheart — adds at center of canvas.

**State:** `tables[]` (with `assignments` map), `fixtures[]`, `guests[]`, `selectedId`, `draggingGuestId`, `search`

**Production notes:**
- Canvas needs touch support for tablet use (common for on-site coordinators).
- Export floor plan as PDF/image.
- Collision detection: warn if table overlap detected.
- Sync guest.table assignments back to Guest entity.
- Add "Auto-arrange" feature to suggest seating based on groups/sides.

---

### Screen: Suppliers (`screen-suppliers.jsx`)

**Route:** `/suppliers`

**Layout:** 3-column — filters sidebar (left) + supplier card grid (center) + detail drawer (right, on hover/click).

**Filters:**
- Category chips (horizontal scroll): All, Photography, Videography, Catering, Florals, Venue, etc.
- Location: radio list (Anywhere + cities)
- Max price: slider
- Min rating: slider

**Sort:** Highest rated / Price low-to-high / Price high-to-low.

**Search:** Full-text across name, tag, category.

**Supplier card:** Studio tone swatch, name, category, location, rating, review count, starting price, booked/saved badge, save (heart) toggle.

**Detail drawer:** Portfolio preview, packages, about, reviews, contact/book CTA.

**"Get matched" CTA:** AI-powered matching (proposed).

**State:** `cat`, `loc`, `maxPrice`, `minRating`, `sort`, `search`, `saved` (Set), `activeId`

**Production notes:**
- Supplier data comes from a real database — marketplace needs admin approval flow.
- "Get matched" should collect event details and suggest top 3 suppliers per category.
- Saved suppliers persist to user account.
- Booking flow: select package → confirm → creates a booking record + message thread.

---

### Screen: Supplier Detail (`screen-supplier-detail.jsx`)

**Route:** `/suppliers/:id`

**Layout:** Hero banner + tabbed content.

**Sections:** Portfolio gallery, About, Packages, Reviews.

**Actions:** Save, Message, Book.

---

### Screen: Budget (`screen-budget.jsx`)

**Route:** `/budget`

**Layout:** Summary hero + category breakdown + line items table.

**Features:**
- Budget hero: total budget (editable), total spent, remaining, spent %
- Budget bar (overall progress)
- Category breakdown: allocation vs. spent per category with progress bars
- Line items table with filter: All / Paid / Unpaid / by Category
- Add expense: inline form
- Edit expense: inline edit
- Toggle paid/unpaid per line
- Delete expense
- Export button (CSV/PDF)

**State:** `budget` (int), `cats[]`, `lines[]`, `editId`, `filter`

**Production notes:**
- Budget categories should be pre-allocated as percentages of total budget at onboarding.
- Overshoot warnings: highlight categories at >90% and >100% of allocation.
- Link expenses to supplier records.
- Payment schedule view: upcoming payments with due dates.

---

### Screen: Messages (`screen-messages.jsx`)

**Route:** `/messages`

**Layout:** 2-panel — thread list (left) + conversation view (right).

**Thread list features:**
- Thread entries: avatar, name, last preview, time, unread badge
- Filter: All / Unread
- Search threads

**Conversation view features:**
- Message bubbles (me vs. them, right/left aligned)
- Timestamp per message
- Text input (Enter to send, Shift+Enter = newline)
- Compose new message

**Nav badge:** Shows unread count in sidebar nav item.

**State:** `activeId`, `draft`, `msgs[]`, `filter`

**Production notes:**
- Real messaging requires WebSocket or polling.
- File attachment support (photos, PDFs, quotes).
- Message templates (supplier inquiry, follow-up, payment request).
- Read receipts.
- Link threads to specific bookings and budget items.

---

## Supplier Portal

---

### Screen: Supplier Dashboard (`screen-sup-dashboard.jsx`)

**Route:** `/supplier/dashboard`

**Layout:** Hero + stats row + main grid.

**Sections:**
- Revenue hero: season bookings count, MTD earnings (bold, blush-colored)
- Stats: MTD revenue, new inquiries, avg. reply time, booking rate
- Upcoming bookings (next 5)
- Active clients (filtered list)
- Pending inquiry preview (2 unread badges in nav)
- Recent review snippet

**Actions:** Upload work (→ Portfolio), New contract (→ Contracts)

---

### Screen: Supplier Inquiries (`screen-sup-inquiries.jsx`)

**Route:** `/supplier/inquiries`

**Features:**
- Inquiry list: client name, event type, date, status badge
- Status filter: All / New / Replied / Quoted / Booked
- Open inquiry → detail panel
- Reply with message
- Send quote/package proposal
- Mark as booked → creates client record
- Archive/decline

**Production notes:**
- Real-time notification on new inquiry (push/email).
- Auto-follow-up if no reply in 48 hours (UC-S15).
- Template library for common replies.

---

### Screen: Supplier Clients (`screen-sup-clients.jsx`)

**Route:** `/supplier/clients`

**Features:**
- Client list: name, event type, event date, status
- Click to open client detail
- Link to messages, contracts, payments

---

### Screen: Supplier Contracts (`screen-sup-contracts.jsx`)

**Route:** `/supplier/contracts`

**Layout:** Contract list view ↔ Contract editor view (toggled).

**Contract list features:**
- Stats: Draft, Sent, Signed counts + total value
- Table: Client, Event, Package, Value, Status, Action

**New contract flow:**
1. Select template (Photography, Catering, Florals, General, etc.)
2. Fill client + event details
3. Clause-by-clause editor: add/remove/edit clauses, reorder
4. Save as draft → Send to client

**Contract editor:** Full clause list with edit/delete per clause, header info, send button, status badge.

**Production notes:**
- E-signature integration (DocuSign, HelloSign, or custom).
- PDF export of signed contract.
- Contract value locks on signing.
- Payment schedule linked to contract milestones.

---

### Screen: Supplier Calendar (`screen-sup-calendar.jsx`)

**Route:** `/supplier/calendar`

**Features:**
- Monthly calendar view
- Booked dates highlighted (by event type color)
- Block off unavailable dates
- Click date → booking details
- Upcoming events list

**Production notes:**
- iCal export for Google Calendar/Apple Calendar sync.
- Conflict detection on new inquiry date.

---

### Screen: Supplier Portfolio (`screen-sup-portfolio.jsx`)

**Route:** `/supplier/portfolio`

**Features:**
- Photo/video grid
- Upload new items
- Tag by event type and style
- Set featured photo
- Reorder
- Delete

**Production notes:**
- Image storage: S3 or equivalent.
- Video: embed from YouTube/Vimeo or direct upload with transcoding.
- Auto-resize/compress on upload.

---

### Screen: Supplier Reviews (`screen-sup-reviews.jsx`)

**Route:** `/supplier/reviews`

**Features:**
- Aggregate rating display (stars + breakdown by 1–5)
- Review list: client, rating, text, date, response
- Write public response to a review
- Edit response

**Production notes:**
- Verified review: only clients who completed a booking can leave a review.
- Flag/report review for admin moderation.

---

### Screen: Supplier Profile (`screen-sup-profile.jsx`)

**Route:** `/supplier/profile`

**Features:**
- Edit studio name, tagline, about
- Edit category, location, service areas
- Upload profile/cover photo
- Edit starting price
- Edit packages (add/remove/edit)
- Edit social links
- Preview public listing

**Production notes:**
- Changes go live immediately on marketplace.
- Profile completeness score (prompts to fill missing fields).

---

## Shared Components (`components.jsx`)

| Component   | Props | Usage |
|-------------|-------|-------|
| `PageHead`  | title, sub, actions | Top of every screen — title, subtitle, action buttons |
| `Stat`      | label, value, sub, accent | Metric tile (KPI card) |
| `Avatar`    | initials, size, colors | Circular avatar with initials |
| `PhPhoto`   | colors, kind, label, style | Placeholder photo (colored SVG gradient) |
| `PhSwatch`  | colors, style | Colored swatch rectangle |
| `Icon`      | name, size, className | SVG icon from theme-icons library |
| `Chip`      | className, onClick | Small filter button / tag |
| `Bar`       | sage class variant | Progress bar container |

---



**Production note:** Remove TweaksPanel from production build. Replace with Settings screen + user preferences API.

---

*Feature spec version 1.0 — based on EventEase prototype analysis.*
