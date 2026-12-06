# Mentor Code Review Session Plan: Task 2 Routing (SPA) - Character Catalog

The online Code Review session follows a clear format. It helps objectively evaluate code quality, engineering independence, and conscious use of AI tools, while confirming that the student remains the owner of their codebase.

---

### Step 1. Theoretical Knowledge Evaluation

Without understanding client-side routing, it is impossible to build a predictable SPA in which the URL is the single source of truth for the interface's navigation state (the current page, search, and selected item). Brief, technically accurate answers supported by the official React Router / TanStack Router and Playwright documentation demonstrate the student's engineering maturity and readiness for professional team communication.

#### 1.1. SPA Routing Fundamentals

1. How does client-side routing in an SPA differ from server-side routing, and what problem does it solve?
2. How does the browser History API work (`pushState`, `replaceState`, and the `popstate` event), and how does a router use it internally?
3. Why may a 404 occur when directly opening a nested URL (for example, `/character/5`) or refreshing the page on a static host, and how can it be fixed (fallback to `index.html`)?

#### 1.2. React Router: Modes and Configuration

1. How do the React Router **declarative**, **data**, and **framework** modes differ? When is each of them appropriate?
2. What is the difference between `BrowserRouter` and `createBrowserRouter` + `RouterProvider`?
3. How are nested routes described, and what role does the `Outlet` component play in a shared layout?
4. What are an index route and a `*` route (splat / catch-all)? How can they be used to implement a 404 page?
5. What are `loader`, route `errorElement` / `ErrorBoundary`, and the `useNavigation` hook used for in data mode?

#### 1.3. Navigation and URL Handling

1. How do `Link` and `NavLink` differ? How does `NavLink` determine a link's active state?
2. In what scenarios should you use programmatic navigation with `useNavigate`, and in what scenarios should you use the `Navigate` component? What does the `replace` option do?
3. What are the `useParams`, `useLocation`, and `useSearchParams` hooks used for? How do path parameters differ from query parameters, and how do you choose between them?
4. Why should the URL be considered a state source (URL as state)? What problems can occur by duplicating this state in `useState`?
5. How do you preserve the current query parameters (page and search) when navigating through `Link` / `NavLink` or `useNavigate` — for example, when opening and closing a detail view?

#### 1.4. TanStack Router (Alternative Choice)

1. What are the key differences between TanStack Router and React Router (type-safe routes and search parameters, file-based / code-based routing)?
2. How are search parameters validated and typed in TanStack Router (`validateSearch`)?

#### 1.5. End-to-End Testing (Playwright)

1. How do E2E tests differ from unit and integration tests, and where do they fit in the testing pyramid?
2. Which locators does Playwright recommend (`getByRole`, `getByLabel`, `getByText`), and why are role-based locators preferred? When is `getByTestId` justified?
3. How do auto-waiting and web-first assertions work (`expect(locator).toBeVisible()`, `toHaveURL()`), and why should fixed `waitForTimeout` calls be avoided?
4. What is the Page Object pattern, and when is it appropriate compared with inline scenarios?
5. How can Playwright intercept and mock network requests with `page.route`, and how can tests be configured to run against a built application (`webServer` in `playwright.config.ts`)?

---

### Step 2. Preliminary Mentor Review of Deployment, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **Deployment and PR review:** The mentor opens the deployed live version of the application and checks direct navigation to nested URLs and page refreshes, as well as the Pull Request structure in the repository (work in a separate branch, commits, and absence of conflicts).
- **Documentation review:** Check `CHANGELOG.md` for a chronological record of development decisions and architectural branches: router choice (React Router or TanStack Router), React Router mode (data or declarative), URL schema for pagination and details, and the scope and structure of E2E tests. Also check for a brief description of AI-assistant usage that does not disclose sensitive data.

#### Final Score Calculation Rules

- The maximum total session score is **100**.
- The mentor assigns the final score based on the combined results of the entire session.
- Recommended contribution distribution for the final score:
  - **40 points** — Step 1 (theoretical questions);
  - **40 points** — Step 4 (code review and in-depth project discussion);
  - **20 points** — Step 5 (live coding).
- Penalties from the checklist below are applied in addition to the score blocks.
- The final score cannot be lower than **0** or higher than **100**.

#### Mentor Project Review Checklist and Penalty System

