# Task RSS-AQ-1-4-1: Implement Main Application Shell Layout (`AppLayoutComponent`) (30 points)

## Description

Implement `AppLayoutComponent` as the primary application shell shown in the [Application Structure Schema](../assets/application-structure-schema.png) and UI mockups. The layout uses `HeaderComponent`, `SidebarComponent`, and `FooterComponent`; these components are implemented in separate stories and are composed together here.

## Precondition

- `HeaderComponent`, `SidebarComponent`, and `FooterComponent` must be implemented before composing them in `AppLayoutComponent`.

## Acceptance Criteria

- `AppLayoutComponent` is created under `src/app/layouts/app-layout/`.
- Composes `HeaderComponent`, `SidebarComponent`, and `FooterComponent` created in separate stories. For example:

```html
<div class="app-shell">
  <app-header />
  <div class="app-shell__body">
    <app-sidebar />
    <main class="app-shell__content">
      <ng-content />
    </main>
  </div>
  <app-footer />
</div>
```

- On desktop (`>= 1440px`), displays the fixed-width sidebar on the left, sticky top header bar, and independently scrollable main content area.
- On tablet/mobile (`< 1440px`), keeps the sidebar visible and adapts the layout without horizontal overflow; the sidebar does not have a collapse or open/close state.
- Supports rendering a child view inside the main content workspace via `<ng-content>` projection; Angular routing is out of scope for this sprint.
- Layout uses design tokens for surface backgrounds, borders, and spacing.

## References

- [Application Structure Schema](../assets/application-structure-schema.png)
- [Dashboard Mockup](../assets/mockup-dashboard.png)
