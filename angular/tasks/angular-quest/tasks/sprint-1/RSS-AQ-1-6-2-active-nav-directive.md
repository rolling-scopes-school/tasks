# Task RSS-AQ-1-6-2: Implement Active Sidebar Menu Highlight Directive (`ActiveNavDirective`) (20 points)

## Description

Implement a custom attribute directive (`ActiveNavDirective`, selector `[appActiveNav]`) that highlights the currently active navigation item in `SidebarComponent`, matching the blue/indigo active menu styling in the mockups.

## Acceptance Criteria

- `ActiveNavDirective` is created under `src/app/shared/directives/active-nav.directive.ts`.
- Uses Angular host bindings (`host` metadata or `@HostBinding`) — no direct `document.querySelector` or raw DOM manipulation.
- Accepts a boolean or active-match input (e.g., `appActiveNav: boolean`) so it works cleanly with local active state in Sprint 1 and can be paired with Angular Router in subsequent sprints.
- When active:
  - Applies the active highlight CSS class (accent background fill, highlight text/icon color, and left indicator accent bar matching the mockups).
  - Sets `aria-current="page"` on the host element for accessibility.
- When inactive:
  - Removes the active CSS class and `aria-current` attribute.
- Clicking different items in `SidebarComponent` dynamically updates which item is highlighted.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Topics & Theory Mockup](../assets/mockup-topic-details.png)
- [Angular — Attribute Directives](https://angular.dev/guide/directives/attribute-directives)