- [ ] **Deployment and PR:** The application is deployed (live version), the Pull Request is correctly formatted, and the working branch is up to date with the repository's target branch. _(Penalty: -20 points if the deployment is missing)_.
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records architectural decisions (router choice, mode, URL schema, and E2E strategy) and briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **UI library ban:** MUI, Ant Design, and similar libraries are not used. The code is written from scratch. _(Penalty: -100 points if they are used)_.
- [ ] **Component architectural cleanliness:** Only functional components are used; class components are not required for this task. _(Penalty: -50 points for each class component)_.
- [ ] **Ban on DOM manipulation and bypassing the router:** Direct DOM manipulation (`document.getElementById`, `querySelector`, and so on) and navigation that bypasses the router (`window.location.href = ...`) are prohibited. _(Penalty: -50 points for each occurrence)_.
- [ ] **TypeScript is required:** The project is implemented using TypeScript. _(Penalty: -95 points if TypeScript is missing)_.
- [ ] **TypeScript strictness:** The `any` type and ignoring directives such as `@ts-ignore` are prohibited. _(Penalty: -20 points for each `any` or `@ts-ignore`)_.
- [ ] **Test coverage metrics (Vitest + RTL):** Statements ≥ 80%, branches/functions/lines ≥ 50%. _(Penalties: statements 70–79%: -10; statements 50–69%: -30; every metric below 50%: -50)_.
- [ ] **E2E tests (Playwright):** Specs in the `e2e/` folder cover pagination, opening and closing details, search, and the 404 page. Tests run against the built application (`pnpm build && pnpm preview`) and pass in headless mode. _(Penalty: -30 points if E2E tests are missing)_.
- [ ] **Quality tooling:** Oxlint, Oxfmt, and Husky are configured for automated pre-commit checks.
- [ ] **URL synchronization:** The page number is always present in the URL (including `?page=1` by default), changing search resets the page to 1, and the 404 page works on localhost.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the application in development mode and demonstrates a paginated list, search, a detail view beside the list (master-detail through `Outlet`) with a loading indicator, closing details, the About page, and menu navigation.
- **Edge cases:** Direct opening of a copied URL containing page, search, and selected-item parameters; browser Back / Forward button behavior; an empty search result and API error; an unknown route (404); invalid URL values (for example, `?page=abc` or `?page=999`).
- **Run E2E tests:** The student runs the Playwright tests (in headless mode or UI mode) and demonstrates that they pass.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "Character Catalog" Project (10 Deep-Dive Project Questions)

The goal is to evaluate how well the student understands the project's architectural decisions and can justify their choices.

- **Joint review:** Analyze route configuration, layout component structure, URL parameter handling, data-loading layers, TypeScript strictness, linter configuration, and unit and E2E tests.

The following 10 deep-dive questions are included in the Step 4 evaluation.

1. **Router and mode selection:**

   Explain the choice between React Router and TanStack Router, and for React Router, the choice between data and declarative mode. What trade-offs did you consider, and how is this decision recorded in `CHANGELOG.md`? How does it fit with future state-management and query-library choices?

2. **URL schema for pagination and details:**

   Explain the URL schema you selected (for example, `?page=2&details=1` or `/:page/:id`). Why did you choose it, and how does it affect shareable links and browser history?

3. **URL as the single source of truth:**

   Show your implementation in the IDE: how the page number and search query are read from the URL. Is this state duplicated in `useState`? How do you ensure that the visible page always matches the URL and that changing search resets the page to 1?

4. **Nested layout and master-detail through `Outlet`:**

   Show your route configuration in the IDE. How are shared layouts and a detail view rendered beside the list through `Outlet` structured? How does the selected URL schema (nested route with a parameter or query parameter) appear in the route tree? How are page and search parameters preserved when opening and closing details?

5. **Data loading and state handling:**

   Where are the list and details loaded (a route `loader` or `useEffect` in a component)? How are `loading` and `error` states handled, and are requests protected from race conditions during rapid page changes (`AbortController`, ignoring outdated responses)?

6. **Invalid URL handling and the 404 page:**

   How does the application respond to unknown routes and invalid parameters (`?page=abc`, negative page numbers, or a nonexistent character ID)? Why does the 404 page work correctly on localhost and in the deployment?

7. **Typing strictness, data contracts, and quality tools:**

   How are API responses (list, pagination `info`, and detail card) and route parameters typed? Are `any`, `@ts-ignore`, or unsafe type assertions (`as`) used while reading `useParams` / `useSearchParams`?

8. **Routing unit tests and coverage:**

   How are router-dependent components tested with Vitest + RTL (`MemoryRouter`, `createMemoryRouter`, `initialEntries`)? How is the network mocked (Vitest mocks / MSW)? Has the required statement coverage threshold of ≥80% been reached, and what are the branch, function, and line coverage values?

9. **Playwright E2E testing strategy:**

   Which user scenarios are covered by E2E tests, and why? Is the Page Object pattern or inline scenarios used? Which locators are selected, is the API mocked through `page.route` or do the tests use the real API, and how does that affect stability (flaky tests)?

10. **Engineering independence, AI coaching, and quality tooling:**

    Compare the AI assistant's initial recommendations with the final code. Did the AI remain neutral when the router was selected? Which decisions did you make independently, rejecting generated options? How are Husky pre-commit hooks configured with Oxlint and Oxfmt?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their codebase, speed in finding files, and debugging skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **New route in the layout (Routing):**

   Add a new page (for example, "Contacts") with a separate route inside the shared layout and a menu item using `NavLink` with an active-link highlight.

2. **Status filter in the URL (Search Params):**

   Add a character status filter (`alive / dead / unknown`) or an equivalent filter if the selected API does not support status. Reflect the filter in the URL (for example, `?status=alive`), preserve it during pagination, and reset the page to 1 when it changes.

3. **Invalid page normalization (URL Validation):**

   Handle an invalid `page` value in the URL (`?page=abc`, `?page=0`, `?page=-3`). The application should replace it with `?page=1` using navigation with the `replace` option, without adding an unnecessary entry to browser history.

4. **Close details with the Escape key (Programmatic Navigation):**

   Add a handler that closes the detail panel when the `Escape` key is pressed, using programmatic navigation through `useNavigate` while preserving the current page and search parameters.

5. **Write a test (Testing):**

   Write one new test: either a Vitest + RTL unit test that verifies an unknown route renders the 404 page, or a Playwright E2E test that verifies clicking the next-page button makes the URL contain `?page=2` and that the browser Back button returns to the first page.
