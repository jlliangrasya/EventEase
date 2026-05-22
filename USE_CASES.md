# EventEase — Use Cases

This document covers all use cases derived from the existing prototype, plus recommended additions for a production build.

---

## Legend

- ✅ **Implemented** — present in the prototype source
- 🔲 **Proposed** — recommended addition not yet in prototype

---

## ACTOR: Client (Event Planner)

---

### UC-C01 — Complete Onboarding Wizard ✅

**Goal:** A new user sets up their event profile so the app is personalized.

**Trigger:** First visit (onboarded flag is false).

**Steps:**
1. User enters their first name.
2. User selects event type (Wedding, Debut, Birthday, Christening, Anniversary, Other).
3. User enters event title, date, city/area, and estimated guest count.
4. User sets working budget via slider or preset chips (₱250k / ₱500k / ₱850k / ₱1.5M).
5. System creates event profile and routes to Dashboard.

**Alternatives:**
- User clicks "Skip for now" at any step — lands on dashboard with default data.
- User resets onboarding later via Tweaks panel (dev/admin only in prototype; Settings in production).

**Post-conditions:** Event title, type, date, location, guests, and budget are stored in app state and reflected across all screens.

---

### UC-C02 — View Event Dashboard ✅

**Goal:** Client gets a real-time overview of their event's status.

**Trigger:** Client navigates to Dashboard (default route after onboarding).

**Displays:**
- Event hero: title, subtitle, date, location, guest count, days-to-go countdown.
- AI/smart summary: "You're on track. Next focus this week: confirm the menu tasting…"
- Stats row: Days to go, Budget used %, Suppliers booked, Tasks done.
- Mood board preview (theme colors + photo grid).
- Day-of rundown preview (first 5 items).
- Budget snapshot with category bars.
- Booked suppliers list.
- Recent messages with unread badges.

**Actions from Dashboard:**
- "Add to rundown" → navigates to Program screen.
- "Customize" (theme) → navigates to Theme screen.
- "Open builder," "Open →," "Browse →," "Open inbox →" → deep-link to respective screens.

---

### UC-C03 — Manage Event Checklist ✅

**Goal:** Client tracks all pre-event tasks organized by planning phase.

**Trigger:** Client navigates to Checklist.

**Steps:**
1. View tasks grouped by phase (12mo, 9mo, 6mo, 3mo, 1mo, week, custom) or category.
2. Toggle tasks as done/undone.
3. Filter tasks: All / Open / Done.
4. Search tasks by keyword.
5. Add custom task: enter title, category, due date.
6. Edit due date of existing tasks inline.
7. Delete tasks.

**Notes:** System pre-fills tasks based on event type (Wedding tasks differ from Debut). Progress shown as percentage bar.

---

### UC-C04 — Pick an Event Theme ✅

**Goal:** Client defines the visual identity of their event.

**Trigger:** Client navigates to Theme.

**Sub-flows:**

**4a — Choose a Concept Theme:**
- Browse 15+ concept themes (Garden Romance, Bond 007, Enchanted Forest, Masquerade Ball, etc.).
- Each concept includes: tagline, palette, dress code, décor list, outfit suggestions, prop list, supplier focus areas.
- Select a concept to set the full event identity.

**4b — Choose a Color Theme:**
- Browse 16 named color palettes (Blush & Sage, Black & Gold, Dusty Blue & Sand, etc.).
- Each shows 4-color swatch and dress code hint.
- Select a palette to set the color identity.

**4c — Mix & Match:**
- Choose a Concept Theme for atmosphere and décor.
- Override its palette with any Color Theme.
- Combine independently.

**4d — Build a Custom Theme:**
- Create a new theme from scratch.
- Name it, pick a base concept, override colors.
- Save to "My themes" tab.

**4e — Theme Quiz:** 🔲 Proposed — guided questionnaire that recommends a theme based on personality answers.

---

### UC-C05 — Build the Day-of Rundown ✅

**Goal:** Client creates and manages the event program/timeline.

