# Task RSS-AQ-1-5-3: Implement Atomic Badge (`BadgeComponent`) (30 points)

## Description

Implement `BadgeComponent` as a reusable pill/tag/counter component used throughout Angular Quest for task statuses, technology/topic tags, difficulty levels, and numeric counters.

## Acceptance Criteria

- `BadgeComponent` is created under `src/app/shared/components/badge/`.
- Supports strongly typed semantic variants via `@Input()` / `input()`:
  - Status pills: `pending` (amber), `success` / `completed` / `approved` (green), `info` / `in-progress` (blue), `danger` / `rejected` (red), `neutral` / `not-started` (muted gray)
  - Category / technology tags (e.g., `TypeScript`, `HTML`, `Components`, `Beginner`, `Medium`)
  - Compact numeric counter style (e.g., unread notification count in `HeaderComponent`, tab counts like `8`, `12`, `3`)
- Supports size (`'sm' | 'md'`) and optional pill/rounded shape or dot indicator.
- Styled exclusively with SCSS design tokens, ensuring readable contrast in the dark theme.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
- [Topics & Theory Mockup](../assets/mockup-topic-details.png)
