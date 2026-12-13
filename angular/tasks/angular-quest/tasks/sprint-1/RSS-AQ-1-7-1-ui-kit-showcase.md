# Task RSS-AQ-1-7-1: Implement UI Kit Showcase / Dashboard Preview Page (10 points)

## Description

Create a preview/showcase page rendered inside `AppLayoutComponent` so reviewers can inspect and interact with all Sprint 1 components, pipe, and directive in one place.

## Acceptance Criteria

- Rendered inside `AppLayoutComponent` (alongside `SidebarComponent` and `HeaderComponent`).
- Displays interactive examples of:
  - `CardComponent` (default, header/footer slots, interactive hover, selected/active state)
  - `ButtonComponent` (all variants: `primary`, `secondary`, `success`, `danger`, `ghost`; sizes: `sm`, `md`, `lg`; `disabled` and `loading` states)
  - `BadgeComponent` (all status pills, technology/topic tags, and numeric counters)
  - `TruncatePipe` (demonstrating short text, truncated long descriptions with default and custom suffixes)
  - `ActiveNavDirective` (clicking items in `SidebarComponent` visibly switches the active highlight)
- Uses realistic **Angular Quest** mock content (e.g., Angular topic cards, sample community tasks, mock user profile).

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
