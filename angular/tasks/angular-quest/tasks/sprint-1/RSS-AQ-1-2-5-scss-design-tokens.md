# Task RSS-AQ-1-2-5: Configure SCSS Design Tokens & Shared Utilities (10 points)

## Description

Organize shared SCSS design tokens, breakpoints, and styling utilities in `src/styles/` reflecting the dark-theme visual language shown in the UI mockups.

> In this context, a **token** refers to a CSS custom property or SCSS variable used to centralize colors, typography, spacing, border radii, elevations, and breakpoints.

## Acceptance Criteria

- A centralized design tokens file (e.g., `src/styles/_tokens.scss`) defines CSS custom properties / SCSS variables for:
  - **Surfaces & backgrounds** (app canvas, sidebar/header background, card surface, elevated/hover surface)
  - **Borders** (subtle card/panel borders, active/focus accent borders)
  - **Brand & accent colors** (Angular red brand mark, primary indigo/blue accent, active nav highlight)
  - **Semantic status colors** (success/approved green, warning/pending amber, danger/rejected red, info blue, neutral muted gray)
  - **Typography** (font families, font size scale, font weights, line heights)
  - **Spacing, border radii, shadows, and transition durations**
- Responsive breakpoints (e.g., `mobile: 375px`, `tablet: 768px`, `desktop: 1280px` / `1440px`) are stored in a dedicated file (`src/styles/_breakpoints.scss`) and reused via mixins.
- Component stylesheets use tokens instead of hardcoded magic color/spacing values.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
