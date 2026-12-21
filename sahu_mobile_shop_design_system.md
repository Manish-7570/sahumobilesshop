---
name: "Sahu Mobile Shop — Precision Glass"
description: "Apple-inspired minimalist & glassmorphic design system for Sahu Mobile Shop, supporting both crisp daylight and deep titanium dark mode."
---

## Overview

**Sahu Mobile Shop — Precision Glass** pairs Apple-inspired hardware minimalism with frosted glassmorphism. Designed for a full-service mobile destination—spanning flagship new smartphones, certified pre-owned devices, curated accessories, and same-day express repairs—the interface relies on generous negative space, crisp typographic hierarchy, and tactile product photography.

The system is **light-mode first** with a complete, deliberate **dark-mode** counterpart using deep titanium neutrals (`#10131A` / `#181C23`) rather than pure black, ensuring effortless readability in both modes.

## Colors

The palette anchors on **Precision Blue** (`#0059B5` light / `#ABC7FF` dark) for primary actions and active states, paired with cool slate-tinted neutrals that evoke anodized aluminum and ceramic glass. **Warm Amber** (`tertiary`) is reserved sparingly for limited-time festival/exchange offers, while semantic green (`success`) and WhatsApp green (`whatsapp`) are used strictly for stock status, verified ratings, and direct WhatsApp actions.

```yaml
colors:
  success: "#15803D"
  warning: "#B45309"
  whatsapp: "#128C7E"
  light:
    primary: "#0059B5"
    on-primary: "#FFFFFF"
    primary-container: "#0071E3"
    on-primary-container: "#FCFBFF"
    secondary: "#465E8B"
    on-secondary: "#FFFFFF"
    secondary-container: "#B4CCFF"
    on-secondary-container: "#3E5682"
    tertiary: "#9B3F00"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#C25100"
    on-tertiary-container: "#FFFAF9"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F9F9FF"
    on-background: "#181C23"
    surface: "#F9F9FF"
    surface-dim: "#D8D9E3"
    surface-bright: "#F9F9FF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F3FD"
    surface-container: "#ECEDF7"
    surface-container-high: "#E6E8F2"
    surface-container-highest: "#E0E2EC"
    on-surface: "#181C23"
    surface-variant: "#DDE2F2"
    on-surface-variant: "#414753"
    outline: "#717785"
    outline-variant: "#C1C6D6"
    inverse-surface: "#2D3038"
    inverse-on-surface: "#EFF0FA"
    inverse-primary: "#ABC7FF"
  dark:
    primary: "#ABC7FF"
    on-primary: "#002F66"
    primary-container: "#0071E3"
    on-primary-container: "#FCFBFF"
    secondary: "#AEC7F9"
    on-secondary: "#14305A"
    secondary-container: "#2E4772"
    on-secondary-container: "#9DB5E7"
    tertiary: "#FFB693"
    on-tertiary: "#562000"
    tertiary-container: "#C25100"
    on-tertiary-container: "#FFFAF9"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#10131A"
    on-background: "#E0E2EC"
    surface: "#10131A"
    surface-dim: "#10131A"
    surface-bright: "#363941"
    surface-container-lowest: "#0B0E15"
    surface-container-low: "#181C23"
    surface-container: "#1C2027"
    surface-container-high: "#272A31"
    surface-container-highest: "#32353C"
    on-surface: "#E0E2EC"
    surface-variant: "#414753"
    on-surface-variant: "#C1C6D6"
    outline: "#8B919F"
    outline-variant: "#414753"
    inverse-surface: "#E0E2EC"
    inverse-on-surface: "#2D3038"
    inverse-primary: "#005CBB"
```

## Typography

A three-role Google Fonts system: **Geist** delivers tight, authoritative Neo-Grotesque headlines; **Plus Jakarta Sans** provides warm, geometric legibility for body copy and controls; **Geist Mono** renders storage capacities, IMEI/SKU codes, and tabular INR (`₹`) pricing with technical precision.

```yaml
typography:
  display-lg:
    fontFamily: "Geist"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 62px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Geist"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.75px
  headline-lg:
    fontFamily: "Geist"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.75px
  headline-lg-mobile:
    fontFamily: "Geist"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Geist"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Geist"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.1px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.2px
  mono-md:
    fontFamily: "Geist Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop screens use a centered **12-column grid** (`max-w-7xl`, `1280px` container) with generous `24px` (`gutter-lg`) gutters and `64px` (`section`) vertical rhythm between major storefront bands. Admin views tighten to `16px` (`gutter-md`) gutters with a persistent `256px` sidebar on desktop that collapses behind a menu toggle on mobile.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy relies on **tonal surface stepping** (`surface` → `surface-container-low` → `surface-container-lowest`) paired with **frosted glassmorphism** (`backdrop-blur-md` and semi-transparent surface fills with `1px` `outline-variant` hairline borders) on sticky navigation bars, floating hero callouts, and interactive drawers. Avoid heavy drop shadows; use subtle ambient elevation only for floating modals and sticky toolbars.

## Shapes

Generous, hardware-inspired corner radii echo modern smartphone silhouettes: `20px` (`lg`) for product and bento cards, `12px` (`DEFAULT`) for inputs and admin containers, and `9999px` (`full`) for primary pill CTAs and filter chips.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 28px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, physical, and understated—mirroring iOS spring deceleration. Only `transform`, `opacity`, and color properties animate; layout properties never transition. Honor `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 320ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  surface-exit:
    duration: 180ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
  hero-reveal:
    duration: 500ms
    delay: 50ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, knowledgeable, and reassuring—never pushy or buzzword-heavy. Let specs, warranty terms, and transparent pricing speak.
- **Capitalisation:** Sentence case for headings, nav items, and body copy; concise verb-first CTAs (`Explore Devices`, `Chat on WhatsApp`, `Book Same-Day Repair`, `Add Product`).
- **Pricing & Metrics:** Always format Indian Rupees with `₹` and Indian comma grouping (`₹1,34,900`), styled with `tabular-nums` and `Geist Mono` for alignment.
- **Trust Signals:** Pair every pre-owned phone with its battery health % and warranty period (e.g., `96% Battery • 6-Mo Warranty`), and every repair card with turnaround time (`45 min Express`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
