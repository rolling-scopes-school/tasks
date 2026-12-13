# Task RSS-AQ-1-5-2: Implement Atomic Button (`ButtonComponent`) (30 points)

## Description

Implement `ButtonComponent` as a reusable, accessible atomic button supporting the visual styles and states shown across the Angular Quest mockups (e.g., *Continue Learning*, *Start Course*, *Submit Quiz*, *Approve*, *Reject*, *Cancel*, *View all*).

## Acceptance Criteria

- `ButtonComponent` is created under `src/app/shared/components/button/`.
- Uses a native `<button>` element with configurable `type` (`'button' | 'submit' | 'reset'`, defaulting to `'button'`).
- Supports strongly typed visual variants via `@Input()` / `input()`:
  - `primary` (solid indigo/blue accent)
  - `secondary` (dark surface with subtle border)
  - `success` (green accent — e.g., *Approve* / *Next Question*)
  - `danger` (red accent/outline — e.g., *Reject*)
  - `ghost` (transparent text/link-style action)
- Supports size variants (`'sm' | 'md' | 'lg'`) and `fullWidth` boolean option.
- Supports optional leading/trailing icon projection or icon input.
- Handles `disabled` and `loading` states cleanly (preventing clicks, showing a subtle loading indicator, and setting `aria-busy` / `disabled` attributes).
- Includes visible hover, active, and keyboard `:focus-visible` states using design tokens.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Quizzes & Tests Mockup](../assets/mockup-quiz.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
