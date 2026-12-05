# Mentor Code Review Session Plan: Task 4 Data Queries - GitHub Explorer

The online Code Review session follows a clear format. It helps objectively evaluate code quality and the student's engineering independence and conscious use of AI tools, while confirming that the student remains the owner of their codebase.

---

### Step 1. Theoretical Knowledge Evaluation

Server state follows its own rules: it is asynchronous, can become outdated, and belongs to an external source. Without understanding caching, invalidation, and the request lifecycle, it is impossible to build a fast and predictable application. Brief, technically accurate answers supported by the official RTK Query / TanStack Query and Playwright documentation demonstrate the student's engineering maturity and readiness to justify architectural decisions within a team.

#### 1.1. Client State and Server State

1. How does server state differ from client state? Why is it considered an antipattern to store API responses manually in `useState` / a global store?
2. Which problems of manual data loading through `useEffect` + `fetch` do query libraries solve (request deduplication, caching, race conditions, retries, and background updates)?
3. What is stale-while-revalidate, and how does it affect the user experience?

#### 1.2. Caching and Invalidation

1. What is a cache key (query key / cache key), and why must request parameters (search and page) be included in it?
2. How do "stale" and "inactive / unused" data differ? How do `staleTime` and `gcTime` in TanStack Query or `keepUnusedDataFor` in RTK Query relate to them?
3. What is the difference between `refetch` and cache invalidation (`invalidateQueries` / `invalidateTags`)? In which scenarios is each approach appropriate?
4. Which events trigger a request by default (component mounting, window focus, and network recovery), and how can they be configured?
5. How can previous data be preserved during pagination to avoid UI flickering (`placeholderData: keepPreviousData` in TanStack Query or `data` / `currentData` in RTK Query)?

#### 1.3. RTK Query

1. How is the API layer described through `createApi` and `fetchBaseQuery`? Why is it recommended to use one `createApi` instance per base URL?
2. How is RTK Query connected to the store (`reducerPath`, `middleware`), and what is `setupListeners` used for?
3. How do `isLoading` and `isFetching` differ in auto-generated hooks (`useGetXQuery`)?
4. How does the tagging system work: `tagTypes`, `providesTags`, and `invalidatesTags`? How can the cache be invalidated manually through `api.util.invalidateTags`?
5. How is the lifetime of unused cache data configured with `keepUnusedDataFor`, and what are `refetchOnMountOrArgChange` and `skip` used for?

#### 1.4. TanStack Query

1. What are `QueryClient` and `QueryClientProvider` used for? Why should `QueryClient` be created once rather than on every render?
2. How does the `useQuery` hook work (`queryKey`, `queryFn`), and how do the `status` values (`pending | error | success`) differ from the `fetchStatus` values (`fetching | paused | idle`)?
3. How do `queryClient.invalidateQueries` and partial key matching work?
4. How are dependent queries (`enabled`) and data prefetching (`prefetchQuery`) implemented?
5. What debugging capabilities do TanStack Query DevTools provide for inspecting the cache?

#### 1.5. Async Request Testing

1. How can the network be mocked in unit tests (MSW, Vitest mocks)? Why is MSW considered preferable?
2. Why does each test need a fresh `QueryClient` / store, and why should retries be disabled (`retry: false`) in tests?
3. How can Playwright stub the network through `page.route` and simulate a response delay (loading state) or an error (500, 403 / 429 due to rate limiting)?
4. How can an E2E test prove that reopening an item is served from cache and does not make a new request (counting requests through `page.on('request')` or `page.route`)?

---

### Step 2. Preliminary Mentor Review of Deployment, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **Deployment and PR review:** The mentor opens the deployed live version of the application and reviews the Pull Request structure in the repository (work in a separate branch, commits, and absence of conflicts).
- **Network request review:** The mentor opens the Network tab in DevTools and verifies that reopening an already loaded page or detail card within the cache TTL does not trigger a new request, while the refresh button does.
- **Documentation review:** Check `CHANGELOG.md` for a chronological record of development decisions and architectural branches: query-library choice and its consistency with the state library (Redux → RTK Query, Zustand → TanStack Query), caching strategy (TTL through an environment variable), approach to invalidation on manual refresh, and the scope and structure of E2E tests. Also check for a brief description of AI-assistant usage that does not disclose sensitive data (including the absence of GitHub tokens in the repository).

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
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records architectural decisions (query-library choice, cache strategy, invalidation approach, and E2E strategy) and briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **UI library ban:** MUI, Ant Design, and similar libraries are not used. The code is written from scratch (TanStack Query DevTools and Redux DevTools are allowed). _(Penalty: -100 points if they are used)_.
- [ ] **All requests through a query library:** Direct `fetch` / `axios` calls in components and `useEffect` calls that bypass RTK Query / TanStack Query are prohibited. _(Penalty: -10 points for each such request)_.
- [ ] **DOM manipulation ban:** Direct DOM manipulation (`document.getElementById`, `querySelector`, and so on) is prohibited. _(Penalty: -50 points for each occurrence)_.
- [ ] **TypeScript is required:** The project is implemented using TypeScript. _(Penalty: -95 points if TypeScript is missing)_.
- [ ] **TypeScript strictness:** The `any` type and ignoring directives such as `@ts-ignore` are prohibited. _(Penalty: -20 points for each `any` or `@ts-ignore`)_.
- [ ] **Test coverage metrics (Vitest + RTL):** Statement coverage ≥ 80%; branch, function, and line coverage ≥ 50%. _(Penalties: statements < 80% (≥ 70%): -10; statements < 70% (≥ 50%): -30; every metric < 50%: -50)_.
- [ ] **E2E tests (Playwright):** Specs in the `e2e/` folder cover search and pagination, opening a cached detail card, manual refresh, and loading and error states with the network stubbed through `page.route`. Tests run against the built application (`pnpm build && pnpm preview`) and pass in headless mode. _(Penalty: -30 points if E2E tests are missing)_.
- [ ] **Quality tooling:** Oxlint, Oxfmt, and Husky are configured for automated pre-commit checks.
- [ ] **Caching and configuration:** Cache TTL is configured through an environment variable (for example, `VITE_CACHE_TTL`) with a safe default value. Returning to a previously loaded page does not trigger a request, the refresh button invalidates the corresponding cache entry, and errors are displayed with clear, user-friendly text.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the application in development mode and demonstrates repository or user search, paginated results, opening a detail card, returning to previously loaded pages, and manually refreshing data.
- **Cache demonstration:** With the Network tab open (and/or TanStack Query DevTools / Redux DevTools), the student demonstrates that reopening a cached page or detail card is served from cache, while pressing the refresh button or returning to data after the TTL has expired triggers a new request.
- **Edge cases:** An empty search query (no network request is sent — `skip` in RTK Query or `enabled: false` in TanStack Query — and the user sees a hint or empty state), no search results, network error (offline mode in DevTools), GitHub API rate-limit exceedance (403 / 429), nonexistent item (404), and rapid page changes (no flickering or outdated responses).
- **Run E2E tests:** The student runs the Playwright tests (in headless mode or UI mode) and demonstrates that they pass.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "GitHub Explorer" Project (10 Deep-Dive Project Questions)

