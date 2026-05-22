# EventEase — Design System

This document covers all design tokens, typography, spacing, color palettes, and component patterns used across the app.

---

## Design Philosophy

EventEase targets first-time event planners in the Philippines planning emotionally significant life events (weddings, debuts, birthdays). The design language is:

- **Calm and confident** — not overwhelming, not corporate.
- **Warm and personal** — serif headings, soft palettes, generous whitespace.
- **Polished but not rigid** — elegant typography with modern layout patterns.
- **Bilingual-aware** — Filipino greetings ("Magandang umaga"), PH locations, PHP currency.

---

## CSS Variables (Design Tokens)

All tokens are defined on `:root` and live in `styles.css`. The `applyTheme()` function in `theme.jsx` overwrites these based on user palette/font/density/dark selections.

### Color Tokens

```css
:root {
  /* Primary surface colors */
  --bg:           #F8F4EF;   /* Page background */
  --surface:      #FFFFFF;   /* Card / component surface */
  --cream:        #FAF6EF;   /* Alternate surface */

  /* Brand accent colors */
  --blush:        #E8A598;   /* Primary accent (pinkish coral) */
  --blush-soft:   #F9EEEB;   /* Blush tint background */
  --blush-glow:   rgba(232, 165, 152, 0.2);  /* Focus ring */
  --sage:         #B8C9A4;   /* Secondary accent (muted green) */
  --sage-soft:    #EDF2E8;   /* Sage tint background */

  /* Text colors */
  --ink:          #2A2622;   /* Primary text */
  --ink-soft:     #7A6E68;   /* Secondary / muted text */
  --muted:        #A89C94;   /* Placeholder / disabled */

  /* Border colors */
  --border:       rgba(42, 38, 34, 0.1);        /* Subtle border */
  --border-strong: rgba(42, 38, 34, 0.18);      /* Visible border */

  /* Interaction */
  --hover:        rgba(42, 38, 34, 0.035);      /* Hover background */
}
```

### Typography Tokens

```css
:root {
  --font-serif: 'Cormorant Garamond', serif;  /* Headings, hero text */
  --font-body:  'DM Sans', sans-serif;        /* Body, UI text */
}
```

### Spacing / Density Tokens

Density affects padding and spacing throughout the app. Three levels:

| Density | Page Padding | Card Padding | Gap |
|---------|-------------|--------------|-----|
| Compact | 20px 24px   | 18px         | 14px |
| Comfy   | 28px 32px   | 24px         | 18px |
| Cozy    | 36px 44px   | 32px         | 24px |

```css
:root {
  --page-pad: 28px 32px;
  --card-pad: 24px;
  --gap: 18px;
}
```

### Border Radius Tokens

```css
:root {
  --radius-sm: 8px;
  --radius:    14px;
  --radius-lg: 22px;
  --radius-xl: 28px;
}
```

---

## Color Palettes

Five built-in palettes. Each sets the `--blush`, `--sage`, `--bg`, `--surface`, `--ink`, and related tokens.

| ID | Name | Blush | Sage | Background |
|----|------|-------|------|-----------|
| `blush-sage` | Blush & Sage (default) | `#E8A598` | `#B8C9A4` | `#F8F4EF` |
| `terracotta` | Terracotta | `#C47A5F` | `#D9B89B` | `#F7EFE5` |
| `ivory-gold` | Ivory & Gold | `#D4A574` | `#C9C2B6` | `#FAF6EE` |
| `olive-paper` | Olive & Paper | `#6B7A5A` | `#A8B98C` | `#F2EEE6` |
| `dark-gold` | Dark & Gold (dark mode) | `#D4A574` | `#897F73` | `#1F1A17` |

---

## Typography

### Font Pairings

Five pairings available via font selector:

| ID | Serif | Sans | Character |
|----|-------|------|-----------|
| `cormorant-dm` | Cormorant Garamond | DM Sans | Classic, editorial |
| `playfair-inter` | Playfair Display | Inter | High-contrast, modern |
| `bodoni-work` | Bodoni Moda | Work Sans | Fashion-forward |
| `libre-nunito` | Libre Baskerville | Nunito | Warm, approachable |
| `dm-mono` | DM Serif Display | DM Mono | Unique, structured |

