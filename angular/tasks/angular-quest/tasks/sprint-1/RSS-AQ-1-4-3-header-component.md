# Task RSS-AQ-1-4-3: Implement Top Header with User Profile (`HeaderComponent`) (35 points)

## Description

Implement `HeaderComponent` matching the top bar across the Angular Quest mockups, including global search, utility actions, and the authenticated user profile summary.

## Acceptance Criteria

- `HeaderComponent` is created under `src/app/shared/components/header/` (or `src/app/layouts/app-layout/components/header/`).
- Includes a mobile sidebar menu toggle button visible on tablet/mobile viewports.
- Includes a global search input with search icon, placeholder text (e.g., `"Search courses, topics, or tasks..."`), and keyboard shortcut badge (`Ctrl + K`).
- Includes utility action buttons on the right:
  - Notification bell button with an unread counter/dot indicator rendered using `BadgeComponent`.
  - Theme toggle icon button (visual control ready for future theme switching).
- Includes the user profile block populated via strongly typed `@Input()` / `input()` mock user data:
  - User avatar image with an automatic initials fallback (e.g., `JD` / `AC`) when no photo URL is provided.
  - Display name (truncated safely via `TruncatePipe` if overly long) and role subtitle (e.g., `Student`, `Mentor`, `Admin`).
  - Dropdown chevron trigger (interactive menu optional or stubbed cleanly).
- Remains aligned without wrapping or overflowing across `375px`, `768px`, and `1440px+` viewports.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Topics & Theory Mockup](../assets/mockup-topic-details.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
