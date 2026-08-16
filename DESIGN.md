# SAMUDRA-X — Design Guide

Design language for the Live Voyage Dashboard. Quiet, dense, data-first. The interface should
look like an operations console someone uses for eight hours a day, not a marketing page.

## Principles

1. **Data over decoration.** Every pixel carries a number, a label or a boundary.
2. **One accent.** Blue marks the primary action, the active nav item and the active route only.
3. **Hairlines, not shadows.** Structure comes from 1px borders and background steps.
4. **Restraint in motion.** Colour/opacity transitions only; no entrance animations.
5. **Neutral tone of voice.** "Simulate weather change", not "Unleash the storm".

## Colour

Tokens live in `src/styles.css` as oklch values, exposed through `@theme inline`. Never write
raw colour utilities (`text-white`, `bg-[#fff]`) in components.

| Token | Light | Role |
| --- | --- | --- |
| `background` | near-white grey | app canvas |
| `card` | white | every panel |
| `surface` | light grey | table headers, map well |
| `border` | grey hairline | all separators |
| `foreground` / `muted-foreground` | near-black / grey | primary vs secondary text |
| `primary` | blue (≈ #2563eb) | primary button, active nav, planned route |
| `success` / `info` / `warning` / `danger` | soft tints | status pills only |

Status pills use tinted backgrounds with a darker text of the same hue — never saturated fills.
Dark mode is a full second palette on `.dark`, toggled from the sidebar; map tiles are inverted
via CSS filter so the basemap follows the theme.

## Typography

Inter only, loaded via `<link>` in `src/routes/__root.tsx`.

| Use | Size / weight |
| --- | --- |
| Page title | 24px, regular label + semibold value |
| Card title | 16px semibold |
| Body / table cell | 14px regular |
| Secondary and captions | 12px, muted |
| Section labels in sidebar | 11px, uppercase, tracked |

No display faces, no letterspaced headlines, no all-caps outside sidebar section labels.

## Space and shape

- Sidebar: fixed 216px, own background and right hairline.
- Content: max width 1180px, 24px page padding, 20px gap between cards.
- Cards: 12px radius (`--radius: 0.75rem`), 24px horizontal padding, 20px vertical.
- Controls: 8px radius, 32–36px tall, 12px horizontal padding.
- Grid rhythm: full-width details card → 2/3 + 1/3 row → 1/2 + 1/2 row.

## Components

- **SidebarNav** — logo, grouped nav items with 16px icons, badge on Alerts, dark-mode switch pinned bottom.
- **TopBar** — 64px tall, notification button + avatar with name/email.
- **VoyageHeader** — breadcrumb, large voyage ID with copy button, right-aligned primary button.
- **VoyageDetailsCard** — one-row table, grey header strip with rounded ends, status pill in last cell.
- **LiveTrackingCard** — Leaflet map in a bordered well with floating zoom / recenter / expand
  controls, four stat cells beneath, and the "Simulate weather change" secondary button in the header.
- **VoyageProgressCard** — numbered waypoint timeline; completed nodes filled blue, pending nodes outlined.
- **VesselCargoCard** — contact row with two buttons, then a 2-column definition list.
- **OceanConditionsCard** — four-row table with status pills and a fuel-impact column.

## Do not

- Gradients, glows, glassmorphism, coloured card backgrounds.
- Emoji, decorative icon bubbles, illustrations.
- More than one accent colour on a screen.
- Marketing copy, exclamation marks, "AI-powered" language.
- Hardcoded hex values in components (map polyline colours are the one deliberate exception,
  since Leaflet paints to canvas).