# Task RSS-AQ-1-5-6: Implement Header Search (`HeaderSearchComponent`) (30 points)

## Description

Implement `HeaderSearchComponent` for the central search area of the application header. At this stage, the component is limited to layout and markup: it should provide a search field, search icon, and placeholder text.

Search behavior, filtering, query state management, form submission handling, and keyboard shortcut handling are out of scope for this story and will be implemented in separate tasks. The component must not perform a real search or call external services.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used, see below:

```html
<app-header-search
  [query]="searchQuery"
  placeholder="Search courses, lessons, or topics..."
/>
```

For an example of the component structure, see below:

```html
<div class="header-search">
  <app-icon name="search" />
  <input
    type="search"
    [value]="query"
    [placeholder]="placeholder"
  />
</div>
```

## Acceptance Criteria

- `HeaderSearchComponent` is created under `src/app/shared/components/header/header-search/` (or the equivalent layout components directory).
- The component is primarily presentational in this story; no search outputs, search logic, or external API calls are required.
- The component exposes typed inputs:
  - `query: string` — the current search text;
  - `placeholder: string` — placeholder text;
- Implement only the typed inputs needed for static markup:

  ```ts
  // @Input() style
  @Input() query = '';
  @Input() placeholder = 'Search courses, lessons, or topics...';

  // Signal style
  public query = input<string>('');
  public placeholder = input<string>('Search courses, lessons, or topics...');
  ```

  With signal inputs, call `query()` and `placeholder()` when binding values in the component template.

- The native search input is labeled for assistive technologies.
- Do not implement submit handling, filtering, query state updates, or a global keyboard listener in this story.
- The component should remain user-friendly at `375px`, `768px`, and `1440px+` viewports. Adapt its width and presentation to the available screen space—for example, use a compact search control on smaller screens—without overflowing or disrupting the header.
- Includes meaningful unit tests with at least 80% code coverage for `HeaderSearchComponent`. Tests must verify core behavior and edge cases, including default and custom inputs, query and placeholder binding, accessible labeling, static presentational behavior, and the absence of submit, filtering, and external API logic in this story.
