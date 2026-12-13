# Task RSS-AQ-1-6-1: Implement Text Truncation Pipe (`TruncatePipe`) (20 points)

## Description

Implement a pure Angular pipe `TruncatePipe` (`truncate`) that trims long strings to a configurable character limit and appends a customizable suffix (default `'...'`) so cards, lists, and headers maintain clean, uniform layouts.

## Acceptance Criteria

- `TruncatePipe` is created under `src/app/shared/pipes/truncate.pipe.ts` with selector name `'truncate'` and `pure: true`.
- Accepts strongly typed parameters:
  - `value: string | null | undefined`
  - `limit: number = 100` (configurable max character count)
  - `ellipsis: string = '...'` (configurable suffix)
  - Optional `completeWords: boolean = false` (avoid cutting words mid-word when enabled)
- Safely handles edge cases: `null`, `undefined`, empty strings, strings shorter than or equal to `limit`, and non-positive limits without throwing errors.
- Demonstrated in practice on card descriptions/titles and/or user profile text in the UI Kit showcase or layout.

## Useful Links

- [Angular — Creating Custom Pipes](https://angular.dev/guide/templates/pipes#creating-custom-pipes)
