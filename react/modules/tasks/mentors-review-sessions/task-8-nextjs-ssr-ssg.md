# Mentor Code Review Session Plan: Task 8 Next.js SSR / SSG - Server-Rendered Search App

The online Code Review session follows a clear format. It helps objectively evaluate code quality and the student's engineering independence and conscious use of AI tools, while confirming that the student remains the owner of their codebase.

> **Task-specific feature:** The project is created from scratch with `create-next-app` (App Router) and is not migrated from previous tasks. Instead of Oxlint / Oxfmt, the default Next.js ESLint configuration is used. The experimental `vinext` framework may be used instead of Next.js. If the student selected `vinext`, the `next build` / `next start` commands in this plan are replaced with the equivalent `vinext` build and start commands. The student confirms About-page static generation using a method supported by `vinext` (build output or ready-made HTML in build artifacts) and explains the method to the mentor.

---

### Step 1. Theoretical Knowledge Evaluation

The student should understand where code executes — on the server or in the browser — and how to select a rendering strategy for each route. This determines performance, SEO, security, and client-bundle size. Brief, technically accurate answers supported by the official React and Next.js documentation demonstrate the student's engineering maturity and readiness to justify architectural decisions within a team.

#### 1.1. Rendering Strategies

1. How do CSR, SSR, and SSG differ? What are the advantages and disadvantages of each approach for initial render time, SEO, server load, and data freshness?
2. What is hydration? Which hydration errors (hydration mismatches) occur, and how can they be avoided (`Date.now()`, `window`, and random values)?
3. What is ISR (Incremental Static Regeneration), and what do revalidation methods mean (`revalidate`, `revalidatePath`, `revalidateTag`)?
4. What alternatives to Next.js for SSR / SSG exist in the React ecosystem (React Router framework mode and TanStack Start)?

#### 1.2. React Server Components

1. What are React Server Components (RSC), and how do they differ from SSR for client components? Why do server components not enter the client bundle?
2. How do server and client components differ? What cannot be used in server components (state, effects, event handlers, browser APIs)?
3. What does the `'use client'` directive do, and why does it create a boundary rather than mark a single component? How can a server component be passed inside a client component (through `children`)?
4. What restrictions apply to props passed from a server component to a client component (serialization)?
5. What are `server-only` / `client-only` used for, and how can secrets be protected from leaking into client code?

#### 1.3. Next.js App Router