**Trigger:** Client navigates to Program/Rundown.

**Steps:**
1. View chronological list of program items (time, duration, name, person responsible).
2. Drag items to reorder — times auto-shift.
3. Click item to inline-edit: time, duration, name, who.
4. Delete an item.
5. Add new item — auto-sets time after last item.
6. Browse templates (Wedding ceremony, Debut cotillion, etc.).
7. Export or print rundown.

**Computed:** Total program duration (hours + minutes) shown in header.

---

### UC-C06 — Generate a Digital Program ✅

**Goal:** Client creates a printable/shareable event program card for guests.

**Trigger:** Client navigates to Print.

**Steps:**
1. View live preview of rundown rendered as a styled program card.
2. Switch visual themes (same content, fully restyled): Garden Romance, Bond 007, etc.
3. Select output size: 5×7 card / Poster (11×17) / Story (9:16 for social).
4. Toggle QR code display on/off.
5. Choose paper tone (default, warm, cool).
6. Share as link.
7. Download as PDF.
8. Preview as guest (public-facing view).

**Notes:** Themed rendering uses motif-specific SVG illustrations (arch, bloom, table, cake, etc.).

---

### UC-C07 — Manage Guest List ✅

**Goal:** Client tracks all invited guests and their RSVP status.

**Trigger:** Client navigates to Guests.

**Steps:**
1. View guest table: name, email, phone, group, side (bride/groom/both), status, plus-one, table assignment.
2. Filter by RSVP status: All / Confirmed / Pending / Declined.
3. Search guests by name, email, group, or phone.
4. Inline-edit any guest field.
5. Delete a guest.
6. Add guest via form (name, email, phone, group, side, plus-one toggle).
7. Select multiple guests (bulk select / select all).
8. Send digital invitations to selected guests via Gmail compose modal.
9. Import guests from CSV.

**Stats always visible:** Total invited, Confirmed, Pending, Declined, Plus-ones.

---

### UC-C08 — Send Digital Invitations ✅

**Goal:** Client sends invitations to selected guests linked to the digital program.

**Trigger:** Client selects ≥1 guest and clicks "Send via Gmail."

**Steps:**
1. Gmail-style compose modal opens.
2. "To" field pre-populated with selected guests' emails.
3. Subject pre-filled (editable).
4. Body includes event details and a link to the digital program.
5. Client reviews and sends.

---

### UC-C09 — Manage Seating Plan ✅

**Goal:** Client arranges guests into tables on a visual floor plan.

**Trigger:** Client navigates to Seating.

**Steps:**
1. View floor plan canvas (1000×680px) with positioned tables and fixtures.
2. Drag tables around the canvas to reposition.
3. Add new tables: Round, Rectangle, or Sweetheart shapes.
4. Select a table to edit: label, seat count, shape, color.
5. Remove a table (frees all assigned guests).
6. Drag guests from the side rail onto chair positions within tables.
7. Drag guests between chairs or back to the unassigned rail.
8. Search/filter unassigned guests in the side rail.
9. View seat assignments per table in a panel.

**Visual fixtures:** Stage, dance floor, bar — positioned but not interactable for seating.

---

### UC-C10 — Browse Supplier Marketplace ✅

**Goal:** Client discovers and evaluates event suppliers.

**Trigger:** Client navigates to Suppliers.

**Steps:**
1. View grid of vetted suppliers.
2. Filter by category chip: All, Photography, Videography, Catering, Florals, Venue, etc.
3. Filter by location: Anywhere + specific cities.
4. Filter by maximum price (slider).
5. Filter by minimum rating (slider).
6. Sort: Highest rated / Price low-to-high / Price high-to-low.
7. Search by name, tag, or category keyword.
8. Save/unsave a supplier (heart toggle).
9. Open a supplier's full profile.
10. Get matched (AI-powered matching — proposed for production).

---

### UC-C11 — View Supplier Profile ✅

**Goal:** Client evaluates a specific supplier before booking.

**Trigger:** Client clicks a supplier card in the marketplace.

