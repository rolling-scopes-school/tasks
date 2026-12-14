# Task RSS-AQ-1-5-7: Implement Header Actions (`HeaderActionsComponent`) (30 points)

## Description

Implement `HeaderActionsComponent` for the right-side utility controls of the header. It should provide a theme-toggle button with an accessible label. The notification bell is out of scope for this sprint.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used, see below:

```html
<app-header-actions [darkTheme]="true" (themeToggle)="toggleTheme()" />
```

For an example of the component structure, see below:

```html
<div class="header-actions">
  <button type="button" aria-label="Toggle theme" (click)="themeToggle.emit()">
    <app-icon name="moon" />
  </button>
</div>
```

## Acceptance Criteria

- `HeaderActionsComponent` is created under `src/app/shared/components/header/header-actions/` (or the equivalent layout components directory).
- The component exposes typed inputs:
  - `darkTheme: boolean` — the current visual theme state. It does not change the moon icon.
- The component exposes typed output:
  - `themeToggle: void` — emitted when the theme button is activated.

  You may implement inputs and outputs with the traditional Angular APIs or signal APIs:

  ```ts
  // @Input() / @Output() style
  @Input() darkTheme = true;
  @Output() themeToggle = new EventEmitter<void>();

  // Signal style
  public darkTheme = input<boolean>(true);
  public themeToggle = output<void>();
  ```

- The notification bell is not implemented or displayed in Sprint 1.
- The theme button emits an action but does not need to implement full theme switching in this story.
- The control uses a native `<button>` element, an accessible label, and visible `:focus-visible` styles.
- Components remain aligned and do not wrap or overflow at mobile, tablet, and desktop widths.
- Includes meaningful unit tests with at least 80% code coverage for `HeaderActionsComponent`. Tests must verify core behavior and edge cases, including default and custom theme inputs, accessible button labeling, native button behavior, `focus-visible` markup or classes, and emitted `themeToggle` events.
