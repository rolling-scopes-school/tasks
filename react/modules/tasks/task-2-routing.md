# Task 2 — Routing (SPA) (AI era)

> Part of the revised React program. See the program rationale in [`react/.instructions/AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md).

> **Starter:** use your repository created from the [rs-react-setup](https://github.com/rolling-scopes-school/rs-react-setup) template (see [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements)), switch to its **`routing`** branch, and create your working branch from there.

> **Pilot notice.** This course is running in this AI-era format for the **first time**. Tasks,
> templates and AI harnesses are new and may still contain rough edges. Please leave feedback and
> report any issue you hit for **each task** (confusing wording, broken links, template bugs, AI
> assistant quirks, etc.) via this form: **<https://forms.gle/KSnW2ST7XPtAS2PE6>**. Your reports
> directly shape fixes for the next cohort.

## 🧠 What you'll build

A **Character catalog**: a paginated list of items, a detail view, search, an About page, and a 404
page — a single-page application with **client-side routing**. The focus is **routing**: URL-driven
state, nested layouts, and navigation.

Suggested API: **[Rick & Morty API](https://rickandmortyapi.com/)** (no key, paginated, has detail
endpoints). Any key-free paginated API works. **No backend** — the focus is React + routing.

## 🎯 Skills / Learning objectives

- Set up a router and a **nested layout** with an `Outlet`.
- Drive UI from the **URL**: dynamic params, and **pagination synced to the URL**.
- Navigate with links and programmatically.
- Handle **unknown routes** with a 404 page.

## 📖 Required theory

- [Hooks](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/hooks/README.md)
- [React Router](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/router/README.md)
- For TanStack Router: the [official docs](https://tanstack.com/router/latest).
- [Playwright](https://playwright.dev/docs/intro) — end-to-end testing (introduced in this task).

## 🤖 Working with AI (required)

The AI **coaches, you decide**. Keep a mandatory **`CHANGELOG.md`** (per-session steps + justified decisions).
See the full protocol in [`AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md). This starter ships the
coaching harness (`AGENTS.md` + mirrors for each assistant, `CHANGELOG.md`) and the reading for each decision
in `docs/` — the assistant follows those rules and keeps the decision log with you.

**Decision points for this task:**

- **Which router:** React Router **or** TanStack Router. Have the AI present the tradeoffs **neutrally**;
  you choose and justify. Note (the AI should remind you) that this choice pairs with your later
  state/query choices into a coherent stack (see the "library paths" in the program doc) — but it must
  **not** steer your pick.
- If using React Router: **data** vs **declarative** mode.
- **URL schema** for pagination and details (e.g. `?page=2&details=1` vs `/:page/:id`).
- **E2E scope & structure:** which user flows to cover with Playwright (e.g. pagination, master-detail, 404) and how to organize specs (page-object helpers vs inline). Keep E2E on user-visible behavior.

## Functional Requirements (max **100 points**)

### Feature 1: Project setup (**5 points**)

- Vite `react-ts` + Oxlint + Oxfmt + Husky. TypeScript throughout; no `any`/`ts-ignore`.

### Feature 2: Router & nested layout (**15 points**)

- Router configured for **SPA mode**.
- A shared layout renders child routes through an **`Outlet`**.

### Feature 3: List with URL-synced pagination (**20 points**)

- The list page shows items and pagination controls (visible after data loads).
- The current page is reflected in the **URL** and always matches the visible page.
- Changing the search resets the page to 1 and updates the URL.

### Feature 4: Master-detail via `Outlet` (**15 points**)

- Clicking an item opens a **detail view** (route with a param) beside the list, rendered via `Outlet`.
- A loading indicator shows while details load; a close control hides them.
- On first load no item is selected. The URL reflects page + selected item.

### Feature 5: Search reflected in the URL (**10 points**)

- A search control filters results and is reflected in the URL (e.g. `?search=rick`).

### Feature 6: About page (**5 points**)

- An About page with author info and a link to the RS School React course, reachable via a nav link.

### Feature 7: 404 page (**5 points**)

- Any unknown route shows a 404 page with a clear message and a link back to the app. Works on localhost.

### Feature 8: Unit tests (**10 points**)

- Vitest + RTL tests covering routing, pagination, and the detail view. Network mocked. Coverage ≥ the thresholds.

### Feature 9: End-to-end tests (Playwright) (**15 points**)

- Playwright E2E specs in `e2e/` cover the key user journeys: paginating the list, opening and closing a
  detail view, searching, and hitting a 404. Tests run against the built app (`pnpm build && pnpm preview`)
  and pass headlessly.

## Technical Requirements

1. Work on a branch named `routing_{your-github-account}` created from the `routing` branch of your `rs-react-setup` repository; open your Pull Request into `routing` — never into `main`. See [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements) for the full flow.
2. Stack: **Vite + React + TS + Oxlint + Oxfmt + Husky + Vitest + RTL + Playwright**.
3. Function components only (no class components needed here).
4. Keep a `CHANGELOG.md`.
5. Deploy the app (e.g. GitHub Pages, Netlify, Vercel) and add the live link to the PR description. Configure the SPA fallback to `index.html` so direct visits to nested URLs and page reloads work.

## Penalties

- TypeScript not used: **-95** · each `any`: **-20** · each `ts-ignore`: **-20**.
- Class components: **-50 each**. · Direct DOM manipulation or navigation bypassing the router (e.g. `window.location.href = ...`): **-50 each**.
- Component libraries (MUI/AntD): **-100**.
- Coverage below thresholds: statements <80% (≥70%): **-10**; <70% (≥50%): **-30**; all <50%: **-50**.
- No E2E (Playwright) tests: **-30**.
- Missing `CHANGELOG.md`: **-90**.
- App not deployed: **-20**.
- Commits after the deadline: **-40 points**
- Pull Request doesn't follow guideline (including checkboxes in Score) [PR example](https://rs.school/docs/mentoring/pull-request-review-process#pull-request-requirements-pr): **-10 points**

## FAQ

### React Router or TanStack Router?

Your choice — justify it in `CHANGELOG.md`. The AI must stay neutral.

### Does the page param always need to be in the URL?

Yes, e.g. `?page=1` even by default.

### Must the 404 work locally?

Yes — cross-check runs on localhost.
