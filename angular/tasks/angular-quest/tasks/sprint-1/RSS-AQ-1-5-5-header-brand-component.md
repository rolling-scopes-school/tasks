# Task RSS-AQ-1-5-5: Implement Header Brand (`HeaderBrandComponent`) (30 points)

## Description

Implement `HeaderBrandComponent` for the left side of the application header. It should display the Angular shield logo, the `Angular Learn` or `Angular Quest` name, and an optional short tagline as shown in the header mockup.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used, see below:

```html
<app-header-brand name="Angular Learn" tagline="Learning platform" />
```

For an example of the component structure, see below:

<!-- prettier-ignore -->
```html
<div class="header-brand">
  <img class="header-brand__logo" src="assets/angular-logo.svg" alt="" />
  <div class="header-brand__text">
    <span class="header-brand__name">{{ name }}</span>
    @if (tagline) {
      <span class="header-brand__tagline">{{ tagline }}</span>
    }
  </div>
</div>
```

## Acceptance Criteria

- `HeaderBrandComponent` is created under `src/app/shared/components/header/header-brand/` (or the equivalent layout components directory).
- The component exposes typed inputs:
  - `name: string` — the application name;
  - `logoUrl: string` — the Angular logo image URL;
  - `tagline: string` — an optional short tagline.

  You may implement inputs with the `@Input()` decorator or Angular signal inputs:

  ```ts
  // @Input() style
  @Input() name = 'Angular Learn';
  @Input() logoUrl = 'assets/angular-logo.svg';
  @Input() tagline = '';

  // Signal input style
  public name = input<string>('Angular Learn');
  public logoUrl = input<string>('assets/angular-logo.svg');
  public tagline = input<string>('');
  ```

- The logo is decorative, so the displayed text provides the accessible brand name.
- The component remains readable and does not shrink or overflow at mobile and tablet breakpoints.
- Includes meaningful unit tests with at least 80% code coverage for `HeaderBrandComponent`. Tests must verify core behavior and edge cases, including default and custom inputs, name/tagline rendering, optional tagline handling, logo rendering, and responsive/layout-related classes or bindings where applicable.
