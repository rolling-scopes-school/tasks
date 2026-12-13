# Task RSS-AQ-1-2-4: Initialize Husky Git Hooks (5 points)

## Description

Initialize Husky (optionally paired with `lint-staged`) to automate code quality checks before commits are created.

## Acceptance Criteria

- Husky is installed as a devDependency and initialized via the `"prepare"` script in `package.json`.
- A `.husky/pre-commit` hook is configured to run linting and formatting checks automatically before committing.
- Committing code with lint or formatting violations is blocked by the hook until resolved.

## Useful Links

- [Husky Documentation](https://typicode.github.io/husky/)
- [lint-staged Documentation](https://github.com/lint-staged/lint-staged)
