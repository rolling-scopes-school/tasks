# Task RSS-AQ-1-5-8: Implement Header User Profile (`HeaderUserProfileComponent`) (30 points)

## Description

Implement `HeaderUserProfileComponent` for the rightmost section of the header. It should display mock user information, an avatar or initials fallback, a role subtitle, and a dropdown trigger.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used, see below:

```html
<app-header-user-profile
  [user]="currentUser"
  (profileMenuToggle)="toggleProfileMenu()"
/>
```

For an example of the component structure with `@Input()` properties, see below:

```html
<button
  type="button"
  class="header-profile"
  aria-label="Open profile menu"
  (click)="profileMenuToggle.emit()"
>
  @if (user.avatarUrl) {
  <img [src]="user.avatarUrl" [alt]="user.displayName" />
  } @else {
  <span class="header-profile__initials" aria-hidden="true">
    {{ initials }}
  </span>
  }

  <span class="header-profile__text">
    <strong>{{ user.displayName }}</strong>
    <small>{{ user.role }}</small>
  </span>

  <app-icon name="chevron-down" />
</button>
```

## Acceptance Criteria

- `HeaderUserProfileComponent` is created under `src/app/shared/components/header/header-user-profile/` (or the equivalent layout components directory).
- The component exposes a strongly typed `HeaderUser` or profile input, including `displayName`, `role`, and optional `avatarUrl`. For example:

  ```ts
  interface HeaderUser {
    displayName: string;
    role: string;
    avatarUrl?: string;
  }
  ```

- The component exposes a typed `profileMenuToggle: void` output.

  You may implement inputs and outputs with the traditional Angular APIs or signal APIs:

  ```ts
  // @Input() / @Output() style
  @Input({ required: true }) user!: HeaderUser;
  @Output() profileMenuToggle = new EventEmitter<void>();

  // Signal style
  public user = input.required<HeaderUser>();
  public profileMenuToggle = output<void>();
  ```

  When signal inputs are used, call `user()` in the template and access `user().avatarUrl`, `user().displayName`, and `user().role`.

- The avatar image or initials fallback is always provided.
- Initials are generated from the mock user display name when no avatar URL exists.
- Display name and role use safe text overflow behavior and do not break the header layout.
- The dropdown chevron is a visual trigger; opening a full menu is optional for Sprint 1, but the component must emit `profileMenuToggle`.
- The profile control uses a native `<button>` element and visible `:focus-visible` styles.
- Includes meaningful unit tests with at least 80% code coverage for `HeaderUserProfileComponent`. Tests must verify core behavior and edge cases, including default and custom user inputs, avatar and initials rendering, missing avatar fallback, text overflow bindings or classes, and emitted `profileMenuToggle` events.
