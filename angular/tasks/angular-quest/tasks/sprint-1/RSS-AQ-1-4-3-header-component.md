# Task RSS-AQ-1-4-3: Implement Top Header Container (`HeaderComponent`) (30 points)

## Description

Implement `HeaderComponent` as the container for the top bar shown in the Angular Quest mockups. It should compose smaller components implemented in separate stories rather than duplicating their markup.

For an example of how this composition can be structured, see below:

```html
<header class="app-header">
  <app-header-brand />

  <app-header-search
    [query]="searchQuery"
    (search)="handleSearch($event)"
  />

  <div class="app-header__actions">
    <app-header-actions
      [darkTheme]="true"
      (themeToggle)="toggleTheme()"
    />

    <app-header-user-profile
      [user]="currentUser"
      (profileMenuToggle)="toggleProfileMenu()"
    />
  </div>
</header>
```

## Precondition

- `HeaderBrandComponent`, `HeaderSearchComponent`, `HeaderActionsComponent`, and `HeaderUserProfileComponent` must be implemented before composing them in `HeaderComponent`.

## Acceptance Criteria

- `HeaderComponent` is created under `src/app/shared/components/header/` (or the equivalent layout components directory).
- The component acts as a container and composes, in separate stories:
  - `HeaderBrandComponent`;
  - `HeaderSearchComponent`;
  - `HeaderActionsComponent`;
  - `HeaderUserProfileComponent`.
- The header uses a semantic `<header>` element and remains aligned across `375px`, `768px`, and `1440px+` viewports.
- Desktop layout displays the brand, search area, and right-side actions in one row.
- Tablet/mobile layout adapts the search and utility areas without horizontal overflow.
- The component provides the state and event bindings needed to connect child components without implementing routing or backend services.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Topics & Theory Mockup](../assets/mockup-topic-details.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