**Displays:**
- Studio name, category, location, rating, review count, booked status.
- Starting price and package descriptions.
- Portfolio gallery (photo grid).
- About section.
- Client reviews with ratings.
- Contact / Inquire button.
- Similar suppliers.

**Actions:**
- Save to shortlist.
- Send inquiry / message.
- Book (if package selected).
- Back to marketplace.

---

### UC-C12 — Track Budget ✅

**Goal:** Client manages event spending across categories.

**Trigger:** Client navigates to Budget.

**Steps:**
1. View total budget, total spent, remaining balance, and spent percentage.
2. View per-category allocation and spending (progress bars).
3. Edit total working budget.
4. View/filter expense line items: All / Paid / Unpaid / by Category.
5. Add expense: category, item name, supplier, date, amount, paid status.
6. Inline-edit an expense line.
7. Toggle paid/unpaid on an expense.
8. Delete an expense.
9. Export budget (CSV/PDF).

**Computed:** Remaining per category, overall overshoot warnings.

---

### UC-C13 — Message Suppliers ✅

**Goal:** Client communicates with suppliers in a centralized inbox.

**Trigger:** Client navigates to Messages.

**Steps:**
1. View thread list: supplier name, avatar, last message preview, unread badge, timestamp.
2. Filter threads: All / Unread.
3. Search threads by keyword.
4. Select a thread to view full conversation.
5. Type and send a message (Enter to send, Shift+Enter for newline).
6. Compose a new message.

**Integration:** Threads are linked to bookings and budget items. Unread count shown in sidebar nav badge.

---

### UC-C14 — Customize App Appearance 🔲 (Partially in Tweaks)

**Goal:** Client personalizes the app's look and feel.

**Settings available (currently in Tweaks panel, should move to proper Settings screen):**
- Color palette (5 options).
- Display font (Cormorant+DM, Playfair+Inter, etc.).
- Dark mode toggle.
- Layout density: Compact / Comfy / Cozy.
- Navigation style: Sidebar / Top nav.

---

### UC-C15 — Chat with a Coordinator 🔲 Proposed

**Goal:** Client gets expert advice from a human coordinator.

**Trigger:** "Need a hand? Chat with a real coordinator — free for 15 min" CTA in sidebar.

**Steps:**
1. Client clicks CTA.
2. Booking widget opens to schedule a free 15-minute consultation.
3. Client selects time slot and confirms.
4. Coordinator joins a live chat or video call.

---

### UC-C16 — Receive Smart Planning Suggestions 🔲 Proposed

**Goal:** The system proactively surfaces what the client should focus on next.

**Trigger:** Dashboard load, weekly email digest.

**Examples:**
- "You're 6 months out — time to lock your caterer."
- "Hizon's hasn't been confirmed yet — send a follow-up?"
- "3 guests have RSVPed but aren't assigned to a table."
- "Your florals budget is 22% over allocation."

---

### UC-C17 — Share Event Planning with a Co-Planner 🔲 Proposed

**Goal:** Client invites a partner, parent, or coordinator to collaborate.

**Steps:**
1. Client goes to Settings > Collaborators.
2. Enters co-planner's email.
3. Selects permission level: View only / Comment / Full edit.
4. Co-planner receives an email invite with a link.
5. Co-planner joins and sees the same event workspace.

---

### UC-C18 — Set Up Payments & Deposit Tracking 🔲 Proposed

**Goal:** Client tracks deposits and balances owed to each supplier.

**Linked to:** Budget screen (paid/unpaid flag), Messages screen (payment reminders).

**Steps:**
1. View payment schedule per supplier: deposit amount, due date, balance, status.
2. Mark deposit as paid (links to budget line item).
3. Receive reminders for upcoming payment due dates.
4. Export payment schedule as PDF.

---

### UC-C19 — Generate a Printable Timeline for Coordinators 🔲 Proposed

**Goal:** Client exports the rundown in a format suitable for on-site coordinator use.

**Output formats:**
- PDF with minute-by-minute timeline.
- Printed booklet with supplier contacts, table assignments, and rundown.
- Shareable link for mobile day-of reference.

