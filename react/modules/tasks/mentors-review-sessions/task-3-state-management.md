# Mentor Code Review Session Plan: Task 3 State Management + Context - Mini-shop

The online Code Review session follows a clear format. It helps objectively evaluate code quality and the student's engineering independence and conscious use of AI tools, while confirming that the student remains the owner of their codebase.

---

### Step 1. Theoretical Knowledge Evaluation

Where application state lives and how components subscribe to it affects performance, predictability, and UI scalability. Brief, technically accurate answers supported by the official React, Redux Toolkit / Zustand, and Playwright documentation demonstrate the student's engineering maturity and readiness to justify architectural decisions within a team.

#### 1.1. Context API

1. What problem does the Context API solve, and how does it help avoid prop drilling?
2. Describe the basic mechanism: `createContext`, a provider (`<Context>` / `<Context.Provider>`), and reading values with `useContext`. What does `useContext` return if there is no provider higher in the tree?
3. How does context propagation work? Why are all consumers below a provider re-rendered when `value` changes, even if they are wrapped in `React.memo` or use only part of the value?
4. Why does passing a new object as `value` on every provider render cause unnecessary re-renders, and how can this be fixed (`useMemo`, `useCallback`, or splitting contexts for state and dispatch)?
5. How does the new `use` API differ from `useContext` when reading context (for example, can it be called inside conditions)?

#### 1.2. State Management Principles

1. How do local component state, global client state, and server state differ? Why is server data usually moved into a separate query library?
2. What are unidirectional data flow and immutability? Why does direct state mutation break React's change-detection mechanism?
3. What is the fundamental difference between Context and a specialized store in terms of **selective subscription**? For which data is Context suitable, and for which data is a store suitable?
4. What is derived state, and why is it better to calculate it with selectors rather than store it separately (for example, the cart total)?

#### 1.3. Redux Toolkit

1. Name the three principles of Redux and explain why Redux Toolkit is considered the standard way to use Redux today.
2. What do `configureStore` and `createSlice` do? How does Immer allow “mutating” code in reducers without actually mutating state?
3. How do `useSelector` and `useDispatch` work? How are `RootState` and `AppDispatch` typed, and why are typed hooks (`useAppSelector`, `useAppDispatch`) created?
4. What are memoized selectors (`createSelector`), and when are they needed?
5. What capabilities do Redux DevTools provide for debugging (time travel, action history)?

#### 1.4. Zustand

