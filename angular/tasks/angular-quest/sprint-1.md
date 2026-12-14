# Angular Quest — Sprint 1: UI Kit & Base Layout (Layouts & Atomic Components)

Total: **460 points**

## Goal

- Set up the Angular project repository, tooling (TypeScript strict mode, ESLint, Prettier, Husky, testing), and SCSS design tokens.
- Implement the main application shell (`AppLayout`) with the navigation sidebar (`SidebarComponent`), top header (`HeaderComponent`), and team footer (`FooterComponent`).
- Build reusable atomic UI components (`ButtonComponent` and sidebar navigation components) following the visual design in the mockups.
- Implement the base sidebar with local active-state highlighting.

## Common Requirements

Work for this sprint should follow the common project rules:

- [Angular Quest Common Requirements](./common-project-requirements.md)
- [Angular Quest Common Layout Requirements](./common-layout-requirements.md)

## Key Resources

- **UI & Architecture Schemas:**
  - [Business Logic Schema](./tasks/assets/business-logic-schema.png)
  - [Application Structure Schema](./tasks/assets/application-structure-schema.png)

- **UI Mockups:**
  - [Dashboard](./tasks/assets/mockup-dashboard.png)
  - [Topics & Theory](./tasks/assets/mockup-topic-details.png)
  - [Quizzes & Tests](./tasks/assets/mockup-quiz.png)
  - [Community Tasks & Moderation Gate](./tasks/assets/mockup-moderation-gate.png)

<details>
<summary>Preview UI & Architecture Schemas</summary>

### Business Logic Schema

![Business Logic Schema](./tasks/assets/business-logic-schema.png)

### Application Structure Schema

![Application Structure Schema](./tasks/assets/application-structure-schema.png)

</details>

> **Note on Backend Integration & Mock Data**
>
> - Backend integration (Firebase Auth, Firestore, real API calls) is strictly out of scope for this sprint and must not be implemented yet.
> - Use static mock data (e.g., mock user profile, navigation items, buttons) to populate the header, sidebar, and UI kit preview.
> - You are welcome to define TypeScript interfaces for `User`, `Role`, `NavItem`, `Topic`, and `Task` now to ease the transition to real data in future sprints.

## Repository Setup (25 points)

- (10 points) Create a GitHub repository for the **Angular Quest** project, initialized with Angular CLI, complete with a `README.md` file, `.gitignore`, and necessary dependencies. [RSS-AQ-1-1-1](./tasks/sprint-1/RSS-AQ-1-1-1-repo-setup-readme.md)
- (10 points) Set up a clear and organized Angular folder structure (`core/`, `shared/`, `layouts/`, `features/`, `styles/`) ensuring a maintainable and scalable codebase. [RSS-AQ-1-1-2](./tasks/sprint-1/RSS-AQ-1-1-2-folder-structure.md)
- (5 points) Create a pull request template with a clear structure for describing proposed changes, screenshots, and the rationale behind them. [RSS-AQ-1-1-3](./tasks/sprint-1/RSS-AQ-1-1-3-pull-request-template.md)

## Development Environment Configuration (45 points)

- (10 points) Configure TypeScript in strict mode (`strict: true`, `noImplicitAny`, `strictTemplates`) to enforce strong typing and improve code quality throughout the project. [RSS-AQ-1-2-1](./tasks/sprint-1/RSS-AQ-1-2-1-typescript-config.md)
- (5 points) Set up ESLint (with `@angular-eslint`) to enforce consistent Angular and TypeScript coding styles and identify potential issues in the codebase. [RSS-AQ-1-2-2](./tasks/sprint-1/RSS-AQ-1-2-2-eslint-setup.md)
- (5 points) Configure Prettier to automatically format TypeScript, HTML, and SCSS files, ensuring a consistent and readable code style. [RSS-AQ-1-2-3](./tasks/sprint-1/RSS-AQ-1-2-3-prettier-config.md)
- (5 points) Initialize Husky to manage Git hooks, automating tasks such as code formatting and linting checks during the commit process. [RSS-AQ-1-2-4](./tasks/sprint-1/RSS-AQ-1-2-4-husky-git-hooks.md)
- (10 points) Add and configure SCSS design tokens and shared style utilities. [RSS-AQ-1-2-5](./tasks/sprint-1/RSS-AQ-1-2-5-scss-design-tokens.md)
- (10 points) Set up and configure the Angular test environment and add a script for running unit tests, including at least one working smoke test. [RSS-AQ-1-2-6](./tasks/sprint-1/RSS-AQ-1-2-6-test-environment.md)

