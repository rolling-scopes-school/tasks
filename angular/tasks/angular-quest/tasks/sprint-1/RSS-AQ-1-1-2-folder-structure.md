# Task RSS-AQ-1-1-2: Organize Angular Folder Structure (10 points)

## Description

Set up a clear, scalable folder structure inside `src/app/` aligned with the [Application Structure Schema](../assets/application-structure-schema.png) and Angular best practices.

## Acceptance Criteria

- The `src/app/` directory is organized into logical layers:
  - `core/` — singleton services, models/interfaces, guards, interceptors (future sprints)
  - `shared/` — reusable atomic UI components (`components/`), custom pipes (`pipes/`), custom directives (`directives/`), and mock data (`mocks/`)
  - `layouts/` — layout shells (e.g., `app-layout/`)
  - `features/` — feature views/pages (e.g., `ui-kit/` or `dashboard/` placeholder)
- Global stylesheets and design tokens are placed in `src/styles/`.
- File and symbol naming consistently follows Angular conventions (`*.component.ts`, `*.pipe.ts`, `*.directive.ts`, `*.model.ts`).

## Useful Links

- [Angular Style Guide](https://angular.dev/style-guide)
- [Application Structure Schema](../assets/application-structure-schema.png)