The goal is to evaluate how well the student understands the architectural decisions made in the "GitHub Explorer" project and can justify their choices.

- **Joint review:** Analyze the API layer, cache keys, TTL and invalidation configuration, error handling, TypeScript strictness, linter configuration, and unit and E2E tests.

The following 10 deep-dive questions are included in the Step 4 evaluation.

1. **Query-library choice and stack consistency:**

   Explain the choice between RTK Query and TanStack Query. How does it align with the state-management library selected in Task 3? What trade-offs did you consider, and how is this decision recorded in `CHANGELOG.md`?

2. **API-layer architecture:**

   Explain where and how endpoints are described (`createApi` / custom hooks with `useQuery`). How are the base URL, headers, and response parsing organized? Are there direct `fetch` calls in the code that bypass the query library?

3. **Cache keys and pagination:**

   Show how cache keys are formed (endpoint arguments / `queryKey`) for search, pagination, and detail cards. How do you ensure that different pages and search queries are cached separately? How has flickering between pages been prevented?

4. **Caching strategy and TTL from an environment variable:**

   How is the cache TTL read from an environment variable (`import.meta.env`), typed, and validated? What happens if the variable is not set or contains an invalid value? Why was this particular default value selected?

5. **Manual invalidation and refetch:**

   Explain your approach to the refresh button: `refetch`, `invalidateTags` / `invalidateQueries`, or clearing the cache. Which cache entries are invalidated, and why not the entire cache?

6. **Loading and error state handling:**

   How are initial loading and background refresh distinguished (`isLoading` vs `isFetching`, `status` vs `fetchStatus`)? How are API errors (network, 403 / 429 rate limit, 404) converted into clear messages for the user? Are retries (`retry`) configured, and why?

7. **Separating client and server state:**

   Which state is stored in the store (Redux / Zustand), which in the URL, and which only in the query-library cache? Is server data duplicated in the client store, and why should this be avoided?

8. **Typing strictness and data contracts:**

   How are GitHub API responses typed (search results, `total_count`, detail card) and errors (`FetchBaseQueryError` / `Error`)? Are `any`, `@ts-ignore`, or unsafe type assertions used?

9. **Testing strategy (unit + E2E):**

   How are loading, error, and caching behavior tested in Vitest + RTL? How is the network mocked (MSW / Vitest mocks), and is a fresh `QueryClient` / store created for each test? How do Playwright tests stub the network through `page.route` and prove that no duplicate request occurs? Has the statement coverage threshold of ≥80% been reached?

10. **Engineering independence, AI coaching, and quality tooling:**

    Compare the AI assistant's initial recommendations with the final code. Did the AI remind you about the relationship between the query library and the Task 3 choice while remaining neutral? Which decisions did you make independently, rejecting generated options? How are Husky pre-commit hooks configured with Oxlint and Oxfmt?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their own codebase, speed in finding files, and debugging skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **Background refresh indicator (Fetching State):**

   Add a small "Refreshing…" indicator that appears only during a background request (`isFetching` / `fetchStatus === 'fetching'`) when data is already displayed on screen, and not during initial loading.

2. **Next-page prefetching (Prefetching):**

   Implement prefetching of the next results page when hovering over the "Next page" button (`usePrefetch` in RTK Query or `queryClient.prefetchQuery` in TanStack Query), and demonstrate in the Network tab that no new request occurs after clicking.

3. **Dependent query new endpoint (Dependent Query):**

   Add a block to the detail card (for example, a list of the repository's latest releases or languages) that is loaded by a separate endpoint only after the main card has loaded successfully (`skip` in RTK Query or `enabled` in TanStack Query).

4. **Retry button for an error (Error Recovery):**

   Add a "Retry" button to the error message that sends a new request using the current parameters. The button should be disabled while the retry request is in progress.

5. **Write a test (Testing):**

   Write one new test: either a Vitest + RTL unit test with MSW that verifies a clear message is displayed for an API 500 response, or a Playwright E2E test that verifies reopening a detail card does not trigger a new network request.
