# Task RSS-AQ-1-4-1: Implement Main Application Shell Layout (`AppLayoutComponent`) (15 points)

## Description

Implement `AppLayoutComponent` as the primary authenticated application shell shown in the [Application Structure Schema](../assets/application-structure-schema.png) and UI mockups. It combines `SidebarComponent`, `HeaderComponent`, and the main scrollable content workspace.

## Acceptance Criteria

- `AppLayoutComponent` is created under `src/app/layouts/app-layout/`.
- Uses semantic landmark elements (`<header>`, `<aside>`, `<main>`).
- On desktop (`>= 1024px`), displays the fixed-width sidebar on the left, sticky top header bar, and independently scrollable main content area.
- On tablet/mobile (`< 1024px`), collapses the sidebar into a toggleable drawer/overlay triggered from the header without causing horizontal overflow.
- Supports rendering child views via `<router-outlet>` (or `<ng-content>` projection).
- Layout uses design tokens for surface backgrounds, borders, and spacing.

## References

- [Application Structure Schema](../assets/application-structure-schema.png)
- [Dashboard Mockup](../assets/mockup-dashboard.png)
