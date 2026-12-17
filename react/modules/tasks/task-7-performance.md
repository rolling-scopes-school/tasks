# Task 7 — Performance (AI era)

> Part of the revised React program. See the rationale in [`react/.instructions/AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md).

> **Starter:** use your repository created from the [rs-react-setup](https://github.com/rolling-scopes-school/rs-react-setup) template (see [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements)), switch to its **`performance`** branch, and create your working branch from there.

> This task is **profiling-focused** and starts from a **provided unoptimized app** (not a fresh scaffold).

> It is the one core task **without Playwright** — the focus is measurement and memoization.

> **Pilot notice.** This course is running in this AI-era format for the **first time**. Tasks,
> templates and AI harnesses are new and may still contain rough edges. Please leave feedback and
> report any issue you hit for **each task** (confusing wording, broken links, template bugs, AI
> assistant quirks, etc.) via this form: **<https://forms.gle/KSnW2ST7XPtAS2PE6>**. Your reports
> directly shape fixes for the next cohort.

## 🧠 What you'll build

You **optimize an intentionally unoptimized** React app that displays CO₂-emissions data. All features are
already implemented; your job is to **profile** it with the React DevTools Profiler, find the bottlenecks,
apply React optimization techniques, and **measure the improvement** — documenting before/after in a
`PERFORMANCE.md` report.

This branch is the starter: the unoptimized app is already in `src/`. `pnpm install` also downloads the
CO₂ dataset (~90 MB) into `public/data/` (re-run with `pnpm data` if it failed); then `pnpm dev`.

## 🎯 Skills / Learning objectives

- Use the **React DevTools Profiler** to find re-render and commit-duration bottlenecks.
- Apply **memoization** correctly: `useMemo`, `useCallback`, `React.memo` — and know when _not_ to.
- Optimize list rendering: proper **keys** and **virtualization**.
- Measure and **document** improvement (before/after, % change).

## 📖 Required theory

- [Profiling Workflow Guide](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/task-7-profiling-workflow-guide.md)
- [React DevTools Profiler](https://react.dev/learn/react-developer-tools)

## 🤖 Working with AI (required)

The AI **coaches, you decide**. Keep a mandatory **`CHANGELOG.md`** (per-session steps + justified decisions).
See the full protocol in [`AI_ERA_PROGRAM.md`](https://github.com/rolling-scopes-school/tasks/blob/master/react/.instructions/AI_ERA_PROGRAM.md). This starter ships the
coaching harness (`AGENTS.md` + mirrors for each assistant, `CHANGELOG.md`) and the reading for each decision
in `docs/` — the assistant follows those rules and keeps the decision log with you.

**Decision points for this task:**

- **Where each optimization belongs:** which computations deserve `useMemo`, which handlers `useCallback`,
  which components `React.memo` — justified by _profiler evidence_, not applied blindly.
- **Virtualization approach:** a library (`react-window`/`react-virtualized`) vs a hand-rolled window; the
  tradeoffs.
- **Measurement methodology:** which interactions to profile and which metrics prove the improvement.

> The AI must not "optimize everything." Coach the student to change one thing at a time and **re-profile**,
> so each optimization is justified by a measured effect (recorded in `CHANGELOG.md` and `PERFORMANCE.md`).

## Functional Requirements (max **100 points**)

### Phase 1: Initial profiling / baseline (**15 points**)

- Profile the unoptimized app for the required interactions (sort, search, change year, toggle columns) and
  capture commit/render durations + flame charts, documented with screenshots in `PERFORMANCE.md`.

### Phase 2: Apply optimizations (**70 points**)

- `useMemo` for computed values: **+12**
- `useCallback` for handlers: **+12**
- `React.memo` to cut unnecessary re-renders: **+12**
- Correct **keys** for all lists/tables: **+12**
- **Virtualization** for the large list: **+22**

### Phase 3: Final profiling / comparison (**15 points**)

- Re-profile the same interactions, compare to baseline in `PERFORMANCE.md` with screenshots, and compute
  the **% improvement** per metric.

## Technical Requirements

1. Work on a branch named `performance_{your-github-account}` created from the `performance` branch of your `rs-react-setup` repository; open your Pull Request into `performance` — never into `main`. See [Repository requirements](https://github.com/rolling-scopes-school/tasks/blob/master/react/modules/tasks/README.md#repository-requirements) for the full flow.
2. Run and profile in **development mode**; keep the app functional after optimizing.
3. **No React Compiler / automatic memoization** — the goal is learning manual optimization.
4. Keep both a `PERFORMANCE.md` (the report) and a `CHANGELOG.md` (decisions).

## Penalties

- Absence of the performance report (`PERFORMANCE.md`): **-100**.
- Using the React Compiler / automatic memoization: **-50**.
- Missing `CHANGELOG.md`: **-90**.
- Commits after the deadline: **-40 points**
- Pull Request doesn't follow guideline (including checkboxes in Score) [PR example](https://rs.school/docs/mentoring/pull-request-review-process#pull-request-requirements-pr): **-10 points**

## FAQ

### Why no Playwright here?

This task is about profiling and memoization, not end-to-end behavior.

### Can I use a virtualization library?

Yes — `react-window`, `react-virtualized`, or your own.

### Dev or production profiling?

Dev mode — the Profiler works out of the box and shows full component names and render reasons. Absolute timings are inflated compared to production, so compare before/after measured under the same conditions.

### Should I memoize everything?

No — only where the profiler shows a real cost; over-memoizing can hurt.
