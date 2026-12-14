# Task RSS-AQ-1-2-5: Configure SCSS Design Tokens & Shared Utilities (10 points)

## Description

Define reusable SCSS tokens in `src/styles/` for the project's typography, color palette, and responsive breakpoints. The team may choose the specific values and decide whether to add other tokens or styling utilities. A consistent styling approach across all components is recommended.

> In this context, a **token** refers to a CSS custom property or SCSS variable used to centralize colors, typography, spacing, border radii, elevations, and breakpoints.

## Acceptance Criteria

- Reusable tokens are defined for:
  - **Typography** — font families, font sizes, font weights, and line heights.
  - **Colors** — the colors used throughout the application, including backgrounds, borders, brand/accent colors, and semantic states where applicable.
  - **Responsive breakpoints** — breakpoints are defined centrally and reused in responsive styles.
- Component styles use the shared typography and color tokens rather than duplicating their values.
- Other tokens and utilities, such as spacing, border radii, shadows, and transition durations, are optional and may be defined at the team's discretion, in agreement with the mentor.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
