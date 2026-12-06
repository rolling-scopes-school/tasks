# Mentor Code Review Session Plan: Task 5 Advanced Hooks & Patterns - Component Kit

The online Code Review session follows a clear format. It helps objectively evaluate code quality and the student's engineering independence and conscious use of AI tools, while confirming that the student remains the owner of their codebase.

---

### Step 1. Theoretical Knowledge Evaluation

Reusable components with clean APIs, correct focus management, and ARIA markup require understanding advanced hooks and composition patterns. Brief, technically accurate answers supported by the official React and WAI-ARIA Authoring Practices documentation demonstrate the student's engineering maturity and ability to explain why a particular hook was the right tool for a specific situation.

#### 1.1. Refs and Working with the DOM

1. How does `useRef` differ from `useState`? Why does changing `ref.current` not trigger a re-render, and when is this useful?
2. How can a DOM node be accessed with `ref`, and in which scenarios is direct DOM access through `ref` justified (focus, measurement, and scrolling)?
3. How is `ref` passed to a functional component in React 19 (as a prop), and how does this differ from `forwardRef`?
4. What is `useImperativeHandle` used for? Why is an imperative API considered a last resort, and in which cases can it become an antipattern?

#### 1.2. Layout, IDs, and Concurrent Features

1. How does `useLayoutEffect` differ from `useEffect` in execution timing? Which tasks require `useLayoutEffect` (measurement and positioning before painting), and why should it not be overused?
2. What is `useId` used for? Why should `Math.random()` or a counter not be used to generate IDs, and why is `useId` unsuitable for list keys (`key`)?
3. What are transitions in React? How does `useTransition` work, and what does the `isPending` flag mean?
4. How does `useDeferredValue` work, and how does it differ from `useTransition` and from debounce / throttle?
5. What is `useSyncExternalStore` used for, and which tearing problems does it solve when subscribing to an external store?
6. What do `useMemo` and `useCallback` do, and why is memoization background knowledge rather than the primary tool for this task?

#### 1.3. Composition Patterns

1. What are compound components, and how do they share state through Context? Give an example API (`<Tabs><Tabs.List/><Tabs.Panel/></Tabs>`).
2. What is the provider pattern, and how can a context hook be protected from use outside its provider?
3. How do controlled and uncontrolled components differ? How can a component support both modes (`value` / `defaultValue` + `onChange`)?
4. What are render props, and why has this pattern largely been replaced by custom hooks?
5. Which Rules of Hooks must be followed when creating custom hooks, and why must their names start with `use`?

#### 1.4. Portals and Accessibility

1. What is `createPortal` used for, and how do events bubble from a portal (through the React tree or DOM tree)?
2. What WAI-ARIA requirements apply to a modal dialog (`role="dialog"`, `aria-modal`, `aria-labelledby`, focus trap, focus restoration, and closing with Escape)?
3. How is an accessible combobox structured (`role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`, `role="listbox"` / `role="option"`)?
4. Which keyboard interactions are expected for the Tabs pattern (arrow keys, Home / End, and roving `tabindex`)?

#### 1.5. Keyboard and Focus Testing

1. How can `userEvent` (`tab`, `keyboard('{ArrowDown}')`, `keyboard('{Escape}')`) be used to test keyboard interactions in RTL?
2. Why are role-based queries preferred for finding elements (`getByRole`), and how can you verify which element is focused (`toHaveFocus`)?
3. How can custom hooks be tested in isolation with `renderHook`?
4. Why is focus-trap and keyboard-navigation behavior important to verify additionally in a real browser through Playwright rather than only in jsdom?

---

### Step 2. Preliminary Mentor Review of Deployment, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **Deployment and PR review:** The mentor opens the deployed live version of the showcase page and reviews the Pull Request structure in the repository (work in a separate branch, commits, and absence of conflicts).
- **Accessibility review:** The mentor navigates the showcase page using only the keyboard (Tab, arrow keys, Enter, Escape) and, where possible, inspects it through the DevTools Accessibility tab or Lighthouse.
- **Documentation review:** Check `CHANGELOG.md` for a chronological record of development decisions and architectural branches: compound API or prop-based API, controlled or uncontrolled mode for each component, and justification for using `useImperativeHandle`, as well as the scope and structure of E2E tests. Also check for a brief description of AI-assistant usage that does not disclose sensitive data.

