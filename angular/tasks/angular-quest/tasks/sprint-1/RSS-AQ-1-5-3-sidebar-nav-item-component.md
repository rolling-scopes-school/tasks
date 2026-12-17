# Task RSS-AQ-1-5-3: Implement Sidebar Navigation Item (`SidebarNavItemComponent`) (30 points)

## Description

Implement `SidebarNavItemComponent` to render one typed sidebar navigation item. The component receives navigation data from `SidebarNavComponent` and displays the item label, icon, active state, and optional sub-navigation.

The structure and examples below are recommendations that illustrate one way to reason about creating reusable components. The final component structure, API, and implementation approach should be agreed upon by the team and may be adjusted with the mentor's guidance.

For an example of how this component can be used with `@Input()` properties, see below:

<!-- prettier-ignore -->
```html
@if (item.children?.length) {
  <button
    type="button"
    class="sidebar-nav-item"
    [attr.aria-expanded]="expanded"
    [attr.aria-label]="item.label"
    (click)="toggle()"
  >
    <app-icon [name]="item.icon" />
    <span>{{ item.label }}</span>
    <span class="sidebar-nav-item__arrow" aria-hidden="true">
      {{ expanded ? '⌄' : '›' }}
    </span>
  </button>

  @if (expanded) {
    <ul class="sidebar-nav-subitems">
      @for (child of item.children; track child.id) {
        <li>
          <button
            type="button"
            class="sidebar-nav-subitem"
            [class.sidebar-nav-subitem--active]="activeChildId === child.id"
            [attr.aria-current]="activeChildId === child.id ? 'page' : null"
          >
            {{ child.label }}
          </button>
        </li>
      }
    </ul>
  }
} @else {
  <button
    type="button"
    class="sidebar-nav-item"
    [class.sidebar-nav-item--active]="active"
    [attr.aria-current]="active ? 'page' : null"
    [attr.aria-label]="item.label"
  >
    <app-icon [name]="item.icon" />
    <span>{{ item.label }}</span>
  </button>
}
```

## Acceptance Criteria

- `SidebarNavItemComponent` is created under `src/app/shared/components/sidebar/sidebar-nav-item/` (or the equivalent layout components directory).
- The component exposes typed input parameters:
  - `item: NavItem` — the data for the navigation item;
  - `active: boolean` — whether the item is currently selected;
  - `activeChildId: string` — the ID of the currently selected sub-navigation item, if any.

  You may implement inputs with the `@Input()` decorator or Angular signal inputs:

  ```ts
  // @Input() style
  @Input({ required: true }) item!: NavItem;
  @Input() active = false;
  @Input() activeChildId = '';

  // Signal input style
  public item = input.required<NavItem>();
  public active = input<boolean>(false);
  public activeChildId = input<string>('');
  ```

  The parent component passes these values through template bindings, for example `[item]="item"` and `[active]="item.id === activeItem"`. If signal inputs are used, access `item()`, `active()`, and `activeChildId()` in TypeScript and template bindings. In the signal-input example, use `item().children`, `item().label`, `item().icon`, and `active()` instead of signal objects directly.

- The component exposes an optional typed output for notifying the parent when a navigation item or sub-item is selected:

  ```ts
  // @Output() style
  @Output() itemSelected = new EventEmitter<string>();

  // Signal output style
  public itemSelected = output<string>();
  ```

  Emit the selected item's `id` when it is activated, for example `itemSelected.emit(item().id)`. The output binding can be used as `(itemSelected)="handleItemSelection($event)"`. Accordion expansion state may remain internal and does not require an output.

- It renders the item label and icon.
- It visibly highlights the active item using the active navigation state.
- It applies `aria-current="page"` and an active CSS class to the currently selected item using the local active state. `ActiveNavDirective` is not required in this sprint.
- It supports an accordion-style collapsible sub-navigation when the item is configured with `children`.
- Clicking or keyboard activation of the parent item toggles the `expanded` state and updates `aria-expanded`.
- Sub-navigation is rendered in a semantic list (`<ul>/<li>`) and hidden while the accordion is collapsed.
- Includes meaningful unit tests with at least 80% code coverage for `SidebarNavItemComponent`. Tests must verify core behavior and edge cases, including default and custom inputs, active and inactive states, items with and without children, accordion toggling, accessible attributes, keyboard activation, and emitted selection events.
