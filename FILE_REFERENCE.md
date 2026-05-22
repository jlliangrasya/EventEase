# EventEase — File Reference

Per-file purpose, exported symbols, state, and developer notes.

---

## `EventEase.html`
**Type:** Entry point / shell

Single HTML file that loads React from CDN and inlines all scripts in dependency order. In production, this becomes `index.html` in a Vite project.

**Script load order:**
1. `styles.css`
2. `data.js`
3. `theme-icons.jsx`
4. `theme.jsx`
5. `tweaks-panel.jsx`
6. `components.jsx`
7. All `screen-*.jsx` files
8. `program-card.jsx`
9. `supplier-app.jsx`
10. `app.jsx` (mounts to `#root`)

---

## `app.jsx`
**Type:** Root app shell

**Exports:** `App` (mounted to DOM), `Sidebar`, `TopNav`, `TweaksUI`

**Responsibilities:**
- Defines `TWEAK_DEFAULTS` and `NAV` arrays
- Manages global state: `route`, `supRoute`, `onboarded`, `viewedSupplierId`, `eventState`
- Role gate: if `role === "supplier"`, renders `<SupplierApp>` instead of client shell
- Onboarding gate: if not `onboarded`, renders `<ScreenOnboarding>`
- Main layout: `<Sidebar>` or `<TopNav>` + `<main>` with screen router
- `<TweaksUI>` overlay (dev panel)
- Theme application via `applyTheme()` on mount and tweak changes
- Event type mutation: updates title/subtitle when eventType tweak changes

**Key state:**
```ts
t: TweakState          // All UI preference tweaks
route: string          // Active client route
supRoute: string       // Active supplier route
onboarded: boolean     // Whether onboarding wizard completed
viewedSupplierId: string | null  // For supplier detail screen
eventState: EventData  // Live event data (mutated by onboarding)
```

**Production changes needed:**
- Replace `useTweaks` + TweaksUI with user preferences API + Settings screen
- Replace `route` with React Router routes
- Replace `eventState` local state with API-fetched event data
- Replace `onboarded` with auth + user profile check

---

## `supplier-app.jsx`
**Type:** Supplier portal shell

**Exports (window):** `SupplierApp`

**Responsibilities:**
- Defines `SUP_NAV` array (8 supplier nav items)
- Manages `route` within supplier portal
- Renders `<SupplierSidebar>` + screen router for all `screen-sup-*.jsx` screens
- Sidebar shows studio identity card (name, category, location, rating, established)
- Sidebar shows "Next on calendar" reminder

**Supplier nav items:** Dashboard, Inquiries (with badge), Clients, Contracts, Calendar, Portfolio, Reviews, Profile

---

## `data.js`
**Type:** Mock data / global store

**Exports (window):** `EE_DATA`

**Contents:**
```ts
EE_DATA = {
  user: User,
  event: Event,
  stats: StatItem[],
  colorThemes: ColorTheme[],      // 16 palettes
  conceptThemes: ConceptTheme[],  // 15+ concept worlds
  themes: PrintTheme[],           // 8 themes for program card renderer
  checklist: ChecklistItem[],
  rundown: RundownItem[],
  budgetCats: BudgetCategory[],
  budgetLines: BudgetLine[],
  guests: Guest[],
  floorplan: { tables: SeatingTable[], fixtures: Fixture[] },
  supplierCategories: string[],
  suppliers: Supplier[],
  threads: MessageThread[],
  activeThreadId: string,
  conversation: Message[],
  supplier: {                     // Supplier portal persona
    profile: SupplierProfile,
    bookings: Booking[],
    clients: SupplierClient[],
    contracts: Contract[],
    inquiries: Inquiry[],
    portfolio: PortfolioItem[],
    reviews: Review[],
  }
}
```

**Production:** This entire file is replaced by API calls. Keep as seed data for development.

---

## `components.jsx`
**Type:** Shared UI component library

**Exports (window):** All components listed below

