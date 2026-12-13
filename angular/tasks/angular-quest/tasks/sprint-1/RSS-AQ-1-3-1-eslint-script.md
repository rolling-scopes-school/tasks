# Task RSS-AQ-1-3-1: Create ESLint npm Script (5 points)

## Description

Add an npm script to `package.json` for running ESLint across the entire Angular codebase.

## Acceptance Criteria

- `package.json` includes a `"lint"` script (e.g., `"lint": "ng lint"` or `"lint": "eslint ."`).
- Optionally includes a `"lint:fix"` script for auto-fixable issues.
- Running `npm run lint` executes cleanly and exits with code `0` (no ESLint errors).