### Type Scale

```
h1 (hero):      clamp(32px, 3.5vw, 48px)  | --font-serif | weight 500 | tracking -0.018em
h2 (onboarding): clamp(32px, 4vw, 38px)   | --font-serif | weight 500 | tracking -0.015em
h3 (card head): 18px                       | --font-serif | weight 500
body:           14px                        | --font-body  | weight 400 | line-height 1.5
label/tiny:     11px                        | --font-body  | weight 600 | uppercase | tracking 0.08em
tabular:        Uses tabular-nums feature
```

### Utility Classes

```css
.serif   { font-family: var(--font-serif); }
.soft    { color: var(--ink-soft); }
.tiny    { font-size: 11px; font-weight: 600; letter-spacing: 0.08em; text-transform: uppercase; color: var(--ink-soft); }
.tabular { font-variant-numeric: tabular-nums; }
```

---

## Layout

### App Shell

```
.ee-app (full viewport)
├── .ee-side (sidebar nav, 240px wide) — when navLayout === "side"
├── .ee-top  (top nav bar, full width) — when navLayout === "top"
└── .ee-main (main content area, flex: 1, scrollable)
    └── .ee-page (max-width: 1200px, margin: 0 auto, padding: var(--page-pad))
```

### Grid Patterns

```css
/* Dashboard main grid */
.ee-dash-grid {
  display: grid;
  grid-template-columns: 1.1fr 1fr;
  gap: 18px;
}

/* Supplier marketplace grid */
.ee-sup-grid {
  display: grid;
  grid-template-columns: 220px 1fr;
  gap: 18px;
}

/* Messages layout */
.ee-msg-grid {
  display: grid;
  grid-template-columns: 280px 1fr;
}

/* Print screen layout */
.ee-print-grid {
  display: grid;
  grid-template-columns: 220px 1fr 260px;
  gap: 18px;
}
```

### Responsive Breakpoints

Not yet formally implemented in prototype. Recommended for production:

```css
/* Tablet */
@media (max-width: 1024px) {
  .ee-dash-grid { grid-template-columns: 1fr; }
  .ee-side { width: 200px; }
}

/* Mobile */
@media (max-width: 768px) {
  .ee-app { flex-direction: column; }
  .ee-side { display: none; } /* Use bottom nav on mobile */
  .ee-top { display: flex; }
}
```

---

## Component Patterns

### Card

```css
.card {
  background: var(--surface);
  border: 0.5px solid var(--border);
  border-radius: var(--radius-lg);
  padding: var(--card-pad);
}

.card-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  margin-bottom: 16px;
}
```

### Button Variants

```css
/* Primary */
.btn.primary {
  background: var(--ink);
  color: var(--cream);
  padding: 10px 20px;
  border-radius: 999px;
  font-size: 13.5px;
  font-weight: 600;
}

/* Ghost */
.btn.ghost {
  background: transparent;
  border: 0.5px solid var(--border-strong);
  color: var(--ink);
}

/* Link */
.btn.link, .link {
  background: none;
  border: none;
  color: var(--ink-soft);
  font-size: 13px;
  text-decoration: underline;
  text-underline-offset: 3px;
}

/* Small modifier */
.btn.sm { padding: 7px 14px; font-size: 12px; }

/* Large modifier */
.btn.lg { padding: 14px 28px; font-size: 15px; }
```

### Chip (Filter/Tag)

```css
.chip {
  display: inline-flex;
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 12.5px;
  border: 0.5px solid var(--border-strong);
  background: var(--surface);
  cursor: pointer;
}

.chip.active {
  background: var(--ink);
  color: var(--cream);
  border-color: var(--ink);
}

.chip.sage {
  background: var(--sage-soft);
  color: var(--ink);
  border-color: var(--sage);
}
```

### Progress Bar

```css
.bar {
  background: var(--blush-soft);
  border-radius: 999px;
  overflow: hidden;
  height: 6px;
}

.bar > i {
  display: block;
  height: 100%;
  background: var(--blush);
  border-radius: 999px;
  transition: width 0.3s ease;
}

.bar.sage > i {
  background: var(--sage);
}
```

