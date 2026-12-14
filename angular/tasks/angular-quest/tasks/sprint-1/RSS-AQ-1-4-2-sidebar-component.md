# Task RSS-AQ-1-4-2: Implement Navigation Sidebar Container (`SidebarComponent`) (30 points)

## Description

Implement `SidebarComponent` as the container for the navigation panel shown in the Angular Quest mockups. It composes smaller components implemented in separate stories and adapts to the screen size. On desktop viewports, the sidebar must remain visible as a persistent navigation panel. On tablet and mobile viewports, the layout may either adapt the sidebar to the available space or hide it behind a menu, such as a burger-menu/drawer control.

For an example of how this composition can be structured, see below:

```html
<aside class="sidebar">
  <app-sidebar-nav [items]="navItems" [activeItem]="activeNavItem" />

  <app-sidebar-motivational-card />
</aside>
```

## Precondition

- `SidebarNavComponent` and `SidebarMotivationalCardComponent` must be implemented before composing them in `SidebarComponent`.

## Acceptance Criteria

- `SidebarComponent` is created under `src/app/shared/components/sidebar/` (or the equivalent layout components directory).
- The component composes `SidebarNavComponent` and `SidebarMotivationalCardComponent`.
- On desktop viewports (`1440px+`), the sidebar is always visible as a fixed navigation panel.
- On tablet and mobile viewports (`375px` and `768px`), the team may choose an appropriate responsive approach:
  - adapt the sidebar to the available layout while keeping it accessible, or
  - hide it behind a burger menu or other drawer/menu control.
- If the sidebar is hidden behind a menu on tablet or mobile, the menu control must be accessible and allow the navigation panel to be opened and closed.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
- [Quizzes & Tests Mockup](../assets/mockup-quiz.png)