#### Final Score Calculation Rules

- The maximum total session score is **100**.
- The mentor assigns the final score based on the combined results of the entire session.
- Recommended contribution distribution for the final score:
  - **40 points** — Step 1 (theoretical questions);
  - **40 points** — Step 4 (code review and in-depth project discussion);
  - **20 points** — Step 5 (live coding).
- Penalties from the checklist below are applied in addition to the block scores.
- The final score cannot be lower than **0** or higher than **100**.

#### Mentor Project Review Checklist and Penalty System

- [ ] **Deployment and PR:** The application is deployed (live version), the Pull Request is correctly formatted, and the working branch is up to date with the repository's target branch. _(Penalty: -20 points if the deployment is missing)_.
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records architectural decisions (component API design, controlled / uncontrolled mode, imperative API justification, and E2E strategy) and briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **UI library ban:** MUI, Ant Design, Radix, Headless UI, and similar libraries are not used. The code is written from scratch. _(Penalty: -100 points if they are used)_.
- [ ] **Focus on advanced hooks:** The implementation focuses on `useRef`, `useLayoutEffect`, `useId`, `useImperativeHandle`, `useTransition` / `useDeferredValue`, rather than `useMemo` / `useCallback` / `React.memo`. A limited, justified use of memoization (for example, a stable handler in a custom hook) is not penalized. _(Penalty: -20 points if the solution is focused on memoization)_.
- [ ] **DOM manipulation ban:** Direct DOM access is allowed only through justified refs (focus and measurement) and portals. Subscriptions to `document` / `window` events inside effects with proper cleanup are also allowed (for example, in `useOnClickOutside` or `useKeyPress`), as is temporarily changing `document.body` styles to lock scrolling and restoring them on unmount. `document.getElementById`, `querySelector`, and so on are prohibited. _(Penalty: -50 points for each occurrence)_.
- [ ] **TypeScript is required:** The project is implemented using TypeScript. _(Penalty: -95 points if TypeScript is missing)_.
- [ ] **TypeScript strictness:** The `any` type and ignoring directives such as `@ts-ignore` are prohibited. _(Penalty: -20 points for each `any` or `@ts-ignore`)_.
- [ ] **Test coverage metrics (Vitest + RTL):** Statement coverage ≥ 80%; branch, function, and line coverage ≥ 50%. _(Penalties: statements < 80% (≥ 70%): -10; statements < 70% (≥ 50%): -30; every metric < 50%: -50)_.
- [ ] **E2E tests (Playwright):** Specs in the `e2e/` folder verify real browser behavior: opening and closing a modal dialog with a focus trap and Escape, keyboard navigation in a combobox, and switching tabs / accordions. Tests run against the built application (`pnpm build && pnpm preview`) and pass in headless mode. _(Penalty: -30 points if E2E tests are missing)_.
- [ ] **Quality tooling:** Oxlint, Oxfmt, and Husky are configured for automated pre-commit checks.
- [ ] **Accessibility and component set:** The project includes a compound component, a modal dialog rendered through a portal, a combobox with `useId` and `useImperativeHandle`, a responsive filterable list, a custom-hook library, and a showcase page, with correct ARIA markup and full keyboard operability.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the showcase page in development mode and demonstrates every component in the kit: a compound component (Tabs / Accordion), a modal dialog / popover, a combobox / autocomplete, a responsive filterable list, and custom hooks (for example, `useOnClickOutside`, `useMediaQuery`).
- **Keyboard and focus:** The student demonstrates mouse-free operation: cycling focus inside a modal dialog (focus trap), closing with Escape and outside clicks, returning focus to the trigger button, navigating combobox options with arrow keys, selecting with Enter, and switching tabs with arrow keys.
- **Edge cases:** Positioning a popover near the window edge (offset / flip), no combobox matches, filtering a large list (thousands of items) without input lag, and multiple component instances on a page (unique IDs).
- **Run E2E tests:** The student runs the Playwright tests (in headless mode or UI mode) and demonstrates that they pass.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "Component Kit" Project (10 Deep-Dive Project Questions)

The goal is to evaluate how well the student understands the architectural decisions made in the "Component Kit" project and can justify their choices.