### Form Fields

```css
.field > label {
  display: block;
  font-size: 12px;
  font-weight: 600;
  color: var(--ink-soft);
  margin-bottom: 6px;
}

.field > input,
.field > select,
.field > textarea {
  width: 100%;
  padding: 11px 14px;
  border-radius: var(--radius-sm);
  border: 0.5px solid var(--border-strong);
  background: var(--surface);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 14px;
  outline: none;
  transition: border-color 0.12s;
}

.field > input:focus {
  border-color: var(--blush);
  box-shadow: 0 0 0 3px var(--blush-glow);
}
```

---

## Icon System (`theme-icons.jsx`)

Icons are custom SVG paths rendered via the `<Icon>` component.

```jsx
<Icon name="home" size={16} className="ico" />
```

**Available icons:**
`home`, `check`, `palette`, `timeline`, `note`, `users`, `pin2`, `store`, `wallet`, `chat`, `calendar`, `search`, `plus`, `edit`, `delete`, `send`, `bell`, `heart`, `star`, `sparkle`, `settings`, `eye`, `chevron`, `close`, `drag`, `filter`, `sort`, `upload`, `download`

**Adding new icons:** Add an entry to the icon map in `theme-icons.jsx`:
```jsx
const ICONS = {
  myIcon: <path d="..." />,
  // ...
};
```

---

## Theming Engine (`theme.jsx`)

The `applyTheme()` function sets all CSS variables on `:root` based on four parameters:

```ts
applyTheme({
  palette: "blush-sage",   // One of 5 palette IDs
  font:    "cormorant-dm", // One of 5 font pairing IDs
  density: "comfy",        // "compact" | "comfy" | "cozy"
  dark:    false,          // boolean
});
```

**How it works:**
1. Looks up palette → sets `--blush`, `--sage`, `--bg`, `--surface`, `--ink`, etc.
2. Looks up font pairing → injects Google Fonts link + sets `--font-serif`, `--font-body`.
3. Looks up density → sets `--page-pad`, `--card-pad`, `--gap`.
4. Dark mode → overrides bg/surface/ink tokens to dark values.

**Production:** Move from CSS variable injection to a proper theme provider (React Context or CSS-in-JS).

---

## Placeholder Components

The prototype uses two placeholder components instead of real images:

### `PhPhoto` — Placeholder Photo

Renders a gradient rectangle with a label, mimicking a styled event photo.

```jsx
<PhPhoto
  colors={["#E8A598", "#B8C9A4"]}  // Gradient colors
  kind="arch"                        // "arch" | "bloom" | "table" | "cake" | "blur"
  label="garden arch"
  style={{ height: 200 }}
/>
```

**Production:** Replace with `<img src={...} alt={...} />` using real uploaded images.

### `PhSwatch` — Placeholder Swatch

Renders a colored rectangle representing a supplier's brand tone.

```jsx
<PhSwatch colors={["#E8A598", "#B8C9A4"]} style={{ width: 46, height: 46 }} />
```

**Production:** Replace with supplier's actual thumbnail/avatar image.

---

## Motion & Animation

The prototype uses minimal animation — CSS transitions only:

```css
transition: all 0.12s ease;     /* Button hover */
transition: width 0.3s ease;    /* Progress bar fill */
backdrop-filter: blur(8px);     /* Hero glass panel */
```

**Production recommendations:**
- Use Framer Motion for page transitions, drawer slides, and modal entrances.
- Keep animations under 300ms for interactive elements.
- Respect `prefers-reduced-motion`.

---

## Accessibility Notes

The prototype is not yet fully accessible. For production:

- All interactive elements need proper ARIA labels.
- Drag-and-drop (seating + rundown) needs keyboard alternative (@dnd-kit handles this).
- Color contrast: current palette passes AA at normal text sizes, verify with tool.
- Focus rings: blush glow (`box-shadow: 0 0 0 3px var(--blush-glow)`) is applied on inputs but not all buttons.
- Add `aria-live` regions for status updates (RSVP confirmed, expense added, etc.).

---

*Design system version 1.0 — based on EventEase prototype styles.css and component analysis.*
