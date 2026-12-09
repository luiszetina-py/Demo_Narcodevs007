---
name: "Hotel Zócalo Central"
description: "Neoclassical heritage & contemporary Mexican warmth editorial design system for Hotel Zócalo Central in Centro Histórico, CDMX."
---

## Overview

Hotel Zócalo Central embodies **Neoclassical Heritage & Contemporary Mexican Warmth**—an editorial luxury hospitality aesthetic inspired by high-craft architectural publications and bespoke design studios. The system pairs tactile, sun-baked limestone and parchment surfaces with crisp 1px architectural hairline borders, generous asymmetric whitespace, and refined serif typography.

- **Brand Personality:** Cultured, architectural, warm, unhurried, and authentically Mexican.
- **Design Style:** Editorial Minimalism with architectural hairline grids, flat tactile surfaces, and high-contrast typographic hierarchy.
- **Do's:** Use flat tonal surfaces (`#F6F3EC`, `#EDE8DD`, `#161615`), 1px `#DCD6C8` hairline borders, subtle `2px` corners, and generous breathing room.
- **Don'ts:** Strictly NO generic SaaS gradients, NO neon accents, NO cluttered popups, NO glassmorphism/backdrop-blur, and NO heavy drop shadows.

## Colors

The palette draws from the historic 1890 cantera stonework and sunlit courtyards of Centro Histórico, anchored by warm terracotta (`#B55434`) and deep botanical green (`#24382E`).

- **Primary (`#B55434`):** Terracotta accent reserved for primary booking CTAs, key highlights, and interactive focus.
- **Secondary (`#24382E`):** Deep heritage green for secondary accents and architectural contrast.
- **Surfaces:** Primary light canvas (`#F6F3EC`), elevated editorial surface (`#EDE8DD`), and dark editorial contrast section (`#161615`).
- **Ink & Borders:** Deep charcoal ink (`#181715`), muted stone copy (`#57534A`), and crisp hairline dividers (`#DCD6C8`).

```yaml
colors:
  primary: "#B55434"
  on-primary: "#FFFFFF"
  primary-hover: "#9D4224"
  secondary: "#24382E"
  on-secondary: "#F6F3EC"
  surface: "#F6F3EC"
  on-surface: "#181715"
  surface-elevated: "#EDE8DD"
  on-surface-elevated: "#181715"
  surface-dark: "#161615"
  on-surface-dark: "#F6F3EC"
  ink-secondary: "#57534A"
  ink-dark-muted: "#C9C6C0"
  outline: "#DCD6C8"
  error: "#BA1A1A"
  on-error: "#FFFFFF"
```

## Typography

Three Google Fonts establish an unmistakable editorial hierarchy: **Cormorant Garamond** (light & regular weights, `-0.02em` tracking) for display and section headlines, **Plus Jakarta Sans** for clean UI navigation and body prose, and **JetBrains Mono** (uppercase, `0.08em` tracking) for architectural coordinates, room dimensions, pricing, and metadata.

```yaml
typography:
  display-xl:
    fontFamily: "Cormorant Garamond"
    fontSize: 60px
    fontWeight: 400
    lineHeight: 64px
    letterSpacing: -0.02em
  display-xl-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 32px
    fontWeight: 400
    lineHeight: 38px
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 48px
    fontWeight: 300
    lineHeight: 54px
    letterSpacing: -0.02em
  display-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 30px
    fontWeight: 300
    lineHeight: 36px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: "Cormorant Garamond"
    fontSize: 36px
    fontWeight: 400
    lineHeight: 42px
    letterSpacing: -0.02em
  headline-lg-mobile:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: "Cormorant Garamond"
    fontSize: 28px
    fontWeight: 400
    lineHeight: 34px
    letterSpacing: -0.015em
  headline-sm:
    fontFamily: "Cormorant Garamond"
    fontSize: 22px
    fontWeight: 500
    lineHeight: 28px
    letterSpacing: -0.01em
  body-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0em
  body-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0em
  body-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0em
  label-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0.01em
  mono-sm:
    fontFamily: "JetBrains Mono"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.08em
  mono-xs:
    fontFamily: "JetBrains Mono"
    fontSize: 10px
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.08em
```

## Layout & Spacing

Designed for a 1440px desktop editorial canvas with generous outer margins (`64px`), structured 12-column grids, and crisp 1px architectural dividers. Spacing follows an 8px rhythmic base scale.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-md: 72px
  section-lg: 96px
  page-margin: 64px
```

## Elevation & Depth

Tactile flat surfaces only—no drop shadows or blurred glass overlays. Depth and hierarchy are achieved strictly through surface tonal shifts (`#F6F3EC` → `#EDE8DD` → `#161615`) and crisp 1px `#DCD6C8` architectural hairline borders.

## Shapes

Architectural precision with sharp, subtle `2px` corners across buttons, cards, and form fields. Zero pill rounding.

```yaml
rounded:
  none: 0px
  sm: 2px
  DEFAULT: 2px
  md: 2px
  lg: 2px
```

## Motion & Micro-interaction

Subtle, deliberate transitions on interactive states (`150ms` color and opacity shifts). No bouncing, looping animations, or layout-shifting transforms.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 250ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone of Voice:** Warm, cultured, architectural, and direct in natural Mexican Spanish.
- **Capitalisation:** Sentence case for editorial headlines and descriptions; uppercase for `JetBrains Mono` metadata, coordinates, and room specifications.
- **Terminology:** Consistent hospitality terms ("Estancia", "Habitaciones", "Jr. Suites", "Balcón del Zócalo", "Café Central 24h", "Salón Catedral").
- **Numbers & Currency:** MXN pricing (`$3,515 MXN / noche`), metric room sizes (`31.42 M²`), and 24-hour or explicit dates (`12 Dic → 15 Dic`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
