# Task RSS-AQ-1-5-2: Implement Sidebar Navigation (`SidebarNavComponent`) (30 points)

## Description

Implement `SidebarNavComponent` to render the primary navigation structure of Angular Quest. The component accepts typed navigation data and delegates each individual link to `SidebarNavItemComponent`.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

## Precondition

- `SidebarNavItemComponent` must be implemented before completing `SidebarNavComponent`.

## Acceptance Criteria

- `SidebarNavComponent` is created under `src/app/shared/components/sidebar/sidebar-nav/` (or the equivalent layout components directory).
- The component receives navigation data as a typed `NavItem[]` array. Define a `NavItem` interface (for example, in `src/app/core/models/` or `src/app/shared/models/`) with the fields needed to render and control each item, such as `id`, `label`, `icon`, and `children` when needed. Do not use `any`: each array item and all of its fields must have explicit TypeScript types.
- It renders navigation items for `Dashboard`, `Topics`, `Quizzes`, `Practice Lab`, `Tasks`, `Community`, `Profile`, and `Admin / Moderation`. This list is illustrative for the current sprint and should be kept in sync with the actual application pages in future sprints: update, add, remove, or regroup navigation items whenever the corresponding pages or functionality are implemented.

A small interface example could look like this:

```ts
interface NavItem {
  id: string;
  label: string;
  icon: string;
  children?: NavItem[];
}

const navItems: NavItem[] = [
  { id: "dashboard", label: "Dashboard", icon: "dashboard" },
  {
    id: "angular-courses",
    label: "Angular Courses",
    icon: "school",
    children: [
      { id: "fundamentals", label: "Fundamentals", icon: "" },
      { id: "components", label: "Components & Templates", icon: "" },
      { id: "advanced-patterns", label: "Advanced Angular Patterns", icon: "" },
    ],
  },
];
```

Angular routing is out of scope for this sprint, so navigation items must not be implemented with route configuration or `<router-outlet>`. The purpose of `NavItem[]` is to avoid duplicating navigation markup and to provide one strongly typed data source for `SidebarNavComponent`.

- It exposes typed input parameters for the parent `SidebarComponent`:
  - `items: NavItem[]` — the complete navigation structure;
  - `activeItem: string` — the ID of the currently selected navigation item.

  You may implement inputs with the `@Input()` decorator or Angular signal inputs:

  ```ts
  // @Input() style
  @Input({ required: true }) items: NavItem[] = [];
  @Input() activeItem = '';

  // Signal input style
  public items = input.required<NavItem[]>();
  public activeItem = input<string>('');
  ```

  These inputs allow the parent component to pass mock navigation data and active state through template bindings, for example `[items]="navItems"` and `[activeItem]="activeNavItem"`. If signal inputs are used, remember that the parent bindings pass plain values and the component accesses `items()` and `activeItem()` in its TypeScript and template.

- The component may expose a typed output for forwarding the ID of a selected navigation item to `SidebarComponent`:

  ```ts
  // @Output() style
  @Output() activeItemChange = new EventEmitter<string>();

  // Signal output style
  public activeItemChange = output<string>();
  ```

  The output can update the active item after `SidebarNavItemComponent` emits `itemSelected`, for example `(itemSelected)="activeItemChange.emit($event)"`.

- It delegates rendering of individual links to `SidebarNavItemComponent`.
- Navigation is wrapped in a semantic `<nav>` element with an accessible label.
- Navigation groups and optional sub-navigation are supported.

For an example of how individual items can be rendered with `@Input()` properties, see below:

```html
<nav class="sidebar-nav" aria-label="Primary navigation">
  @for (item of items; track item.id) {
  <app-sidebar-nav-item [item]="item" [active]="item.id === activeItem" />
  }
</nav>
```

With signal inputs, render using `items()` and `activeItem()` instead:

```html
<nav class="sidebar-nav" aria-label="Primary navigation">
  @for (item of items(); track item.id) {
  <app-sidebar-nav-item [item]="item" [active]="item.id === activeItem()" />
  }
</nav>
```

The child component's signal inputs are then accessed as `item()`, `active()`, and `activeChildId()` in its template and TypeScript code.

- Includes meaningful unit tests with at least 80% code coverage for `SidebarNavComponent`. Tests must verify core behavior and edge cases, including empty and populated navigation arrays, nested items, active-item rendering, input handling, and delegation to `SidebarNavItemComponent`.

## References

- [Dashboard Mockup](../assets/mockup-dashboard.png)
- [Quizzes & Tests Mockup](../assets/mockup-quiz.png)
- [Community Tasks & Moderation Gate Mockup](../assets/mockup-moderation-gate.png)