---

### UC-C20 — Post-Event Review & Wrap-Up 🔲 Proposed

**Goal:** After the event, client wraps up loose ends and leaves supplier reviews.

**Steps:**
1. System detects event date has passed.
2. Prompts client to mark event as completed.
3. Shows outstanding unpaid invoices.
4. Prompts client to rate and review each booked supplier.
5. Generates an event summary/memories page.

---

## ACTOR: Supplier

---

### UC-S01 — View Supplier Dashboard ✅

**Goal:** Supplier gets a business overview for the current period.

**Displays:**
- Revenue hero: active shoots this season, month-to-date earnings.
- Stats row: MTD revenue, new inquiries, avg. reply time, booking rate.
- Upcoming bookings list.
- Active client list.
- Pending inquiry queue.
- Recent review snippet.

---

### UC-S02 — Manage Inquiries ✅

**Goal:** Supplier receives and responds to new client leads.

**Steps:**
1. View inquiry list: client name, event date, type, status (New / Replied / Quoted / Booked).
2. Open an inquiry to read details.
3. Reply to inquiry with a message.
4. Send a quote/package proposal.
5. Mark as booked (creates a client record).
6. Decline/archive inquiry.

**SLA indicator:** Avg. reply time shown on dashboard — under 2-hour promise.

---

### UC-S03 — Manage Clients ✅

**Goal:** Supplier tracks active and past client relationships.

**Steps:**
1. View client list: name, event type, event date, status (Active / Completed / Cancelled).
2. Click client to view full profile.
3. View linked messages, contracts, payments, and deliverables.
4. Add notes to a client record.

---

### UC-S04 — Manage Contracts ✅

**Goal:** Supplier creates, sends, and tracks service contracts.

**Trigger:** Supplier navigates to Contracts.

**Steps:**
1. View contract list: client, event, package, value, status (Draft / Sent / Signed).
2. View stats: Draft count, Sent (awaiting), Signed, Total value.
3. Create new contract:
   a. Select a template (Photography, Catering, Florals, etc.).
   b. Fill in client details, event date, package, clauses.
   c. Customize clause-by-clause (add, remove, edit clauses).
   d. Save as draft.
4. Open an existing contract to edit.
5. Send contract to client for review.
6. Track signature status.
7. Edit contract templates.

---

### UC-S05 — Manage Calendar ✅

**Goal:** Supplier tracks upcoming bookings and blocks off unavailable dates.

**Steps:**
1. View monthly calendar with booked dates highlighted.
2. Click a date to see booking details.
3. Block off dates as unavailable.
4. View upcoming events in a list.

---

### UC-S06 — Manage Portfolio ✅

**Goal:** Supplier showcases their work to attract clients.

**Steps:**
1. View portfolio grid of photos/videos.
2. Upload new work (photo or video).
3. Tag work with event type and style tags.
4. Set a featured/cover photo.
5. Reorder portfolio items.
6. Delete a portfolio item.

---

### UC-S07 — View & Respond to Reviews ✅

**Goal:** Supplier monitors their reputation and responds to client feedback.

**Steps:**
1. View all reviews: client name, rating (1–5), review text, date.
2. View aggregate rating and breakdown.
3. Write a public response to a review.
4. Edit a response.

---

### UC-S08 — Edit Supplier Profile / Storefront ✅

**Goal:** Supplier updates their public listing visible to clients in the marketplace.

**Editable fields:**
- Studio name, tagline, category, location.
- Profile/cover photo.
- About/bio text.
- Starting price and packages.
- Service areas.
- Contact info.
- Social media links.
- Availability display.

---

### UC-S09 — Receive and Send Messages ✅

**Goal:** Supplier communicates with prospective and existing clients.

**Steps:**
1. View threaded inbox.
2. Read client messages.
3. Reply with text.
4. Attach quote or contract link.
5. Receive unread badge on nav (count shown).

---

### UC-S10 — Set Package Pricing ✅ (Profile screen)

