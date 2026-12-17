# Task 4 — Data Queries (AI era)

> Part of the revised React program. See the program rationale in [`react/.instructions/AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md).

> **Starter:** use your repository created from the [rs-react-setup](https://github.com/rolling-scopes-school/rs-react-setup) template (see [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements)), switch to its **`queries`** branch, and create your working branch from there.

> **Pilot notice.** This course is running in this AI-era format for the **first time**. Tasks,
> templates and AI harnesses are new and may still contain rough edges. Please leave feedback and
> report any issue you hit for **each task** (confusing wording, broken links, template bugs, AI
> assistant quirks, etc.) via this form: **<https://forms.gle/KSnW2ST7XPtAS2PE6>**. Your reports
> directly shape fixes for the next cohort.

## 🧠 What you'll build

A **GitHub explorer**: search repositories or users, browse **paginated** results, open a **detail**
view, and manually refresh data. The focus is **server-state**: fetching, **caching**, invalidation, and
loading/error handling done by a proper query library.

Suggested API: **[GitHub REST API](https://docs.github.com/en/rest)** (unauthenticated; rate-limited but
fine for learning). PokeAPI or any key-free API works. **No backend** — the focus is React data-fetching.

## 🎯 Skills / Learning objectives

- Understand the difference between **client state** and **server state**.
- Use a query library — **RTK Query** (with Redux) **or** **TanStack Query** (with Zustand) — for all API calls.
- Implement **caching** (revisiting a loaded page makes no new request), loading/error states, and
  **manual cache invalidation / refetch**.

## 📖 Required theory

- [Query solutions (RTK Query / TanStack Query)](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/state-management/queries.md)
- [Playwright](https://playwright.dev/docs/intro) — end-to-end testing.

## 🤖 Working with AI (required)

The AI **coaches, you decide**. Keep a mandatory **`CHANGELOG.md`** (per-session steps + justified decisions).
See the full protocol in [`AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md). This starter ships the
coaching harness (`AGENTS.md` + mirrors for each assistant, `CHANGELOG.md`) and the reading for each decision
in `docs/` — the assistant follows those rules and keeps the decision log with you.

**Decision points for this task:**

- **Query library:** RTK Query **or** TanStack Query. It must be **consistent with your state-library
  choice** (Redux→RTK Query; Zustand→TanStack Query). The AI reminds you of this coupling and presents
  tradeoffs **neutrally**; you choose and justify.
- **Cache strategy** (staleTime / cache TTL) — make the TTL configurable via an env variable.
- **Invalidation approach** for the manual refresh.
- **E2E scope & structure:** which flows to cover with Playwright (search + paginate, open a cached detail,
  manual refresh, loading/error states with the network stubbed via Playwright routes).

## Functional Requirements (max **100 points**)

### Feature 1: Project setup (**5 points**)

- Vite `react-ts` + Oxlint + Oxfmt + Husky. TypeScript throughout; no `any`/`ts-ignore`.

### Feature 2: Query library set up (**15 points**)

- RTK Query or TanStack Query integrated and configured; **all** API calls go through it.
- Cache TTL configurable via an environment variable.

### Feature 3: Search + paginated results (**15 points**)

- Search plus paginated results, driven by query hooks.

### Feature 4: Detail view with cached fetch (**15 points**)

- Opening an item fetches and **caches** its detail; reopening it makes no new request.

### Feature 5: Loading & error states (**15 points**)

- Loading indicators while fetching; clear, human-readable error messages on failure.

### Feature 6: Manual cache invalidation / refetch (**5 points**)

- A refresh control **invalidates** the relevant cache and triggers a refetch.

### Feature 7: Cache reuse across navigation (**5 points**)

- Returning to a previously loaded page/query serves from cache (no unnecessary request).

### Feature 8: Unit tests (**10 points**)

- Vitest + RTL tests covering loading, error, and caching behavior. Network mocked. Coverage ≥ thresholds.

### Feature 9: End-to-end tests (Playwright) (**15 points**)

- Playwright E2E specs in `e2e/` cover the key journeys (search + paginate, open a cached detail, manual
  refresh, loading/error). Run against the built app (`pnpm build && pnpm preview`) and pass headlessly.

## Technical Requirements

1. Work on a branch named `queries_{your-github-account}` created from the `queries` branch of your `rs-react-setup` repository; open your Pull Request into `queries` — never into `main`. See [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements) for the full flow.
2. Stack: **Vite + React + TS + Oxlint + Oxfmt + Husky + Vitest + RTL + Playwright** + state library + query library.
3. Keep a `CHANGELOG.md`.
4. Deploy the app (e.g. GitHub Pages, Netlify, Vercel) and add the live link to the PR description.

## Penalties

- TypeScript not used: **-95** · each `any`: **-20** · each `ts-ignore`: **-20**.
- Each API call not made through the chosen query library: **-10 each**.
- Direct DOM manipulation: **-50 each**. · Component libraries (MUI/AntD): **-100**.
- Coverage below thresholds: statements <80% (≥70%): **-10**; <70% (≥50%): **-30**; all <50%: **-50**.
- No E2E (Playwright) tests: **-30**.
- Missing `CHANGELOG.md`: **-90**.
- App not deployed: **-20**.
- Commits after the deadline: **-40 points**
- Pull Request doesn't follow guideline (including checkboxes in Score) [PR example](https://rs.school/docs/mentoring/pull-request-review-process#pull-request-requirements-pr): **-10 points**

## FAQ

### RTK Query or TanStack Query?

Match your state library (Redux→RTK Query, Zustand→TanStack Query). Justify in `CHANGELOG.md`.

### Invalidate vs refetch?

Refetch re-requests the current query; invalidate clears the cache so the next access refetches.

### Can I use TanStack Query / Redux DevTools?

Yes — they aren't UI libraries.
