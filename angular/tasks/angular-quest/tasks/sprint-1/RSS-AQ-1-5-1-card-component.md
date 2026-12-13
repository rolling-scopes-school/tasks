# Task RSS-AQ-1-5-1: Implement Reusable Card (`CardComponent`) (30 points)

## Description

Implement `CardComponent` as a foundational atomic container used throughout Angular Quest for dashboard metrics, course/topic cards, moderation queue items, and sidebar promo blocks.

## Acceptance Criteria

- `CardComponent` is created under `src/app/shared/components/card/`.
- Styled as a dark surface container with rounded corners, subtle border, and padding driven by SCSS design tokens.
- Supports structured content projection (`<ng-content>`):
  - Optional header slot (e.g., `[card-header]`) or title/subtitle/icon inputs
  - Default body slot
  - Optional footer slot (e.g., `[card-footer]`)
- Supports visual state inputs:
  - `interactive` / hoverable elevation & border highlight
  - `active` / `selected` accent border state (matching selected cards in the Moderation Gate list)
  - Configurable padding density (e.g., `sm`, `md`, `lg`)
- Long card descriptions/titles can be safely truncated using `TruncatePipe` without breaking card height or grid alignment.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
