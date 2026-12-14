# Task RSS-AQ-1-5-1: Implement Atomic Button (`ButtonComponent`) (30 points)

## Description

Implement `ButtonComponent` as a reusable, accessible atomic button supporting the visual styles and states shown across the Angular Quest mockups (e.g., _Continue Learning_, _Start Course_, _Submit Quiz_, _Approve_, _Reject_, _Cancel_, and _View all_).

The component should wrap a native `<button>` element, receive its visual configuration through typed inputs, and allow custom content to be projected into it.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used, see below:

```html
<app-button
  variant="primary"
  size="md"
  [fullWidth]="true"
  [loading]="isSubmitting"
  (pressed)="submitQuiz()"
>
  Submit quiz
</app-button>
```

For an example of the component structure with `@Input()` properties, see below:

```html
<button
  class="button"
  [attr.type]="type"
  [disabled]="disabled || loading"
  [attr.aria-busy]="loading"
>
  <ng-content select="[button-leading]" />
  <span class="button__label">
    <ng-content />
  </span>
  <ng-content select="[button-trailing]" />
</button>
```

## Acceptance Criteria

- `ButtonComponent` is created under `src/app/shared/components/button/` (or the equivalent shared components directory).
- Uses a native `<button>` element with configurable `type` (`'button' | 'submit' | 'reset'`, defaulting to `'button'`).
- The component exposes typed input parameters:
  - `variant: 'primary' | 'secondary' | 'success' | 'danger' | 'ghost'`;
  - `size: 'sm' | 'md' | 'lg'`;
  - `fullWidth: boolean`;
  - `disabled: boolean`;
  - `loading: boolean`.

  You may implement inputs with the `@Input()` decorator or Angular signal inputs:

  ```ts
  // @Input() style
  @Input() variant: 'primary' | 'secondary' | 'success' | 'danger' | 'ghost' = 'primary';
  @Input() size: 'sm' | 'md' | 'lg' = 'md';
  @Input() type: 'button' | 'submit' | 'reset' = 'button';
  @Input() fullWidth = false;
  @Input() disabled = false;
  @Input() loading = false;

  // Signal input style
  public variant = input<'primary' | 'secondary' | 'success' | 'danger' | 'ghost'>('primary');
  public size = input<'sm' | 'md' | 'lg'>('md');
  public type = input<'button' | 'submit' | 'reset'>('button');
  public fullWidth = input<boolean>(false);
  public disabled = input<boolean>(false);
  public loading = input<boolean>(false);
  ```

  When signal inputs are used, call the getters in the template:

  ```html
  <button
    [attr.type]="type()"
    [disabled]="disabled() || loading()"
    [attr.aria-busy]="loading()"
  >
    <!-- projected content -->
  </button>
  ```

- The component exposes an optional typed output for explicit action handling:

  ```ts
  // @Output() style
  @Output() pressed = new EventEmitter<void>();

  // Signal output style
  public pressed = output<void>();
  ```

  Emit `pressed` when the native button is activated and the component is neither `disabled` nor `loading`. You may use the native `(click)` event in simple scenarios, or use `(pressed)` when a custom component event is preferable.

- Supports strongly typed visual variants:
  - `primary` (solid indigo/blue accent)
  - `secondary` (surface with subtle border)
  - `success` (green accent — e.g., _Approve_ / _Next Question_)
  - `danger` (red accent/outline — e.g., _Reject_)
  - `ghost` (transparent text/link-style action)
- Supports optional leading/trailing icon projection:
  - leading icon uses `[button-leading]`;
  - trailing icon uses `[button-trailing]`.
- Handles `disabled` and `loading` states cleanly (preventing clicks, showing a subtle loading indicator, and setting `aria-busy` / `disabled` attributes).
- Includes visible hover, active, and keyboard `:focus-visible` states using design tokens.
- Includes meaningful unit tests with at least 80% code coverage for `ButtonComponent`. Tests must verify core behavior and edge cases, including default and custom inputs, rendered states, disabled/loading behavior, click handling, and emitted `pressed` events when applicable.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Quizzes & Tests Mockup](../assets/mockup-quiz.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
