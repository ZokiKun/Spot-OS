# Spot OS Design System: "Classic"

A portable spec for the Spot OS **Classic** UI: a calm, Notion-style workspace. Hand this file to any app or AI builder and it should come out looking and feeling the same.

> In the Spot OS repo the source of truth is the code: tokens in `src/styles/direction-1.css`, components in `src/components/ui/`. If this file disagrees with them, the code wins, so fix this file.

> **In one sentence:** warm off-white surfaces, near-black warm text, hairline borders made of transparent ink, one blue accent, muted pastel tags, 14px system type, small radii, layered soft shadows only on floating things, and almost no decoration.

---

## 1. Principles

1. **Content first, chrome last.** Most surfaces have no border and no shadow. Structure comes from spacing, hairlines and gray text levels, not from boxes.
2. **Ink, not gray.** Borders, hovers and selected fills are *transparent* versions of the text color (`rgba(55,53,47,…)`), so they blend with any surface and tint warmly.
3. **One accent.** Blue (`#2383e2`) is for primary actions, focus, selection, links-as-actions and "today". Everything else is neutral or a muted tag color.
4. **Everything is editable in place.** Titles, cells and properties look like plain text until you hover (soft fill) or click (they become inputs or open a popover).
5. **Quiet motion.** 75–160ms fades and tiny pops. Nothing bounces. Respect `prefers-reduced-motion`.
6. **Dense but breathable.** Controls are 28–32px tall. Rows are 30–36px. Page padding is generous.

---

## 2. Design tokens

Copy this block as-is. All components below reference these variables.

```css
:root {
  /* Surfaces */
  --bg: #ffffff;                         /* page */
  --bg-sidebar: #f8f8f7;                 /* left nav */
  --bg-elevated: #ffffff;                /* menus, dialogs, cards */
  --bg-subtle: #f7f6f3;                  /* board columns, code blocks, table headers */
  --bg-hover: rgba(55, 53, 47, 0.06);    /* hover fill */
  --bg-active: rgba(55, 53, 47, 0.09);   /* pressed / current nav item / selected tab */
  --bg-input: rgba(242, 241, 238, 0.6);  /* text inputs */
  --bg-selected: rgba(35, 131, 226, 0.08);
  --callout-bg: #f7f6f3;

  /* Text */
  --text: #32302c;     /* primary */
  --text-2: #787774;   /* secondary: labels, meta, inactive nav */
  --text-3: #a5a29c;   /* tertiary: placeholders, hints, counts, empty values */
  --text-inverse: #ffffff;

  /* Lines */
  --border: rgba(55, 53, 47, 0.09);         /* hairlines, dividers */
  --border-strong: rgba(55, 53, 47, 0.16);  /* input + secondary-button outlines */

  /* Accent & semantic */
  --accent: #2383e2;
  --accent-hover: #0077d4;
  --accent-soft: rgba(35, 131, 226, 0.12);  /* focus ring, selected rows, mentions */
  --danger: #e03e3e;
  --danger-soft: #fdebec;
  --warning: #cb912f;
  --success: #448361;

  /* Elevation (only for things that float) */
  --shadow-menu: rgba(15,15,15,0.05) 0 0 0 1px, rgba(15,15,15,0.1) 0 3px 6px, rgba(15,15,15,0.2) 0 9px 24px;
  --shadow-card: rgba(15,15,15,0.04) 0 0 0 1px, rgba(15,15,15,0.03) 0 2px 4px;

  /* Tag fills (muted pastels) + text */
  --tag-default-bg: rgba(227, 226, 224, 0.5);
  --tag-gray-bg: #e3e2e0;
  --tag-brown-bg: #eee0da;
  --tag-orange-bg: #fadec9;
  --tag-yellow-bg: #fdecc8;
  --tag-green-bg: #dbeddb;
  --tag-blue-bg: #d3e5ef;
  --tag-purple-bg: #e8deee;
  --tag-pink-bg: #f5e0e9;
  --tag-red-bg: #ffe2dd;
  --tag-text: #32302c;

  /* Dots (saturated versions, for status dots, chart bars, progress) */
  --dot-default: #a3a29e;
  --dot-gray: #91918e;
  --dot-brown: #a27763;
  --dot-orange: #cc782f;
  --dot-yellow: #cb912f;
  --dot-green: #4f9768;
  --dot-blue: #2e7cd1;
  --dot-purple: #8d5bc1;
  --dot-pink: #c14c8a;
  --dot-red: #d44c47;

  /* Type */
  --font-sans: ui-sans-serif, -apple-system, BlinkMacSystemFont, "Segoe UI Variable Display", "Segoe UI",
    Helvetica, "Apple Color Emoji", Arial, sans-serif, "Segoe UI Emoji", "Segoe UI Symbol";
  --font-mono: "SFMono-Regular", Menlo, Consolas, "PT Mono", "Liberation Mono", Courier, monospace;

  color-scheme: light;
}

[data-theme="dark"] {
  --bg: #191919;
  --bg-sidebar: #202020;
  --bg-elevated: #252525;
  --bg-subtle: #202020;
  --bg-hover: rgba(255, 255, 255, 0.055);
  --bg-active: rgba(255, 255, 255, 0.09);
  --bg-input: rgba(255, 255, 255, 0.055);
  --bg-selected: rgba(35, 131, 226, 0.15);
  --callout-bg: #252525;

  --text: rgba(255, 255, 255, 0.81);
  --text-2: rgba(255, 255, 255, 0.46);
  --text-3: rgba(255, 255, 255, 0.28);

  --border: rgba(255, 255, 255, 0.094);
  --border-strong: rgba(255, 255, 255, 0.15);

  --accent-soft: rgba(35, 131, 226, 0.2);
  --danger: #ff7369;
  --danger-soft: rgba(255, 115, 105, 0.12);

  --shadow-menu: rgba(15,15,15,0.1) 0 0 0 1px, rgba(15,15,15,0.2) 0 3px 6px, rgba(15,15,15,0.4) 0 9px 24px;
  --shadow-card: rgba(255, 255, 255, 0.06) 0 0 0 1px;

  --tag-default-bg: #373737;
  --tag-gray-bg: #5a5a5a;
  --tag-brown-bg: #603b2c;
  --tag-orange-bg: #854c1d;
  --tag-yellow-bg: #89632a;
  --tag-green-bg: #2b593f;
  --tag-blue-bg: #28456c;
  --tag-purple-bg: #492f64;
  --tag-pink-bg: #69314c;
  --tag-red-bg: #6e3630;
  --tag-text: rgba(255, 255, 255, 0.85);

  color-scheme: dark;
}
```

