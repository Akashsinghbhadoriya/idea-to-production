# A6. `docs/design/DESIGN.md` template

Part of [Step 2: Design the UI](README.md). Save as `docs/design/DESIGN.md`. Write it from what actually shipped.

````markdown
---
name: <Product>
description: <one line on the design direction>
colors:
  primary: "#......"
  secondary: "#......"
  accent: "#......"
  ink: "#......"
  muted: "#......"
  surface: "#......"
  paper: "#FFFFFF"
  line: "#......"
  danger: "#......"
typography:
  display:  { fontFamily: "<Font>, system-ui, sans-serif", fontSize: "32px", fontWeight: 800, lineHeight: 1.12 }
  headline: { fontFamily: "<Font>, system-ui, sans-serif", fontSize: "24px", fontWeight: 700, lineHeight: 1.2 }
  body:     { fontFamily: "<Font>, system-ui, sans-serif", fontSize: "15px", fontWeight: 400, lineHeight: 1.5 }
  label:    { fontFamily: "<Font>, system-ui, sans-serif", fontSize: "13px", fontWeight: 600, lineHeight: 1.3 }
radii: { sm: "6px", md: "10px", lg: "16px" }
spacing: { unit: "4px" }
---

# <Product> design system

## Overview
<The visual thesis in two sentences. Which colours are pinned by the owner and may not change.>

## Global CSS
Tokens map to `@theme` values in the single global entry point. Never encode them per
component or per page. Shared controls (dropdowns, switches, tables) live in shared partials.

## Colour — Typography — Layout — Elevation — Shapes
<Rules and usage for each.>

## Components
<Buttons, inputs, tables, status labels, navigation: anatomy, states, do/don't.>

## Responsive and mobile
<Breakpoints, touch targets, what collapses.>

## Do's and don'ts
- Do <...>
- Don't <...>

## Changelog
- <YYYY-MM-DD>: <refinement and why>
````
