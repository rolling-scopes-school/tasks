# Task RSS-AQ-1-4-2: Implement Navigation Sidebar (`SidebarComponent`) (30 points)

## Description

Implement `SidebarComponent` matching the dark-themed left navigation panel across the Angular Quest mockups.

## Acceptance Criteria

- `SidebarComponent` is created under `src/app/shared/components/sidebar/` (or `src/app/layouts/app-layout/components/sidebar/`).
- Displays the application brand block at the top (Angular shield logo, **Angular Quest** title, and short tagline).
- Renders a typed list of primary navigation items (`NavItem[]`) with icons and labels covering the core platform sections:
  - `Dashboard`
  - `Topics`
  - `Quizzes`
  - `Practice Lab`
  - `Tasks`
  - `Community`
  - `Profile`
  - `Admin / Moderation`
- Supports optional grouped/collapsible sub-sections (as seen in the Moderation Gate and Quizzes mockups).
- Uses the custom active menu highlight directive (`ActiveNavDirective` / `appActiveNav`) to highlight the currently selected item.
- Includes a bottom promotional/motivational card (e.g., *"Master Angular"* / *"Keep going!"*) built with `CardComponent` / `ButtonComponent`.
- Adapts cleanly on tablet/mobile viewports (drawer mode with backdrop and close action).

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
- [Quizzes & Tests Mockup](../assets/mockup-quiz.png)