### Theme switching

- Three modes: **System / Light / Dark**. Store the choice, set `data-theme="light|dark"` on `<html>` *before first paint* (inline script) to avoid a flash.
- Browser `theme-color`: `#ffffff` light, `#191919` dark.

### Optional colour palettes

Users can tint the app. A palette overrides only accent, sidebar and subtle surfaces; `--accent-soft` and `--bg-selected` are derived:

```css
[data-palette] { --accent-soft: color-mix(in srgb, var(--accent) 12%, transparent);
                 --bg-selected: color-mix(in srgb, var(--accent) 9%, transparent); }
[data-palette][data-theme="dark"] { --accent-soft: color-mix(in srgb, var(--accent) 20%, transparent);
                                    --bg-selected: color-mix(in srgb, var(--accent) 16%, transparent); }
```

| Palette  | Light accent / hover | Light sidebar · subtle | Dark accent / hover | Dark bg · sidebar · elevated |
|----------|----------------------|------------------------|---------------------|------------------------------|
| Default  | `#2383e2` / `#0077d4` | `#f8f8f7` · `#f7f6f3` | `#2383e2` / `#0077d4` | `#191919` · `#202020` · `#252525` |
| Ocean    | `#0f8b8d` / `#0b7476` | `#f0f6f6` · `#f2f7f7` | `#1fa3a3` / `#2bb8b7` | `#131a1b` · `#182223` · `#1d2a2b` |
| Forest   | `#3f7d4e` / `#336a41` | `#f2f6f0` · `#f3f6f1` | `#4f9a62` / `#5fae73` | `#151915` · `#1b211b` · `#222a22` |
| Sunset   | `#d4602a` / `#bd521f` | `#fbf4ee` · `#fbf6f1` | `#e0733d` / `#ee8650` | `#1b1613` · `#241c17` · `#2c231d` |
| Grape    | `#7a4cc9` / `#683bb5` | `#f6f2fb` · `#f7f4fb` | `#8f66dc` / `#a07ee6` | `#17141c` · `#1f1a26` · `#26202f` |
| Rose     | `#cc4476` / `#b53766` | `#fbf2f5` · `#fbf4f7` | `#d9568a` / `#e86d9c` | `#1b1417` · `#241a1e` · `#2c2026` |
| Graphite | `#37352f` / `#1f1e1b` | `#f3f3f2` · `#f5f5f4` | `#5c5b57` / `#6e6d68` | `#151515` · `#1d1d1d` · `#262626` |

(For palettes, callout background = subtle in light mode and = elevated in dark mode.)

---

## 3. Typography

- **Font:** the system UI stack above. No webfont by default. Optional "Studio" typeface: body in *Red Hat Text*, `h1–h3` in *Projekt Blackbird* (single weight, set `font-synthesis: none`).
- **Base:** `14px / 1.5`, antialiased (`-webkit-font-smoothing: antialiased`).
- **Numbers:** use `font-variant-numeric: tabular-nums` for every date, count, amount and stat.