| Component | Props | Description |
|-----------|-------|-------------|
| `PageHead` | `title, sub, actions` | Screen header with title, subtitle, right-aligned action buttons |
| `Stat` | `label, value, sub, accent` | KPI metric tile card |
| `Avatar` | `initials, size, colors` | Circular avatar with gradient background and initials |
| `PhPhoto` | `colors, kind, label, style` | Placeholder photo (colored SVG gradient with motif) |
| `PhSwatch` | `colors, style` | Two-color gradient swatch rectangle |

**Helper functions exported:**
- `peso(n)` — formats number as "₱1,234,567"
- `pesoK(n)` — formats as "₱850k"
- `Icon` — re-exported from theme-icons

---

## `theme.jsx`
**Type:** Theme engine

**Exports (window):** `applyTheme`, `EE_FONTS`, `useTweaks`

**`applyTheme({ palette, font, density, dark })`:**
Mutates `:root` CSS variables based on the four parameters. Called on mount and whenever a tweak changes.

**`EE_FONTS`:**
Dictionary of font pairing configs, each with:
```ts
{ label: string, serif: string, body: string, googleUrl: string }
```

**`useTweaks(defaults)`:**
Custom hook that manages a flat tweaks state object with a setter that accepts both key-value and object patch forms:
```ts
const [t, setT] = useTweaks(TWEAK_DEFAULTS);
setT('palette', 'terracotta');
setT({ dark: true, palette: 'dark-gold' });
```

---

## `theme-icons.jsx`
**Type:** Icon library

**Exports (window):** `Icon`

**`<Icon name="home" size={16} className="ico" />`**

Renders an SVG icon from the internal icon map. Each icon is a `<path>` element inside a `<svg viewBox="0 0 24 24">`.

**Icon names:** home, check, palette, timeline, note, users, pin2, store, wallet, chat, calendar, search, plus, edit, delete, send, bell, heart, star, sparkle, settings, eye, chevron, close, drag, filter, sort, upload, download, and more.

---

## `tweaks-panel.jsx`
**Type:** Dev/demo overlay panel

**Exports (window):** `TweaksPanel`, `TweakSection`, `TweakRadio`, `TweakSelect`, `TweakToggle`, `TweakColor`, `TweakButton`

Renders a floating panel (toggled by a gear/dot icon in the corner) with controls for:
- Role (client/supplier)
- Palette, font, dark mode
- Density, navigation style
- Event type
- Replay onboarding

**Production:** Remove entirely from production. Settings move to a proper screen.

---

## `screen-onboarding.jsx`
**Type:** Client screen

**Exports (window):** `ScreenOnboarding`

**Props:** `onComplete(data: OnboardingData): void`

4-step wizard. See FEATURES.md for full spec.

---

## `screen-dashboard.jsx`
**Type:** Client screen

**Exports (window):** `ScreenDashboard`

**Props:** `go(route: string): void`, `eventState: Event`

Main client landing screen. See FEATURES.md.

**Helper function:** `peso(n)` used internally for budget formatting.

---

## `screen-checklist.jsx`
**Type:** Client screen

**Exports (window):** `ScreenChecklist`

**Props:** none (reads from `EE_DATA`)

Phase-grouped task list. Full CRUD for checklist items.

---

## `screen-theme.jsx`
**Type:** Client screen

**Exports (window):** `ScreenTheme`

**Props:** `go(route: string): void`

4-tab theme picker: Concept, Color, Mix & Match, Custom.

**Sub-components (local):**
- `ConceptTab` — concept theme card grid + detail panel
- `ColorTab` — color palette grid
- `MixTab` — side-by-side picker
- `CustomTab` — custom theme builder + saved themes list

---

## `screen-program.jsx`
**Type:** Client screen

**Exports (window):** `ScreenProgram`

**Props:** `go(route: string): void`

Drag-to-reorder rundown timeline. Uses HTML5 drag API (not @dnd-kit).

**Note:** `@dnd-kit` is recommended for production for better touch support and accessibility.

---

## `program-card.jsx`
**Type:** Shared component

**Exports (window):** `ProgramCard` (and themed sub-renderers)

