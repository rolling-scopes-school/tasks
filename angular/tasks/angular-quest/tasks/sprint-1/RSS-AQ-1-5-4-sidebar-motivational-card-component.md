# Task RSS-AQ-1-5-4: Implement Sidebar Motivational Card (`SidebarMotivationalCardComponent`) (30 points)

## Description

Implement `SidebarMotivationalCardComponent` to render the motivational or promotional block at the bottom of the sidebar. It should receive mock content through typed inputs, use visual container and `ButtonComponent` styles, and emit an optional action when the call-to-action button is activated.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used, see below:

```html
<app-sidebar-motivational-card
  [title]="'Master Angular'"
  [text]="'Keep going and complete the next lesson!'"
  [buttonLabel]="'Continue learning'"
  (action)="handleMotivationalAction()"
/>
```

## Precondition

- `ButtonComponent` must be implemented before using it in `SidebarMotivationalCardComponent`.

## Acceptance Criteria

- `SidebarMotivationalCardComponent` is created under `src/app/shared/components/sidebar/sidebar-motivational-card/` (or the equivalent layout components directory).
- The component uses a card container and `ButtonComponent` for its call-to-action button. Integration with the reusable `CardComponent` should be done when that component is available in Sprint 2.
- The component exposes typed inputs:
  - `title: string` — the motivational card title;
  - `text: string` — the supporting text;
  - `buttonLabel: string` — the call-to-action button text.

  You may implement inputs with the `@Input()` decorator or Angular signal inputs:

  ```ts
  // @Input() style
  @Input() title = 'Master Angular';
  @Input() text = 'Keep going and complete the next lesson!';
  @Input() buttonLabel = 'Continue learning';

  // Signal input style
  public title = input<string>('Master Angular');
  public text = input<string>('Keep going and complete the next lesson!');
  public buttonLabel = input<string>('Continue learning');
  ```

- The component exposes an optional typed output for the call-to-action action:

  ```ts
  // @Output() style
  @Output() action = new EventEmitter<void>();

  // Signal output style
  public action = output<void>();
  ```

  Emit `action` when the button is activated. This story does not require routing or a backend action.

- It includes a relevant title and short motivational text.
- Mock content is used; no backend or API integration is required.
- The card adapts to the sidebar width and uses design tokens for surfaces, colors, spacing, and typography.

For an example of the internal markup, see below:

```html
<section class="motivational-card">
  <h3>{{ title() }}</h3>
  <p>{{ text() }}</p>
  <app-button variant="primary" size="sm" (click)="action.emit()">
    {{ buttonLabel() }}
  </app-button>
</section>
```

- Includes meaningful unit tests with at least 80% code coverage for `SidebarMotivationalCardComponent`. Tests must verify core behavior and edge cases, including default and custom inputs, required displayed content, button activation, emitted actions, and the absence of unintended actions or backend/API calls.