| Role | Size | Weight | Notes |
|------|------|--------|-------|
| Page title (H1) | 32px mobile → 40px ≥640px | 700 | `line-height: 1.25`, `letter-spacing: -0.01em` |
| Page icon (emoji) | 44px (56px on project pages) | n/a | sits above the title |
| Page description | 15px | 400 | `--text-2`, 6px under title |
| Dialog title | 16px | 600 | |
| Settings section title | 16px | 500 | hairline under it |
| Stat value | 22px | 600 | tabular, `-0.01em` |
| Body / rows / menu items / buttons | 14px | 400 (500 for buttons, current nav, row titles in cards) | |
| Small button / chips / toast | 13px | 500 | |
| Tags | 12.5px | 400 | |
| Section label / meta / table header | 12px (header 13px) | 500 for labels | `--text-2` |
| Micro (badges, kbd) | 11px | 400–500 | |
| Long-form documents | 16px / 1.6 | | see §7 Rich text |

**Text colour hierarchy:** `--text` for content → `--text-2` for labels and secondary info → `--text-3` for placeholders, empty values ("Empty"), counts and hints. Never use pure black or pure gray.

---

## 4. Spacing, radius, elevation

**Spacing:** 4px base (Tailwind scale). Common: 2, 4, 6, 8, 10, 12, 16, 20, 24, 32, 40px.
- Gaps inside controls: 6–8px. Between page sections: 32–40px. Between a section label and its content: 8px.

**Heights (controls)**
| Thing | Height |
|-------|--------|
| Icon button | 24px (sm) / 28px (md) |
| Button | 28px (sm, default) / 32px (md) |
| Text input | 32px |
| Menu item / tab pill / picker search | 28px |
| Sidebar nav row | 30px |
| Table header | 32px; body rows ≥ 34–40px |
| Top bar | 44px |
| Command palette input | 48px |
| Tag / status pill | 20px |

**Radius**
| Use | Radius |
|-----|--------|
| Tags, checkboxes, kbd | 3–4px |
| Buttons, inputs, menu items, nav rows, popovers, cover swatches | 6px (`rounded-md`) |
| Cards, board columns, stat groups | 8px (`rounded-lg`) |
| Dialogs, command palette | 12px (`rounded-xl`) |
| Status pills, view tabs, avatars, toggles, progress | full |