Renders the event rundown as a styled program card. Used by `screen-print.jsx`.

Each theme (garden, bond-007, enchanted-forest, etc.) has its own render function that takes the same `program` data and applies a unique visual style.

---

## `screen-print.jsx`
**Type:** Client screen

**Exports (window):** `ScreenPrint`

**Props:** `eventState: Event`

Digital program generator with live theme-switched preview. See FEATURES.md.

---

## `screen-guests.jsx`
**Type:** Client screen

**Exports (window):** `ScreenGuests`

**Props:** none

Full guest list manager with RSVP tracking, bulk select, and invitation sender.

**Local sub-component:** `GmailComposeModal` — styled compose modal.

---

## `screen-seating.jsx`
**Type:** Client screen

**Exports (window):** `ScreenSeating`

**Props:** none

Drag-and-drop floor plan with table management and guest assignment.

**Constants:** `CANVAS_W = 1000`, `CANVAS_H = 680`

**Local sub-components:**
- `TableShape` — renders round/rect/sweetheart table SVG
- `GuestRail` — unassigned guest list with drag handles

---

## `screen-suppliers.jsx`
**Type:** Client screen

**Exports (window):** `ScreenSuppliers`

**Props:** `onOpenProfile(supplierId: string): void`

Supplier marketplace with filters, search, and save functionality.

---

## `screen-supplier-detail.jsx`
**Type:** Client screen

**Exports (window):** `ScreenSupplierDetail`

**Props:** `supplierId: string`, `onBack(): void`

Full supplier profile view with portfolio, packages, and reviews.

---

## `screen-budget.jsx`
**Type:** Client screen

**Exports (window):** `ScreenBudget`

**Props:** none

Budget planner with category breakdown and line item CRUD.

**Key computed value:** `catSpent` — memoized map of category ID → total spent, computed from `lines`.

---

## `screen-messages.jsx`
**Type:** Client screen

**Exports (window):** `ScreenMessages`

**Props:** none

Two-panel messaging interface with thread list and conversation view.

---

## `screen-sup-dashboard.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupDashboard`

**Props:** `go(route: string): void`

Supplier home screen with revenue hero, stats, and activity panels.

---

## `screen-sup-inquiries.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupInquiries`

Lead inbox with status tracking and reply/quote flow.

---

## `screen-sup-clients.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupClients`

Active and past client list.

---

## `screen-sup-contracts.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupContracts`

Contract list + template picker + clause-by-clause editor.

**View states:** List view ↔ Editor view ↔ New contract flow (toggled by `activeId` and `creating` flags).

**Local sub-components:**
- `ContractList` — table view of all contracts
- `ContractEditor` — clause editor for a specific contract
- `NewContractFlow` — step-by-step creation wizard with template selection

---

## `screen-sup-calendar.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupCalendar`

Monthly calendar with booked dates and upcoming event list.

---

## `screen-sup-portfolio.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupPortfolio`

Photo/video portfolio grid with upload and management.

---

## `screen-sup-reviews.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupReviews`

Client review list with aggregate rating and supplier response editor.

---

## `screen-sup-profile.jsx`
**Type:** Supplier screen

**Exports (window):** `ScreenSupProfile`

Supplier storefront/listing editor.

---

## `styles.css`
**Type:** Global stylesheet

**Contents:**
- CSS reset / base styles
- Design token variables on `:root`
- Layout: `.ee-app`, `.ee-side`, `.ee-top`, `.ee-main`, `.ee-page`
- Grid layouts: `.ee-dash-grid`, `.ee-sup-grid`, `.ee-msg-grid`, `.ee-print-grid`
- Component classes: `.card`, `.card-head`, `.btn`, `.chip`, `.bar`, `.field`, `.row`, `.col`, `.between`
- Typography utilities: `.serif`, `.soft`, `.tiny`, `.tabular`
- Sidebar and nav: `.brand`, `.event-meta`, `.nav-section`, `.nav-item`, `.helper`
- Avatar, stat tile styles

---

*File reference version 1.0 — based on EventEase prototype source analysis.*