## Development Scripts (10 points)

- (5 points) Create a script for running ESLint across the codebase, enabling quick and efficient identification of coding style issues and potential errors. [RSS-AQ-1-3-1](./tasks/sprint-1/RSS-AQ-1-3-1-eslint-script.md)
- (5 points) Create a script for running Prettier across the codebase, simplifying code formatting and ensuring uniform code style. [RSS-AQ-1-3-2](./tasks/sprint-1/RSS-AQ-1-3-2-prettier-script.md)

## Application Shell & Base Layout (120 points)

- (30 points) Implement the main application shell layout (`AppLayoutComponent`) combining the navigation sidebar, top header bar, and scrollable main content workspace with responsive grid behavior. [RSS-AQ-1-4-1](./tasks/sprint-1/RSS-AQ-1-4-1-app-shell-layout.md)
- (30 points) Implement `SidebarComponent` as the container for the always-open navigation panel, composing the sidebar navigation and motivational card components and adapting responsively. [RSS-AQ-1-4-2](./tasks/sprint-1/RSS-AQ-1-4-2-sidebar-component.md)
- (30 points) Implement `HeaderComponent` as the container that composes the header brand, search, utility actions, and user profile components. [RSS-AQ-1-4-3](./tasks/sprint-1/RSS-AQ-1-4-3-header-component.md)
- (30 points) Implement `FooterComponent` displaying the team name, team GitHub link, year, and course name. [RSS-AQ-1-4-4](./tasks/sprint-1/RSS-AQ-1-4-4-footer-component.md)

## Atomic UI Components (240 points)

- (30 points) Implement `ButtonComponent` supporting visual variants (`primary`, `secondary`, `success`, `danger`, `ghost`), sizes (`sm`, `md`, `lg`), optional leading/trailing icons, full-width option, and `disabled` / `loading` states. [RSS-AQ-1-5-1](./tasks/sprint-1/RSS-AQ-1-5-1-button-component.md)
- (30 points) Implement `SidebarNavComponent` with typed primary navigation groups and items for `Dashboard`, `Topics`, `Quizzes`, `Practice Lab`, `Tasks`, `Community`, `Profile`, and `Admin / Moderation`. [RSS-AQ-1-5-2](./tasks/sprint-1/RSS-AQ-1-5-2-sidebar-nav-component.md)
- (30 points) Implement `SidebarNavItemComponent` for one navigation item, including icon, label, active state, and optional collapsible sub-navigation. [RSS-AQ-1-5-3](./tasks/sprint-1/RSS-AQ-1-5-3-sidebar-nav-item-component.md)
- (30 points) Implement `SidebarMotivationalCardComponent` for the promotional card at the bottom of the sidebar using a container and `ButtonComponent`. [RSS-AQ-1-5-4](./tasks/sprint-1/RSS-AQ-1-5-4-sidebar-motivational-card-component.md)
- (30 points) Implement `HeaderBrandComponent` displaying the Angular shield logo, application name, and optional tagline. [RSS-AQ-1-5-5](./tasks/sprint-1/RSS-AQ-1-5-5-header-brand-component.md)
- (30 points) Implement `HeaderSearchComponent` with a typed search input; search logic is out of scope. [RSS-AQ-1-5-6](./tasks/sprint-1/RSS-AQ-1-5-6-header-search-component.md)
- (30 points) Implement `HeaderActionsComponent` with a theme-toggle control and typed output for user actions. [RSS-AQ-1-5-7](./tasks/sprint-1/RSS-AQ-1-5-7-header-actions-component.md)
- (30 points) Implement `HeaderUserProfileComponent` with avatar/initials fallback, display name, role, and dropdown trigger. [RSS-AQ-1-5-8](./tasks/sprint-1/RSS-AQ-1-5-8-header-user-profile-component.md)

