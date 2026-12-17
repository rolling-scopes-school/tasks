# Task 8 — Next.js SSR / SSG (AI era)

> Part of the revised React program. See the rationale in [`react/.instructions/AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md).

> **Starter:** use your repository created from the [rs-react-setup](https://github.com/rolling-scopes-school/rs-react-setup) template (see [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements)), switch to its **`nextjs-ssr-ssg`** branch, and create your working branch from there. This starter is already a fresh `create-next-app` (App Router) project; build the app from scratch on top of it.

> **Change from the old task:** there is **no migration** from a previous `api-queries` branch.

> **Pilot notice.** This course is running in this AI-era format for the **first time**. Tasks,
> templates and AI harnesses are new and may still contain rough edges. Please leave feedback and
> report any issue you hit for **each task** (confusing wording, broken links, template bugs, AI
> assistant quirks, etc.) via this form: **<https://forms.gle/KSnW2ST7XPtAS2PE6>**. Your reports
> directly shape fixes for the next cohort.

## 🧠 What you'll build

A **server-rendered application** using **Next.js (App Router)** that reuses the "search results + detail
panel" idea from earlier tasks, but implemented the Next.js way: **React Server Components**, **server
actions**, **file-based routing**, internationalization, and image optimization.

Suggested API: any key-free public API with search + detail (e.g. Rick & Morty, GitHub REST, PokeAPI).
**No custom backend required** beyond Next.js server components / route handlers.

> **Optional:** you may use the experimental [`vinext`](https://github.com/cloudflare/vinext) framework
> instead of Next.js. It is still experimental, but allowed for this task.

## 🎯 Skills / Learning objectives

- Understand **SSR vs CSR vs SSG** and the role of **React Server Components**.
- Build with the **App Router**: file-based routing, shared layouts, server/client components.
- Use **server actions** for data operations (search, CSV generation).
- Add **internationalization** with **next-intl** and optimized images with **`next/image`**.

## 📖 Required theory

- [Next.js SSR/SSG module](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/nextjs-ssr-ssg/README.md)
- [Next.js docs — App Router](https://nextjs.org/docs/app)
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Forms and Server Actions](https://nextjs.org/docs/app/guides/forms)
- [next-intl](https://next-intl.dev/) and its
  [`createNavigation`](https://next-intl.dev/docs/getting-started/app-router/with-i18n-routing#i18n-navigation)
- [Playwright](https://playwright.dev/docs/intro) — end-to-end testing.

## 🤖 Working with AI (required)

The AI **coaches, you decide**. Keep a mandatory **`CHANGELOG.md`** (per-session steps + justified decisions).
See the full protocol in [`AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md). This starter ships the
coaching harness (`AGENTS.md` + mirrors for each assistant, `CHANGELOG.md`) and the reading for each decision
in `docs/` — the assistant follows those rules and keeps the decision log with you.

**Decision points for this task:**

- Which components are **server** vs **client** (move as much as possible to the server).
- **Static (SSG)** vs **dynamic (SSR)** rendering per route.
- Where **server actions** vs client-side data libraries are appropriate.
- **E2E scope & structure:** which flows to cover with Playwright (locale switch, navigation across
  server-rendered routes, search via server action, CSV export). Run against `next build && next start`.

## Functional Requirements (max **100 points**)

### Feature 1: Fresh Next.js App Router app (**5 points**)

- A fresh `create-next-app` (App Router) project — **this starter already is one** — with TypeScript and file-based routing. Builds and runs.

### Feature 2: Internationalization (**10 points**)

- **next-intl** is used for internationalization with at least two languages: **+5**.
- The language can be changed via a **client-side switcher**: **+5**.
- UI and navigation only; API data need not be translated.

### Feature 3: Shared layout (**5 points**)

- A shared root layout is used across all pages.

### Feature 4: 404 page (**5 points**)

- A 404 page is shown for unknown routes.

### Feature 5: Image rendering (**10 points**)

- All images are rendered via **`next/image`** (with `remotePatterns` configured for external URLs).
- If your API has no images, you get these points automatically.

### Feature 6: Localized links (**10 points**)

- All navigation links use **next-intl** `createNavigation` so they work across locales.

### Feature 7: About page as SSG server component (**10 points**)

- The About page content is a **server component** only (no client components for core content): **+5**.
- The About page is **statically generated** (SSG); no client-side data fetching: **+5**.

### Feature 8: Server-side CSV via server action (**10 points**)

- CSV export is compiled and served **from the server** via a server action (e.g. with `useActionState`) or a
  route handler.

### Feature 9: Search results page with server components + SSR (**10 points**)

- The initial load of the search results page (current page + query params) is **server-rendered**: **+5**.
- The results list and layout (including the detail-panel container) are **server components**: **+5**.

### Feature 10: Server actions for search & detail selection (**10 points**)

- Search submissions run through **server actions** / server functions, not ad-hoc client-only `fetch`: **+5**.
- Selecting an item triggers **server-side** data fetching for its detail panel: **+5**.

### Feature 11: End-to-end tests (Playwright) (**15 points**)

- Playwright E2E specs in `e2e/` cover the key journeys (locale switch, navigation across routes, search via
  server action, CSV export). Run against a production server (`next build && next start`) and pass headlessly.

## Technical Requirements

1. Work on a branch named `nextjs-ssr-ssg_{your-github-account}` created from the `nextjs-ssr-ssg` branch of your `rs-react-setup` repository; open your Pull Request into `nextjs-ssr-ssg` — never into `main`. See [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements) for the full flow.
2. **Next.js App Router + TypeScript.** ESLint per Next defaults (this task is the Oxlint carve-out).
   **Playwright** is still required for E2E.
3. Theme switching (if included) implemented by hand (React Context + optional `localStorage`); no `next-themes`.
4. Keep a `CHANGELOG.md`.
5. Deploy the app (e.g. Vercel, Netlify) and add the live link to the PR description.

## Penalties

- TypeScript not used: **-100** · each `any`: **-20** · each `ts-ignore`: **-20**.
- Direct DOM manipulation inside components: **-50 each**.
- Component libraries (MUI/AntD): **-100**.
- No E2E (Playwright) tests: **-30**.
- Missing `CHANGELOG.md`: **-90**.
- App not deployed: **-20**.
- Commits after the deadline: **-40 points**
- Pull Request doesn't follow guideline (including checkboxes in Score) [PR example](https://rs.school/docs/mentoring/pull-request-review-process#pull-request-requirements-pr): **-10 points**

## FAQ

### Do I migrate my old app?

No — build fresh on this starter (it's already a `create-next-app` App Router project).

### Do I translate API data?

No — localize UI and navigation only (texts, headings, labels).

### Where should requests go?

Search results and item details → server (RSC with `searchParams` for the initial load, server actions for search and selection; see Features 9–10). Client data libraries (RTK Query / TanStack Query) are allowed only for extra client-side interactions beyond these requirements. Move as much as possible to the server.

### When should a component be a server component?

Whenever it needs no state or hooks — better for performance and SEO.

### How do I serve the CSV?

Build it on the server. A route handler can send it with proper headers (`Content-Type`, `Content-Disposition`); a server action returns the CSV string, and the client downloads it as a `Blob`.

### What about external images?

Configure `images.remotePatterns` in `next.config`; avoid custom loaders unless strictly necessary.

### Where to deploy?

Anywhere (Vercel, Netlify, GitHub Pages, …). Vercel integrates tightly with Next.js.