**Goal:** Supplier defines their service packages with pricing.

**Package fields:** Name, description, price, inclusions, add-ons.

---

### UC-S11 — Receive Booking Notifications 🔲 Proposed

**Goal:** Supplier is alerted to new inquiries, confirmed bookings, and upcoming events.

**Channels:** In-app notification bell, email, SMS/push.

**Trigger events:**
- New inquiry received.
- Client accepted a quote.
- Contract signed by client.
- 7 days before a booked event.
- Payment received.

---

### UC-S12 — Analytics & Insights 🔲 Proposed

**Goal:** Supplier tracks business performance over time.

**Metrics:**
- Monthly/quarterly revenue trend.
- Inquiry-to-booking conversion rate.
- Most popular package.
- Repeat client rate.
- Profile view count and inquiry rate.
- Average rating over time.

---

### UC-S13 — Manage Add-On Services 🔲 Proposed

**Goal:** Supplier upsells extras (same-day edit, extra hours, photo book, etc.) during or after booking.

**Steps:**
1. Define add-ons with names and prices.
2. Attach add-ons to a contract.
3. Client approves add-ons (optional sign-off).
4. Add-on amounts roll into contract total.

---

### UC-S14 — Client Deliverable Tracker 🔲 Proposed

**Goal:** Supplier tracks delivery milestones per client (e.g., sneak peek, full gallery, print files).

**Steps:**
1. View per-client deliverable checklist.
2. Mark deliverable as sent.
3. Upload/link deliverable (gallery link, Dropbox, etc.).
4. Client notified when deliverable is ready.

---

### UC-S15 — Automated Follow-Up Sequences 🔲 Proposed

**Goal:** Supplier automatically follows up with cold inquiries.

**Trigger:** Inquiry with no reply after 48 hours.

**Steps:**
1. Supplier enables auto-follow-up.
2. System sends a templated follow-up on the supplier's behalf.
3. Supplier can preview and edit the template.
4. Activity logged in the inquiry thread.

---

## ACTOR: Platform Admin (Proposed)

---

### UC-A01 — Approve Supplier Listings 🔲 Proposed

**Goal:** Admin reviews and approves new supplier registrations before they appear in the marketplace.

**Steps:**
1. Admin receives new supplier application.
2. Reviews profile, portfolio, and business documents.
3. Approves or rejects with feedback.
4. Approved supplier appears in marketplace.

---

### UC-A02 — Manage Supplier Categories & Tags 🔲 Proposed

**Goal:** Admin curates the taxonomy used in the marketplace.

---

### UC-A03 — Moderate Reviews 🔲 Proposed

**Goal:** Admin reviews flagged reviews and removes violating content.

---

### UC-A04 — View Platform Analytics 🔲 Proposed

**Goal:** Admin monitors overall platform health.

**Metrics:** Total events, active clients, registered suppliers, monthly GMV, conversion rates.

---

## ACTOR: Guest (Invited Event Attendee) — Proposed Portal

---

### UC-G01 — View Digital Program 🔲 Proposed

**Goal:** A wedding guest views the themed digital program on their phone.

**Trigger:** Guest scans QR code on table or opens shared link.

**Displays:**
- Event title, date, venue.
- Full rundown with times and names.
- Dress code and theme details.
- Thank-you message from the couple.

**No login required.** Read-only, mobile-optimized.

---

### UC-G02 — RSVP Online 🔲 Proposed

**Goal:** Guest confirms or declines attendance via a web form.

**Fields:** Name, attending (yes/no), meal preference, dietary restrictions, plus-one name.

**Post-conditions:** RSVP status updates in client's guest list in real time.

---

### UC-G03 — Upload Memories 🔲 Proposed

**Goal:** Guest shares photos from the event to a shared album.

**Trigger:** Post-event, guest receives a link.

**Steps:**
1. Guest opens the shared album link.
2. Uploads photos from their device.
3. Photos appear in the couple's event gallery.

---

*Document version 1.0 — based on EventEase prototype analysis.*