## Global Layout Verification (20 points)

- (10 points) Implement a UI Kit showcase / placeholder Dashboard view inside the application shell demonstrating all Sprint 1 atomic components (`ButtonComponent`, sidebar/header components, motivational card, and footer) and their visual states. [RSS-AQ-1-7-1](./tasks/sprint-1/RSS-AQ-1-7-1-ui-kit-showcase.md)
- (6 points) Global semantic HTML, keyboard accessibility, and responsive layout validation across target breakpoints without horizontal overflow or layout breakage. [RSS-AQ-1-7-2](./tasks/sprint-1/RSS-AQ-1-7-2-global-semantic-validation.md)
- (4 points) Favicon and page title (`Angular Quest`) are added to the application.

## Knowledge Check

<details>
<summary> Questions (Self-review)</summary>

Use these questions to self-check understanding of the Angular topics used in Sprint 1. This section is an informational
study aid and is not a scored task.

1. What is Angular and which application patterns is it designed for?
2. What is a standalone Angular component and how does it differ from a component declared in an NgModule?
3. What role does the Angular component decorator play?
4. What is the relationship between a component class, template, styles, and selector?
5. What is the difference between a container (smart) component and a presentational (dumb) component?
6. When is component composition preferable to placing all markup in one component?
7. What is Angular content projection and for which reusable containers is it useful?
8. How does `<ng-content>` allow a parent component to provide markup to a child component?
9. What is a projected slot and how can named projection be used?
10. What purpose do Angular inputs serve?
11. How can the `@Input()` decorator be used to receive data from a parent component?
12. What is a signal input and how is it created with `input()` or `input.required()`?
13. How are signal input values read in a component template and TypeScript class?
14. What purpose do Angular outputs serve?
15. How can `@Output()` and `EventEmitter` notify a parent component?
16. What is a signal output and how is it created with `output()`?
17. Why can a child component emit an event instead of changing parent state directly?
18. What is the difference between `@Input()`/`@Output()` and signal inputs/outputs?
19. Why should public component APIs use strongly typed values instead of `any`?
20. How can `@for` be used to render a list of navigation items?
21. How does `track` improve rendering and reconciliation of an `@for` block?
22. How can `@if` and `@else` render markup conditionally in a template?
23. How can `@if` be used to render an accordion only when a parent item has children?
24. What is a signal and what problem does Angular's signal API solve?
25. How can `signal()` store and update a local boolean state?
26. How is a signal value read and updated in a component?
27. How can a signal represent the expanded state of an accordion item?
28. What is Angular Material and why might it be used for UI components?
29. Which Angular Material features can be useful for layout?
30. How should Angular Material be combined with project-specific SCSS design tokens?
31. What is a reusable atomic component?
32. What is the difference between a button component, a layout component, and a business feature component?
33. When should component logic remain inside a presentational component and when should it be emitted to a parent?
34. What is the purpose of strict TypeScript configuration and strict templates?
35. How do interfaces and unions improve the public APIs of components?
36. What role does ESLint play in an Angular project?
37. What role does Prettier play in keeping Angular HTML, TypeScript, and SCSS consistent?
38. What purpose does a Husky pre-commit hook serve?
39. Which verification should be used to confirm that unit tests are configured and runnable?
40. Why should components be designed independently with clear inputs, outputs, and responsibilities?

</details>

## Penalties

- Changes were made after the deadline: **-40 points**
- Main/base branch is named incorrectly (not following repository workflow guidelines): **-20 points**
- Failure to follow the branching strategy (e.g., implementing all tasks directly in a single branch without separate task branches): **-50
  points**
- Prohibited libraries listed in the requirements are used: **-200 points**
- The entire layout or individual layout blocks are implemented using images: **-90 points**
- `console.log` calls are present in the code: **-10 points per unique log, up to -30 points total**
- Commits or Pull Request description do not follow the RS School style guide: **-30 points**
- CSS properties are set with magic values instead of design tokens/constants: **-10 points per unique case, up to -50 points total**
- ESLint or Prettier errors are present in the code: **-5 points per error**
- Presence of explicit `any` type in TypeScript code: **-5 points per occurrence**