1. How is a Zustand store created with `create`, and why does it not need a provider?
2. How do Zustand selectors work, and why does subscribing to the entire store (`useStore()` without a selector) cause unnecessary re-renders? What is `useShallow` used for?
3. How do `set` and `get` work? How does shallow merge work in `set`, and what does it mean for updating nested objects (for example, the cart's product array)? What is the second `replace` argument used for?
4. What are the `persist` and `devtools` middleware used for?
5. What should be considered when testing a Zustand store (resetting state between tests)?

#### 1.5. State E2E Testing (Playwright)

1. How can Playwright verify that cart state is preserved while navigating between pages and after a reload (`page.reload()`)?
2. How does Playwright isolate tests from each other when state is stored in `localStorage` (a separate `BrowserContext` for each test by default)? How can the required initial cart state be set before a test (`storageState`, `page.addInitScript`, or clearing storage)?
3. How can theme switching be verified in an E2E test (for example, `toHaveAttribute('data-theme', 'dark')`, `emulateMedia({ colorScheme })`)?

---

### Step 2. Preliminary Mentor Review of Deployment, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **Deployment and PR review:** The mentor opens the deployed live version of the application and reviews the Pull Request structure in the repository (work in a separate branch, commits, and absence of conflicts).
- **Documentation review:** Check `CHANGELOG.md` for a chronological record of development decisions and architectural branches: library choice (Redux Toolkit or Zustand) and its relationship to the query library in Task 4, the form of the store and slices (products, cart), justification of "Context vs store" (why theme is in Context and the cart is in a store), and the scope and structure of E2E tests. Also check for a brief description of AI-assistant usage that does not disclose sensitive data.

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
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records architectural decisions (library choice, store structure, Context vs store, and E2E strategy) and briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **UI library ban:** MUI, Ant Design, and similar libraries are not used. The code is written from scratch. _(Penalty: -100 points if they are used)_.
- [ ] **Store immutability:** Direct state mutations in Redux / Zustand are prohibited (for example, `state.items.push(...)` outside an Immer reducer or changing an object obtained from `get()` without `set`). _(Penalty: -20 points for each occurrence)_.
- [ ] **DOM manipulation ban:** Direct DOM manipulation (`document.getElementById`, `querySelector`, and so on) is prohibited. The only allowed exception is setting the theme attribute (for example, `document.documentElement.dataset.theme`) inside `useEffect`. _(Penalty: -50 points for each occurrence)_.
- [ ] **TypeScript is required:** The project is implemented using TypeScript. _(Penalty: -95 points if TypeScript is missing)_.
- [ ] **TypeScript strictness:** The `any` type and ignoring directives such as `@ts-ignore` are prohibited. _(Penalty: -20 points for each `any` or `@ts-ignore`)_.
- [ ] **Test coverage metrics (Vitest + RTL):** Statement coverage ≥ 80%; branch, function, and line coverage ≥ 50%. _(Penalties: statements < 80% (≥ 70%): -10; statements < 70% (≥ 50%): -30; every metric < 50%: -50)_.
- [ ] **E2E tests (Playwright):** Specs in the `e2e/` folder cover adding items to the cart, changing quantity, preserving the cart during navigation, and switching themes. Tests run against the built application (`pnpm build && pnpm preview`) and pass in headless mode. _(Penalty: -30 points if E2E tests are missing)_.
- [ ] **Quality tooling:** Oxlint, Oxfmt, and Husky are configured for automated pre-commit checks.
- [ ] **State distribution:** The cart is stored in a store with partial updates (selective subscription), the theme is stored in Context API, the cart is preserved in `localStorage` across reloads, and written justification for "Context vs store" is present in `README.md` or `CHANGELOG.md`.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the application in development mode and demonstrates a product list, adding and removing cart items, changing quantities, a cart summary (item count and total), preserving the cart when navigating between pages, and switching between light and dark themes.
- **Edge cases:** Adding an item that is already in the cart again (increase quantity rather than create a duplicate), reducing quantity to zero (the item is removed from the cart or the decrease button is disabled at 1 — either behavior is acceptable if justified and implemented consistently), an empty cart, page reload (restoration from `localStorage`), corrupted `localStorage` data, and product loading and error states.
- **Selective subscription demonstration:** The student opens React DevTools Profiler (or enables render highlighting) and demonstrates that adding a cart item does not re-render unrelated components, while switching themes re-renders context consumers.
- **Run E2E tests:** The student runs the Playwright tests (in headless mode or UI mode) and demonstrates that they pass.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "Mini-shop" Project (10 Deep-Dive Project Questions)

The goal is to evaluate how well the student understands the architectural decisions made in the "Mini-shop" project and can justify their choices.

- **Joint review:** Analyze the store and slice structure, selectors, theme provider, persistence mechanism, TypeScript strictness, linter configuration, and unit and E2E tests.

The following 10 deep-dive questions are included in the Step 4 evaluation.

1. **State management library choice:**

   Explain the choice between Redux Toolkit and Zustand. What trade-offs (boilerplate, DevTools, bundle size, learning curve) did you consider? How does this decision relate to the query-library choice in Task 4, and how is it recorded in `CHANGELOG.md`?

2. **Store and slice structure:**

   Explain the store structure: how are `products` and `cart` separated, and how are cart items stored (an array or a normalized object keyed by `id`)? Why was this form chosen, and how does it affect update complexity?

3. **Partial updates and selective subscription:**

   Show the selectors through which components read data from the store. How do you ensure that adding an item does not re-render unrelated UI? Where are `createSelector` / `useShallow` used, and why?

4. **Immutability and actions:**

   Review the actions for adding, removing, and changing quantity. How is immutability ensured (Immer in RTK or explicitly creating new objects in Zustand)? How are edge cases handled (quantity ≤ 0, adding an existing item)?

5. **Derived cart state:**

   How are item count and total sum calculated? Are they stored in the store or calculated with selectors? How is precision handled when calculating fractional prices?

6. **Theme through Context API:**

   Explain the `ThemeProvider` implementation. How is the context value memoized, where is the selected theme stored (is `prefers-color-scheme` and the user's preference considered), and how is the theme attribute applied to the document in `useEffect`? What happens if a component calls the theme hook outside the provider?

7. **Justifying "Context vs store":**

   Explain in your own words why the theme is stored in Context while the cart is stored in a store. What would change in performance if the cart were stored in Context? How is this justification documented in `README.md` or `CHANGELOG.md`?

8. **Cart persistence:**

   How is the cart saved in `localStorage` (`persist` middleware, `store.subscribe`, or a custom layer)? How are parsing errors, data versioning, and store hydration handled when the application starts?

9. **Testing strategy (unit + E2E):**

   How are slices, actions, and selectors tested in isolation? How are components wrapped in store and theme providers in tests (a custom `renderWithProviders` function)? How is store state reset between tests? Which scenarios are covered by Playwright, and has the statement coverage threshold of ≥80% been reached?

10. **Engineering independence, AI coaching, and quality tooling:**

    Compare the AI assistant's initial recommendations with the final code. Did the AI remain neutral in the library choice? Which decisions did you make independently, rejecting generated options? How are Husky pre-commit hooks configured with Oxlint and Oxfmt?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their own codebase, speed in finding files, and debugging skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **“Clear Cart” button (Store Action):**

   Add a cart-clearing action to the store and a "Clear Cart" button in the cart summary that completely resets its contents, including saved data in `localStorage`.

2. **Maximum quantity limit (Business Logic):**

   Limit the quantity of each cart item (for example, to no more than 10). The quantity-increase button should be disabled when the limit is reached, and the action should ignore attempts to exceed it.

3. **New selector and badge (Derived State):**

   Implement a selector that returns the quantity of a specific item in the cart and display a badge with that quantity on the item's card in the product list without unnecessary re-renders of the other cards.

4. **System theme (Context API):**

   Extend the theme context with a `system` mode that follows the operating system's `prefers-color-scheme` and preserves the user's preference.

5. **Write a test (Testing):**

   Write one new test: either a Vitest unit test for a cart action or selector (for example, correctly recalculating the total when quantity changes), or a Playwright E2E test that verifies the cart is restored after `page.reload()`.