- **Joint review:** Analyze component APIs, advanced hook usage, focus management, ARIA markup, custom hooks, TypeScript strictness, linter configuration, and unit and E2E tests.

The following 10 deep-dive questions are included in the Step 4 evaluation.

1. **Compound component API design:**

   Show your compound component implementation in the IDE. Explain the choice between a compound API and a prop-based API. How do child components obtain shared state through Context? What happens if a child is used outside its parent? How is this decision recorded in `CHANGELOG.md`?

2. **Controlled vs. uncontrolled:**

   For every component in the kit, explain which mode is supported and why. How are both modes implemented (`value` / `defaultValue` + `onChange`), and how is switching modes prevented during the component lifecycle?

3. **Modal dialog / popover: portal and positioning:**

   Show your portal and positioning implementation in the IDE. Explain rendering through `createPortal`: where is the portal mounted, and how is it removed on unmount? Did you use `useLayoutEffect` or `useEffect` for measuring and positioning the popover — and why? If `useLayoutEffect` was not used, what would change if it were applied instead?

4. **Focus management through useRef:**

   Explain the implementation of the focus trap, focus restoration to the trigger, closing with Escape and outside clicks. Which refs are used, how is the list of focusable elements determined, and how are event handlers cleaned up?

5. **Combobox: useId and ARIA markup:**

   How are the label, input, description, and option list connected with `useId`? How is keyboard navigation implemented (`aria-activedescendant` or moving focus), and how is ID uniqueness guaranteed with multiple instances on a page?

6. **Imperative API through useImperativeHandle:**

   Which methods (for example, `focus`, `reset`) does the combobox expose, and why are they difficult or inconvenient to implement declaratively? How is the ref interface typed? Where in the project would an imperative API be an antipattern?

7. **List responsiveness: useDeferredValue / useTransition:**

   How is the responsive filterable list implemented? Why was `useDeferredValue`, `useTransition`, or both selected? How is the "stale data" state displayed (`isPending` / comparing `value !== deferredValue`), and how was UI responsiveness demonstrated?

8. **Custom-hook library:**

   Explain the implementation of custom hooks (for example, `useOnClickOutside`, `useMediaQuery`). How are subscriptions cleaned up, how are current handlers retained without unnecessary resubscriptions, and how is correctness handled with SSR / absence of `window.matchMedia`? Is `useSyncExternalStore` used as a bonus, and why?

9. **Testing strategy (unit + E2E):**

   How were keyboard interaction, focus, and custom hooks tested with `userEvent` and `renderHook`? Which scenarios were moved to Playwright because jsdom cannot reproduce them reliably (layout and real focus)? Has the statement coverage threshold of ≥80% been reached?

10. **Engineering independence, AI coaching, and quality tooling:**

    Compare the AI assistant's initial recommendations with the final code. Did the AI suggest memoization or a third-party headless library, and how did you respond? Which decisions did you make independently? How are Husky pre-commit hooks configured with Oxlint and Oxfmt?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their own codebase, speed in finding files, and debugging skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **Home / End keys in Tabs (Keyboard Navigation):**

   Add navigation to the first and last elements in the compound Tabs (or Accordion) component using the Home and End keys, with correct focus movement and active-item updates.

2. **Controlled mode for a compound component (Controlled API):**

   Add controlled mode to a Tabs / Accordion component (`value` + `onChange` / `onValueChange`) while preserving the existing uncontrolled mode (`defaultValue`) and demonstrate controlling the active tab externally. If the component already supports both modes, the mentor selects another task.

3. **New imperative API method (useImperativeHandle):**

   Extend the combobox imperative API with an `open()` (or `clear()`) method and add an external button to the showcase page that invokes this method through a `ref`.

4. **New custom hook (Custom Hook):**

   Implement a custom hook (for example, `useKeyPress('Escape', handler)` or `useLockBodyScroll`) with correct handler cleanup and use it in a modal dialog instead of the existing logic.

5. **Write a test (Testing):**

   Write one new test: either a Vitest + RTL unit test with `userEvent` that verifies focus returns to the trigger button after closing a modal dialog with Escape, or a Playwright E2E test that verifies pressing Tab on the last focusable element of a modal dialog moves focus to the first one.