**Elevation rules**
- Flat by default: page content has **no shadows**.
- Outlined surface (cards, grouped panels): `box-shadow: inset 0 0 0 1px var(--border)` (an inset ring, not a CSS border, so it doesn't change layout).
- Board/task cards: `0 0 0 1px var(--border), 0 1px 2px rgba(15,15,15,.04)`; on hover `0 0 0 1px var(--border-strong), 0 2px 6px rgba(15,15,15,.06)`.
- Floating (menus, popovers, dialogs, palette, toasts): `--shadow-menu`.
- Side peek panel: `1px` left border + `rgba(15,15,15,.04) 0 0 0 1px, rgba(15,15,15,.03) 0 3px 6px, rgba(15,15,15,.06) 0 9px 24px`.

**Overlays/backdrops:** dialogs and palette use `rgba(15,15,15,0.6)`; mobile nav drawer uses `rgba(15,15,15,0.4)`.

**Z-order:** sticky top bar 20 → side peek 30 → dialog 40 → popover/palette 50 → toasts 100.

---

## 5. Layout & app shell

```
┌──────────────┬─────────────────────────────────────────────────────────┐
│ Sidebar 240px│ Top bar 44px: [☰ mobile] [←] Breadcrumb / Crumb   [actions]│
│ bg-sidebar   ├─────────────────────────────────────────────────────────┤
│ border-right │ (optional full-bleed banner / cover)                     │
│              │                                                         │
│ Workspace ▾  │   main: padding-top 32px, bottom 96px                    │
│ 🔍 Search ⌘K │   x-padding 20px → 40px (sm) → 56px (lg) → 80px (2xl)    │
│ Home         │                                                         │
│ Calendar     │   [emoji icon 44px]                                      │
│ Projects     │   Page Title (40px bold)                                 │
│ Library      │   Description (15px, text-2)                             │
│ …            │                                                         │
│ ACTIVE PROJ. │   Content…                                               │
│ 🎨 Project A │                                                         │
│ ──────────── │                                                         │
│ ⚙ Settings  │                                                         │
└──────────────┴─────────────────────────────────────────────────────────┘
```

- **Full-height app:** `height: 100dvh; overflow: hidden`; only the main column scrolls.
- **Sidebar:** 240px wide, `--bg-sidebar`, 1px right border `--border`. Collapses to a **52px icon rail** (toggle with ⌘\ and a hover-revealed button next to the workspace name; width transitions 150ms). Under 768px it becomes a drawer: 288px wide (max 85vw), slides over a 40% backdrop, `--shadow-menu`.
  - Top: workspace switcher button (36px tall, 24px logo, 14px semibold name, `ChevronDown` 14px in `--text-3`), opens an account menu (theme: System/Light/Dark, palette, sign out).
  - Nav rows: 30px tall, 6px radius, 8px side padding, gap 8px, **icon 18px with `stroke-width: 1.8`** inside a 22px box, label 14px. Inactive `--text-2` + hover `--bg-hover`; current page `--bg-active` + `--text` + weight 500. Notification badge: red dot pill (`--dot-red`, 11px white text).
  - Sections: 20px top gap, label row 24px tall with 12px/500 `--text-2` label (sentence case, e.g. "Active projects") and optional tiny segmented control on the right.
  - Rows can be drag-reordered: 2px accent line shows the drop position, the dragged item drops to 40% opacity.
  - Footer: 1px top border, Settings row.
- **Top bar:** sticky, 44px, `background: color-mix(var(--bg) 95%)` + `backdrop-filter: blur(4px)`. Breadcrumb items are 14px links with 6px radius and hover fill, separated by a `/` in `--text-3`. Back arrow appears when there's history. Actions are right-aligned icon/small buttons.
- **Content width:** pages fill the area (no fixed max width); long-form reading surfaces may cap around 720–900px. Detail pages use a 2-column grid on `lg` (content + sticky properties rail that scrolls on its own).
- **Breakpoints:** Tailwind defaults: `sm 640`, `md 768` (sidebar appears), `lg 1024`, `xl 1280`, `2xl 1536`.
- **Covers (optional banner):** full-bleed, `height: 22vh`, min 140px, max 300px. The page icon then overlaps the cover by -76px. Cover can be an image or a gradient:
  `dusk #f6d365→#fda085→#c471a5`, `sea #a1c4fd→#4f8fd8→#22577a`, `moss #d4fc79→#96e6a1→#3d8361`, `rose #ffdde1→#ee9ca7→#b5577a`, `lilac #e0c3fc→#a18cd1→#5f4b8b`, `ink #434343→#000`, all at 135°.

---

## 6. Components

All interactive things: `transition: colors 75–100ms`. Disabled = `opacity: .4; pointer-events: none`.

### Buttons
| Variant | Style |
|---------|-------|
| **Primary** | bg `--accent`, white text, hover `--accent-hover`, shadow `inset 0 0 0 1px rgba(15,15,15,.1), 0 1px 2px rgba(15,15,15,.1)` |
| **Secondary** (default) | bg `--bg`, text `--text`, `inset 0 0 0 1px var(--border-strong)`, hover `--bg-hover` |
| **Ghost** | transparent, text `--text-2`, hover bg `--bg-hover` + text `--text` |
| **Danger** | transparent, text `--danger`, `inset 0 0 0 1px rgba(235,87,87,.5)`, hover `--danger-soft` |
| **Text action** | e.g. "+ New task": 32px tall, 14px/500 `--accent` text, hover `--accent-soft` |

Sizes: **sm** 28px tall, 8px x-padding, 13px; **md** 32px, 12px x-padding, 14px. Radius 6px, gap 6px between icon and label, weight 500, `white-space: nowrap`.

**Icon button:** 24px or 28px square, 6px radius, `--text-2`, hover `--bg-hover` + `--text`. Icon 16px. Always has `aria-label` + `title`.

### Inputs
- **Text input:** 32px tall, 10px x-padding, 14px, bg `--bg-input`, ring `inset 0 0 0 1px var(--border-strong)`, placeholder `--text-3`. **Focus:** `inset 0 0 0 1px var(--accent), 0 0 0 3px var(--accent-soft)`. No CSS outline.
- **Inline editable text** (titles, cells): looks like plain text (transparent, no border). Enter or blur commits, Escape reverts. Shift+Enter makes a newline in multiline fields.
- **Auto-growing textarea:** transparent, no resize handle, grows with content.
- **Checkbox:** 16px square, 3px radius. Off: `inset 0 0 0 1.5px var(--text-3)`, hover fill. On: `--accent` fill + white check (stroke 2.2, round caps).
- **Toggle switch:** 26×14px pill, 10px white knob, off `rgba(135,131,120,.3)`, on `--accent`, 150ms slide.
- **Global focus ring:** `:focus-visible { outline: 2px solid color-mix(in srgb, var(--accent) 50%, transparent); outline-offset: 1px; border-radius: 4px; }`
- **Text selection:** `color-mix(in srgb, var(--accent) 28%, transparent)`.

### Tags & status
- **Tag (select value):** 20px tall, 3px radius, 6px x-padding, 12.5px, fill `--tag-{color}-bg`, text `--tag-text`, truncates.
- **Status pill:** same but fully rounded, with an 8px `--dot-{color}` dot before the label (gap 6px).
- **Dot:** 8px circle in `--dot-{color}`.
- Colours: `default, gray, brown, orange, yellow, green, blue, purple, pink, red`.
- Suggested semantic mapping: Backlog/Todo = default · Active/In progress = blue · Blocked = red · Review = purple · Done/Completed = green · Archived = gray. Priority: Low gray · Medium yellow · High orange · Urgent red.

### Avatars
- Circle, fill = the person's tag colour (`--tag-{color}-bg`), text `--tag-text`, weight 500, font size ≈ 45% of the diameter. 1 initial under 22px, 2 initials above. Default 20px.
- Empty/unassigned: dashed `--border-strong` circle.
- **Stack:** overlap by -6px, each with a 2px ring in `--bg`. Show "+N" past 3.
- **Person chip:** avatar + name, gap 6px.

### Menus & popovers
- **Popover surface:** `--bg-elevated`, 6px radius, `--shadow-menu`, 4px from its anchor. Flips above when there's no room and stays 8px inside the viewport. Common width 240px. Opens with the `pop` animation.
- Only one popover chain is open at a time. Clicking outside or pressing Escape closes the topmost one.
- **Menu list:** 4px padding. **Item:** 28px tall, 8px x-padding, 6px radius, 14px, gap 8px, 16px icon in `--text-2`, optional right hint in 12px `--text-3`, a check mark when selected, hover `--bg-hover`. Danger items in `--danger`.
- **Menu label:** 12px/500 `--text-2`. **Divider:** 1px `--border` that runs edge to edge.
- **Picker** (search + options): search field on top (28px, `--bg-input`, inset `--border` ring, focus ring in accent), 1px divider, then options (max 288px tall, scrolls). Empty: "No results" 13px `--text-3`.

### Dialog (modal)
- Backdrop `rgba(15,15,15,.6)`, fades in. Panel sits **12vh from the top** (not centred), width 520px by default, max height 76vh, 12px radius, `--bg-elevated`, `--shadow-menu`, pops in.
- Header 16px/600 title + close icon button (padding `16px 20px 4px`). Body padding `12px 20px`, scrolls. Footer: 1px top border, right-aligned buttons, gap 8px, padding `12px 20px`.
- Escape and a click on the backdrop close it.
- **Confirm dialog:** use an in-app dialog (420px wide), never `window.confirm`. Cancel is Secondary. The confirming button is Primary, filled solid `--danger` when the action is destructive (hover: 15% black mixed in). This is the only solid red button; everywhere else use the Danger variant.

### Command palette (⌘K)
- Backdrop like dialog. Panel at **14vh**, max-width 620px, 12px radius.
- Input row: 18px search icon `--text-3` + 48px-tall borderless 16px input; 1px bottom border.
- Results: max 52vh, padding 6px, grouped by 12px/500 `--text-2` labels. Row 36px, 10px padding, gap 10px, 20px icon area, right-side meta in 12px `--text-3`. Keyboard-highlighted row = `--bg-hover`.

### Side peek
- Opens a record **without leaving the list**: right-side panel, full height, width `max(560px, 34vw)`, `--bg`, left hairline, slides in from 16px.
- Header 44px: `ChevronsRight` close button, "open as full page" (`Maximize2`) button, actions on the right. Body padding `24px 40px 64px` (20px sides on mobile).
- Escape or a click outside closes it. Clicking another row swaps the content instead of closing.

### Toasts
- Bottom centre, 16px from the bottom, at most 3 stacked. Dark in **both** themes: bg `#2f2f2f`, white 13px text, 8px radius, `--shadow-menu`, padding `10px 14px`, max-width 420px.
- Optional icon: error `#ff7369` (CircleAlert), success `#6fcf97` (CircleCheck). Description at 65% white. Action link `#7cb7ff`. Dismiss "×" at 60% white.
- Auto-dismiss after 3s (6s for errors or toasts with an action, e.g. "Undo").

### Tabs
- **View tabs** (switch between Table/Board/Calendar…): 28px pill buttons, 10px x-padding, 14px, gap 2px. Selected: `--bg-active` + weight 500 + `--text`. Others: `--text-2` + hover fill. Optional 16px icon and a 12px `--text-3` count. Scroll sideways with the scrollbar hidden.
- **Underline tabs** (sections of a page): 36px tall, 16px gap, bottom 1px `--border` across the row; the selected tab is 500 weight with a 2px `--text` underline bar.
- **Segmented control:** container with an inset `--border` ring and 2px padding; segments are small buttons, selected = `--bg-active`.

### Tables (database view)
- Horizontal scroll inside a container that bleeds into the page padding by 8px; min width ~660–860px.
- Header: 32px, 13px `--text-2`, 1px top and bottom borders, each column has a 14px icon + name, gap 6px.
- Rows: 1px bottom `--border`, cells with 1px left `--border` (Notion grid), hover `--bg-hover`. Selected rows are `--accent-soft`.
- Cell values are **buttons that look like values** (hover fill), and open a popover editor (status/person/date picker).
- Row checkbox appears on hover and on every row once anything is selected. Shift-click selects a range. A drag handle (`GripVertical`, `--text-3`) shows on hover.
- Empty values show "Empty" in `--text-3`. Overdue dates are `--danger`.
- Add row: a "+ New" text action at the bottom.

### List rows
- min 34px, 8px x-padding, 10px gap, 6px radius, hover fill. Left: checkbox or icon; middle: 14px title (done = `--text-3` + line-through); right: meta in 12px `--text-2` (tabular dates).

### Board (kanban)
- Columns: **272px** wide, `--bg-subtle`, 8px radius, 8px padding, 12px gap between columns, scroll sideways. Column header: status pill + count in 12px `--text-3`. Columns can be dragged to reorder.
- Cards: `--bg-elevated`, 8px radius, 10px padding, ring shadow (see §4), hover strengthens the ring. Title 14px/500 `leading-snug`; meta row 12px `--text-3`; chips row with 6px gap.
- Empty column drop target: dashed `--border-strong`, 6px radius, "Drop here" 12px `--text-3`.

### Cards & grids
- Gallery grid: 1 → 2 (sm) → 3 (xl) → 4 (2xl) columns, 12px gap.
- Bento/home tiles: 8px radius, 12px padding, inset `--border` ring, hover `--bg-hover`.

### Section card
- For a titled block of analysis on report-style pages (Reviews). 12px radius, outer hairline ring `0 0 0 1px var(--border)`, no drop shadow, padding 16px (20px from `sm`). Title 16px/600, optional 12.5px `--text-3` subtitle, optional action on the right, 16px gap before the content.
- Don't nest cards, and don't use one where a section heading and spacing would do.

### Quick add button
- The one floating action button: 48px circle, bottom right (24px in), `--accent` fill, 24px white plus that rotates 45° when open. Opens a 260px popover. Hidden for view-only members. Never add a second one.

### Stats
- **Stat row:** figures divided by hairlines, not separate cards. A grid with `gap: 1px` on a `--border` background, 8px radius, outer ring `0 0 0 1px var(--border)`. Each cell is `--bg`, padding `14px 16px`: label 12px `--text-2`, value 22px/600 tabular, sub 12px `--text-3`. Danger values `--danger`, good values `--success`.
- **Progress bar:** 4px, full radius, track `--bg-active`, fill `--dot-blue` (or `--dot-green` / `--dot-red`), width animates 300ms.
- Charts use `--dot-*` colours for marks and `--text-2/3` for axes. No gridline clutter.

### Callout
- `--callout-bg`, 6px radius, padding `14px 16px`, 14px text, optional emoji icon at 17px on the left (gap 10px).

### Section heading
- 24px row, 12px/500 `--text-2`, optional 14px icon and right-side action. Sentence case ("Recently visited", "Due this week"). Never all caps.

### Empty state
- Centred, padding `40px 24px`: optional icon in `--text-3`, title 14px/500 `--text-2`, description 13px `--text-3` (max 384px), optional action 12px below. One short, friendly sentence. No illustrations.

### Skeleton loading
- Blocks in `--bg-hover`, 4px radius, `pulse` animation. Page skeleton: a 40px title bar, a 16px line, then six 32px rows.

### Settings layout
- Section: 16px/500 title with 10px bottom padding and a 1px hairline, optional 13px `--text-2` description, 40px bottom margin.
- Row: label (14px) + description (12px `--text-2`, max 448px) on the left, control on the right. Stacks vertically on mobile. Padding 12px top and bottom.

### Keyboard hint (kbd)
- 11px, `--text-3`, 1px `--border-strong` border, 4px radius, 4px x-padding. Shown in menu hints: `⌘K`, `⌘\`, `Shift S`.

### Mentions
- `@name` inside text: 3px radius, `--accent-soft` fill, `--accent` text, weight 500, no wrapping.

---

## 7. Rich text (documents, notes, descriptions)

```css
.prose { font-size: 16px; line-height: 1.6; color: var(--text); }
.prose > * + * { margin-top: 4px; }
.prose h1 { font-size: 1.875em; font-weight: 700; line-height: 1.3; margin: 1.4em 0 4px; }
.prose h2 { font-size: 1.5em;   font-weight: 600; line-height: 1.3; margin: 1.2em 0 2px; }
.prose h3 { font-size: 1.25em;  font-weight: 600; line-height: 1.3; margin: 1em 0 2px; }
.prose > :first-child { margin-top: 0; }
.prose strong { font-weight: 600; }
.prose a { color: inherit; text-decoration: underline; text-decoration-color: var(--text-3); text-underline-offset: 2px; }
.prose a:hover { text-decoration-color: var(--text); }
.prose ul { list-style: disc; padding-left: 1.6em; }  .prose ol { list-style: decimal; padding-left: 1.6em; }
.prose blockquote { border-left: 3px solid currentColor; padding-left: 14px; margin: 6px 0; }
.prose code { font-family: var(--font-mono); font-size: 85%; background: rgba(135,131,120,.15); color: #eb5757; border-radius: 4px; padding: .2em .4em; }
.prose pre { font-family: var(--font-mono); font-size: 13px; background: var(--bg-subtle); border-radius: 4px; padding: 16px 20px; overflow-x: auto; }
.prose hr { border: 0; border-top: 1px solid var(--border-strong); margin: 14px 0; }
.prose img { max-width: 100%; border-radius: 4px; margin: 6px 0; }
.prose th, .prose td { border: 1px solid var(--border-strong); padding: 6px 10px; text-align: left; font-size: 14px; }
/* to-do lists: 14px accent checkboxes; checked items go --text-3 + line-through */
/* empty-line placeholder: attr(data-placeholder) in --text-3, e.g. "Type '/' for commands…" */
```

---

## 8. Iconography & imagery

- **Icons:** [Lucide](https://lucide.dev), outline style. 16px in buttons, menus and toolbars; 14px in table headers and meta; **18px with `stroke-width: 1.8` in the sidebar**. Icons inherit `currentColor`, usually `--text-2`.
- Nav set: Home `House`, Calendar `CalendarDays`, Projects `FolderKanban`, Library `Library`, Reviews `ClipboardCheck`, Activity `Activity`, Docs `BookOpen`, Settings `Settings`, Search `Search`.
- **Emoji as page/project icons:** pages and projects can carry an emoji (44–56px on the page, 15px in the sidebar). This is the main source of colour and personality.
- **Logo:** a single-colour mark painted with `currentColor` (CSS mask) so it follows light/dark mode.
- No stock illustrations, no gradients in UI chrome (gradients only appear in optional covers).

---

## 9. Motion

```css
@keyframes fade-in  { from { opacity: 0 } to { opacity: 1 } }
@keyframes pop-in   { from { opacity: 0; transform: translateY(-2px) scale(.99) } to { opacity: 1; transform: none } }
@keyframes slide-in-right { from { opacity: 0; transform: translateX(16px) } to { opacity: 1; transform: none } }

.anim-fade { animation: fade-in 120ms ease-out; }                           /* backdrops */
.anim-pop  { animation: pop-in 120ms ease-out; }                            /* menus, dialogs, toasts */
.anim-peek { animation: slide-in-right 160ms cubic-bezier(.2,.8,.2,1); }    /* side peek */

@media (prefers-reduced-motion: reduce) { .anim-fade, .anim-pop, .anim-peek { animation: none; } }
```

- Hover/colour: 75–100ms. Toggles and sidebar width: 150ms. Progress width: 300ms.
- Closing has no exit animation; things just disappear.
- Optional: a soft notification chime that the user can choose or turn off.

---

## 10. Interaction patterns

- **Hover reveals:** secondary controls (drag handles, row checkboxes, "collapse sidebar", "add cover") are hidden until the parent is hovered (`opacity: 0 → 1`). On touch screens show them at ~60% opacity.
- **Click a value to edit it.** Properties sit in label/value rows (`min-height: 30px`, 6px radius, hover fill); clicking opens a popover editor.
- **Open in a side peek, expand to a full page.**
- **Keyboard:** ⌘K search/command palette, ⌘\ toggle sidebar, Escape closes the topmost layer, Enter commits, arrow keys move through palette and picker results.
- **Undo instead of asking:** for reversible actions show a toast with "Undo". Only use a confirm dialog for destructive, permanent actions.
- **Drag and drop:** rows, sidebar items, kanban cards and columns. Show a 2px accent insertion line or an `--accent-soft` fill with an accent inset ring on the drop target. The dragged item goes to 40% opacity.
- **Optimistic UI:** apply changes immediately and show an error toast if saving fails.
- **Print:** hide chrome (`.no-print`), white background.

---

## 11. Voice & copy

- Sentence case everywhere ("New project", "Active projects"). No ALL CAPS labels.
- Short, plain, friendly. "You're not on any active project", "No results", "Spot OS couldn't load the workspace", "Try again".
- Use curly apostrophes and quotes (’ “ ”) and an ellipsis character (…).
- Placeholders read like hints: "Search for an option…", "Type a name…".
- Empty fields say "Empty". Unassigned people say "Unassigned".

---

## 12. Do / Don't

| Do | Don't |
|----|-------|
| Use transparent ink (`rgba(55,53,47,…)`) for borders and hovers | Use solid grays like `#ddd` or `#e5e7eb` |
| Draw outlines with `inset box-shadow` rings | Add borders that shift layout |
| Keep one accent colour | Use the accent for decoration or big fills |
| Use muted pastel tags + saturated dots | Use bright, saturated chip backgrounds |
| Keep shadows for floating layers | Put drop shadows on every card |
| Use 14px body and 6px radii | Use 16px+ UI text or 12px+ radii on small controls |
| Divide stats with hairlines | Build a wall of KPI cards |
| Use sentence case and short copy | Shout in caps or write long helper paragraphs |
| Use emoji page icons for personality | Add illustrations, glassmorphism or gradient buttons |

---

## 13. Tailwind v4 mapping (optional)

If the target app uses Tailwind, expose the tokens like this, then use `bg-bg`, `bg-sidebar`, `bg-hover`, `bg-active`, `text-fg`, `text-fg-2`, `text-fg-3`, `border-line`, `bg-accent`, `shadow-menu`, and so on.

```css
@import "tailwindcss";
@custom-variant dark (&:where([data-theme="dark"], [data-theme="dark"] *));

@theme inline {
  --color-bg: var(--bg);
  --color-sidebar: var(--bg-sidebar);
  --color-elevated: var(--bg-elevated);
  --color-subtle: var(--bg-subtle);
  --color-hover: var(--bg-hover);
  --color-active: var(--bg-active);
  --color-input: var(--bg-input);
  --color-selected: var(--bg-selected);
  --color-fg: var(--text);
  --color-fg-2: var(--text-2);
  --color-fg-3: var(--text-3);
  --color-line: var(--border);
  --color-line-strong: var(--border-strong);
  --color-accent: var(--accent);
  --color-accent-hover: var(--accent-hover);
  --color-accent-soft: var(--accent-soft);
  --color-danger: var(--danger);
  --color-danger-soft: var(--danger-soft);
  --color-callout: var(--callout-bg);
  --shadow-menu: var(--shadow-menu);
  --shadow-card: var(--shadow-card);
}
```

Reference class strings:

```text
Primary button   inline-flex h-7 items-center gap-1.5 rounded-md bg-accent px-2 text-[13px] font-medium text-white hover:bg-accent-hover
Secondary button inline-flex h-7 items-center gap-1.5 rounded-md bg-bg px-2 text-[13px] font-medium shadow-[inset_0_0_0_1px_var(--border-strong)] hover:bg-hover
Input            h-8 w-full rounded-md bg-input px-2.5 text-[14px] shadow-[inset_0_0_0_1px_var(--border-strong)] outline-none placeholder:text-fg-3 focus:shadow-[inset_0_0_0_1px_var(--accent),0_0_0_3px_var(--accent-soft)]
Nav row          flex h-[30px] items-center gap-2 rounded-md px-2 text-[14px] text-fg-2 hover:bg-hover   (active: bg-active font-medium text-fg)
Menu item        flex h-7 w-full items-center gap-2 rounded-md px-2 text-[14px] hover:bg-hover
Popover          rounded-md bg-elevated shadow-menu
Dialog           max-w-[520px] rounded-xl bg-elevated shadow-menu   (backdrop bg-[rgba(15,15,15,0.6)], top 12vh)
Tag              inline-flex h-5 items-center rounded-[3px] px-1.5 text-[12.5px] tag-{color}
Status pill      inline-flex h-5 items-center gap-1.5 rounded-full pl-1.5 pr-2 text-[12.5px] tag-{color} + size-2 rounded-full dot-{color}
Card             rounded-lg bg-elevated p-2.5 shadow-[0_0_0_1px_var(--border),0_1px_2px_rgba(15,15,15,0.04)]
Page title       text-[32px] sm:text-[40px] font-bold leading-tight tracking-[-0.01em]
Section label    text-[12px] font-medium text-fg-2
Page padding     px-5 sm:px-10 lg:px-14 2xl:px-20 pt-8 pb-24
```

---

## 14. Quick prompt for another builder

> Build the UI in a calm, Notion-like "Classic" style. Use the tokens in this file exactly. White page (`#fff`) with a `#f8f8f7` 240px left sidebar and a 44px sticky breadcrumb top bar. System font at 14px/1.5, warm near-black text `#32302c`, secondary `#787774`, tertiary `#a5a29c`. Borders and hovers are transparent ink `rgba(55,53,47,.09/.06)`. One blue accent `#2383e2` for primary buttons, focus rings and selection. Muted pastel tags (20px, 3px radius) and status pills with coloured dots. 6px radius on controls, 8px on cards, 12px on dialogs. Shadows only on menus, dialogs and toasts. Large 40px bold page titles with an emoji icon above. Inline-editable fields, side-peek panels, a ⌘K command palette, dark toasts at the bottom centre. Full dark mode via `data-theme="dark"`. Lucide icons. Animations of 120–160ms.