1. How does file-based routing work in App Router (`page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, dynamic segments `[id]`)?
2. How does the root layout differ from nested layouts, and why is a layout not re-rendered when navigating between child pages?
3. How does Next.js determine whether a route is static or dynamic? Which APIs make a route dynamic (`searchParams`, `cookies()`, `headers()`, `fetch` with `cache: 'no-store'`)? What are `generateStaticParams` and `export const dynamic` used for?
4. How does `fetch` caching work in Next.js, and how is it controlled?
5. What are Route Handlers (`route.ts`) used for, and when should they be used instead of server actions?
6. How do `loading.tsx` and streaming through `Suspense` work?

#### 1.4. Server Actions

1. What are server actions / server functions, and how are they declared (`'use server'`)? How are they invoked from a form (`action`) and from client code?
2. How can `useActionState` and `useFormStatus` be used with server actions to display the result and submission state?
3. Why should server actions be treated as public endpoints (input validation and authorization)?
4. How can a file (for example, CSV) be returned from a route handler, and which headers are required (`Content-Type`, `Content-Disposition`)? Why can't a server action set these headers, and how can the file be downloaded on the client in that case (`Blob`, `URL.createObjectURL`)?

#### 1.5. Internationalization, Images, and E2E

1. How does internationalization with next-intl work in App Router (`[locale]` segment, `middleware` / `proxy`, `getTranslations` in server components, `useTranslations` in client components)?
2. What is the `createNavigation` function used for, and how do its `Link`, `useRouter`, and `redirect` differ from the standard helpers in `next/link` and `next/navigation`?
3. Which optimizations does `next/image` perform (lazy loading, responsive sizes, modern formats, and CLS prevention)? What are `remotePatterns`, `width` / `height`, `fill`, `sizes`, and `priority` used for?
4. Why should Next.js E2E tests run against a production build (`next build && next start`) instead of a development server? How can `webServer` be configured in `playwright.config.ts` for this scenario?

---

### Step 2. Preliminary Mentor Review of Deployment, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **Deployment and PR review:** The mentor opens the deployed live version of the application and reviews the Pull Request structure in the repository (work in a separate branch, commits, and absence of conflicts).
- **Rendering review:** The mentor opens the page source (View Page Source) or disables JavaScript and verifies that search results and the About page are present in server-rendered HTML. In `next build` output, the mentor verifies that About is marked as static (○ / ●) and the search page as dynamic (ƒ).
- **Documentation review:** Check `CHANGELOG.md` for a chronological record of development decisions and architectural branches: separation of server and client components, SSG or SSR for each route, use of server actions versus client data libraries, and the scope and structure of E2E tests. Also check for a brief description of AI-assistant usage that does not disclose sensitive data.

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
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records architectural decisions (server / client boundaries, SSG / SSR, server actions versus client libraries, and E2E strategy) and briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **UI library ban:** MUI, Ant Design, and similar libraries are not used. The code is written from scratch. Theme switching, if present, is implemented manually through React Context without `next-themes`. _(Penalty: -100 points if UI libraries are used)_.
- [ ] **DOM manipulation ban:** Direct DOM manipulation inside components (`document.getElementById`, `querySelector`, and so on) is prohibited. _(Penalty: -50 points for each occurrence)_.
- [ ] **TypeScript is required:** The project is implemented using TypeScript. _(Penalty: -100 points if TypeScript is missing)_.
- [ ] **TypeScript strictness:** The `any` type and ignoring directives such as `@ts-ignore` are prohibited. _(Penalty: -20 points for each `any` or `@ts-ignore`)_.
- [ ] **E2E tests (Playwright):** Specs in the `e2e/` folder cover language switching, navigation between server routes, search through a server action, and CSV export. Tests run against the production server (`next build && next start`) and pass in headless mode. _(Penalty: -30 points if E2E tests are missing)_.
- [ ] **Quality tooling:** ESLint uses the default Next.js configuration, and the project builds successfully with `next build`.
- [ ] **Next.js architecture:** The project uses App Router and file-based routing, a shared root layout, a 404 page, next-intl with at least two languages and a client-side switcher, all links through `createNavigation`, all images through `next/image` with `remotePatterns`, the About page is a statically generated server component, search results render on the server, and search, item selection, and CSV generation run on the server.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the application (`next dev` and/or `next build && next start`) and demonstrates search, pagination, opening a detail panel, CSV export, the About page, language switching, and the 404 page.
- **Server rendering demonstration:** The student shows server-returned HTML (View Page Source or a request with JavaScript disabled), `next build` output with route types, and the Network tab, which should show that search and item selection run through server actions (POST requests / RSC payload) rather than direct external-API requests from the browser.
- **Edge cases:** Direct navigation to a URL with search parameters and a selected item, language switching on a parameterized page (preserving query parameters), unknown route and unknown locale, empty search result, API error (`error.tsx`), loading state (`loading.tsx` / `useFormStatus`), and CSV download with a valid filename and encoding.
- **Run E2E tests:** The student runs the Playwright tests against the production build and demonstrates that they pass.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "Server-Rendered Search App" Project (10 Deep-Dive Project Questions)

The goal is to evaluate how well the student understands the project's architectural decisions and can justify their choices.

- **Joint review:** Analyze the `app/` folder structure, `'use client'` boundaries, server actions and route handlers, next-intl configuration, `next.config`, TypeScript strictness, ESLint configuration, and E2E tests.

The following 10 deep-dive questions are included in Step 4.

1. **Server/client component boundary:**

   Show which components are client components (`'use client'`) and why. How was the client portion minimized? Are server components passed into client components through `children`? How is this decision recorded in `CHANGELOG.md`?

2. **Rendering strategy per route:**

   Explain every route: which is static (SSG), which is dynamic (SSR), and why. How did you confirm that the About page is static (`next build` output), and what made the search page dynamic? How does the `[locale]` segment enable static About-page generation (`generateStaticParams` for all locales, `setRequestLocale`), and what happens without them?

3. **App Router structure and layouts:**

   Explain the `app/` folder structure (`[locale]` segment, root layout, `not-found.tsx`, `loading.tsx`, `error.tsx`). How is the shared layout structured, and how are unknown routes and locales handled?

4. **Server rendering of the search page:**

   How does the search page receive `searchParams` (current page, search query, selected item) and render the initial load on the server? Which parts (the list and detail-panel container) are server components?

5. **Server actions for search and item selection:**

   Show the server actions for search and detail loading. How are they invoked from the client (`form action`, `useActionState`, `startTransition`)? How is the URL updated, and how is the result returned to the interface? Is server-side input validation performed?

6. **CSV export on the server:**

   Explain the CSV-generation implementation (server action or route handler). How are data and special characters (commas, quotes, line breaks) escaped? How is the file delivered to the user: `Content-Type` / `Content-Disposition` headers in a route handler or a client-side `Blob` for a server action? How is encoding handled (UTF-8, BOM)?

7. **Internationalization with next-intl:**

   How are next-intl (`routing`, `request`, `middleware` / `proxy`), message files, and the default locale configured? How are translations used in server (`getTranslations`) and client (`useTranslations`) components? How is client-side language switching implemented while preserving the current path and parameters?

8. **Localized links and images:**

   Demonstrate that every link uses `Link` / `useRouter` from `createNavigation`. How are `remotePatterns` configured in `next.config`, and how are image dimensions (`width` / `height` or `fill` + `sizes`) specified to prevent CLS?

9. **Typing, caching, and security:**

   How are API responses, `params` / `searchParams` (including asynchronous `params` in newer Next.js versions), and server-action results typed? Are `any` or `@ts-ignore` used? How is `fetch` caching configured, and do environment variables leak into the client bundle?

10. **E2E testing strategy and AI coaching:**

    Which scenarios are covered by Playwright, and how are specs organized? How is `webServer` configured for `next build && next start`? How is CSV downloading verified (`page.waitForEvent('download')`)? Compare the AI assistant's recommendations with the final code: which server/client boundary decisions did you make independently, rejecting generated suggestions?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their own codebase, speed in finding files, and debugging skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **New language (Internationalization):**

   Add a third language to the next-intl configuration, create a message file containing translations for several key strings, and demonstrate that the language switcher and localized links work for the new locale.

2. **New static page (SSG + Server Component):**

   Add a new page (for example, "Contacts" or "FAQ") as a server component with translations through `getTranslations`, add a link to it in the navigation through `createNavigation`, and show in `next build` output that the page is statically generated.

3. **Server-action submission indicator (useFormStatus):**

   Add a button to the search form that becomes disabled and displays "Searching…" while a server action is running, using `useFormStatus` (or `isPending` from `useActionState`).

4. **New CSV column (Server Action / Route Handler):**

   Add a new column to the exported CSV (for example, the creation date or item URL), correctly escape its values, and demonstrate the downloaded file.

5. **Write an E2E test (Testing):**

   Write one Playwright E2E test verifying that after switching language on a page with search parameters, the URL contains the new locale, the search parameters are preserved, and the page heading is displayed in the selected language. Alternatively, test that the downloaded CSV has the expected filename.
