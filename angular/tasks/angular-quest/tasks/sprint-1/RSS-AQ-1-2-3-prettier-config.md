# Task RSS-AQ-1-2-3: Configure Prettier (5 points)

## Description

Configure Prettier to automatically format TypeScript, Angular HTML templates, SCSS, and JSON files, and integrate it cleanly with ESLint so formatting rules do not conflict.

## Acceptance Criteria

- Prettier is installed as a devDependency with a configuration file (`.prettierrc` or `.prettierrc.json`) and `.prettierignore`.
- Angular HTML template parsing is properly configured (`"parser": "angular"` override for `*.html`).
- ESLint and Prettier do not produce conflicting formatting rules (e.g., `eslint-config-prettier` is configured).
- All project source files conform to the Prettier configuration.

## Useful Links

- [Prettier Configuration](https://prettier.io/docs/en/configuration.html)
- [Integrating Prettier with Linters](https://prettier.io/docs/en/integrating-with-linters.html)
