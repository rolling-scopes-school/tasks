# Mentor Code Review Session Plan: Task 7 Performance - CO₂ Emissions App

The online Code Review session follows a clear format. It helps objectively evaluate the quality of optimizations and the ability to confirm them with measurements, the student's engineering independence, and conscious use of AI tools. It also allows the mentor to confirm that the student remains the owner of their codebase.

> **Task-specific feature:** The student optimizes an existing, unoptimized application ([react-performance](https://github.com/rolling-scopes-school/react-performance)) rather than creating a project from scratch. Playwright is not required for this task; the focus is on profiling and memoization. Every optimization must be confirmed with a measurement in the profiler.

---

### Step 1. Theoretical Knowledge Evaluation

Without understanding how React renders and reconciles component trees, optimization becomes guesswork: adding memoization everywhere makes the code more complicated and can slow down the application. Brief, technically accurate answers supported by the official React and React DevTools documentation demonstrate the student's engineering maturity and ability to distinguish a measured problem from a presumed one.

#### 1.1. Rendering and Reconciliation

1. What triggers a component re-render in React (a state change, parent rendering, context change)? Why is changing props by itself not a render trigger?
2. How does the render phase differ from the commit phase? What do the render duration and commit duration metrics in the profiler mean?
3. How does the reconciliation algorithm work? What happens when an element type or its position in the tree changes?
4. Why does a component "re-render" not always mean that the DOM changes, and when do redundant renders become a real problem?

#### 1.2. Memoization: useMemo, useCallback, React.memo

1. What does `useMemo` do, and for which calculations is it justified? How can you determine whether a calculation is actually expensive?
2. What does `useCallback` do, and why is it useful only together with a memoized consumer (`React.memo` or an effect dependency)?
3. How does `React.memo` work and shallow prop comparison? Which props break memoization (new objects, arrays, functions, `children`)?
4. When is memoization harmful (comparison cost, memory usage, code complexity, dependency-array errors)?
5. What alternatives to memoization exist (move state down, lift content through `children`, split components)?
6. What is the React Compiler, and why is its use prohibited in this task?

#### 1.3. Keys and Lists

1. Why does React need keys (`key`) in lists? Why can using an array index or `Math.random()` as a key cause performance problems and state errors?
2. How do incorrect keys affect reconciliation during list sorting and filtering?
3. How can changing `key` force a component to be recreated and reset its state?

#### 1.4. Virtualization and Loading

1. What is list virtualization (windowing), and what problem does it solve? Which metrics improve (DOM-node count, commit time, memory)?
2. How do `react-window` and `react-virtualized` differ? What trade-offs does a custom virtualization implementation involve?
3. Which limitations does virtualization impose (fixed, variable, or content-dependent item height, page search with Ctrl+F, accessibility)?
4. What is code splitting and lazy loading (`React.lazy` + `Suspense`)? Which metrics do they affect compared with memoization?

#### 1.5. Profiling Tools

1. How do you record a session in React DevTools Profiler, and how do you read the Flamegraph and Ranked chart? What do gray and colored blocks mean?
2. How do you enable "Record why each component rendered," and how does it help find causes of redundant renders?
3. What is the `<Profiler>` component used for, and how can the `onRender` callback support programmatic measurement?
4. How does the react-scan tool work, and how does it complement React DevTools Profiler?
5. Why is profiling performed in development mode for this task, and how do development results differ from production builds?
6. How do you ensure reproducible measurements (identical interactions, multiple runs, disabled extensions, CPU throttling, and consistent `StrictMode` state before and after optimizations)? How does `StrictMode` affect renders in development mode?

---

### Step 2. Preliminary Mentor Review of the Report, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **PR review:** The mentor checks the Pull Request structure in the repository (work in a separate `performance` branch, commits, absence of conflicts, and no unrelated changes that break functionality). Ideally, each optimization should be submitted as a separate commit.
- **`PERFORMANCE.md` report review:** Verify that it contains baseline measurements for four interactions (sorting, search, changing the year, and toggling columns) with commit / render duration and flame-chart screenshots, final measurements for the same interactions, and a summary table with the calculated **percentage improvement** for each metric. Check whether percentages were calculated correctly.
- **`CHANGELOG.md` documentation review:** Verify that it records the optimization timeline according to the "one change — repeated profiling" principle, justifies every use of `useMemo`, `useCallback`, and `React.memo` with profiler data, explains the virtualization approach (library or custom implementation), and describes the measurement methodology. Also check for a brief description of AI-assistant usage that does not disclose sensitive data.
- **Configuration review:** Verify that `babel-plugin-react-compiler` and other automatic memoization tools are absent from `package.json` and `vite.config`.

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

- [ ] **PR and branch:** The work is completed in a separate `performance` branch based on the provided starter repository. The Pull Request is correctly formatted, and the application remains fully functional after optimization (sorting, search, changing year, and toggling columns).
- [ ] **Performance report (`PERFORMANCE.md`):** The report includes baseline and final measurements, screenshots, and a summary table with calculated percentage improvements. _(Penalty: -100 points if `PERFORMANCE.md` is missing)_.
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records every architectural decision and explains each optimization with profiler data, plus briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **Automatic memoization ban:** React Compiler and similar automatic memoization tools are absent. _(Penalty: -50 points if used)_.
- [ ] **Justified memoization:** `useMemo`, `useCallback`, and `React.memo` are used only where the profiler revealed a real cost, rather than everywhere. Dependency arrays are correct, and memoization is not broken by new objects / functions passed in props.
- [ ] **List keys:** Every list and table uses stable, unique keys (no array indexes or random values).
- [ ] **Virtualization:** The country-card list is virtualized (`react-window`, `react-virtualized`, or a custom implementation). The DOM-node count is substantially reduced, scrolling works correctly, and card height is recalculated when columns are toggled.
- [ ] **Measurement reliability:** Measurements are performed in development mode for the same interactions before and after optimization, percentages are calculated correctly, and all conclusions are supported by screenshots.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the optimized application in development mode (`pnpm dev`) and demonstrates that all functionality remains intact: country sorting, search, changing the year, opening the column-selection modal, and toggling columns.
- **Live profiling:** The student records one of the four interactions (selected by the mentor) in React DevTools Profiler, explains the Flamegraph / Ranked chart, and demonstrates which components no longer re-render and why ("Why did this render?").
- **Render visualization:** The student enables react-scan (`enabled: true` in `src/main.tsx`) or render highlighting in React DevTools and demonstrates the difference in render count.
- **Edge cases:** Fast input in the search field, sorting with an active filter, fast scrolling in the virtualized list (no blank areas or jumps), toggling columns while the list is scrolled, and checking in the Elements panel that only the visible portion of the cards exists in the DOM.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "CO₂ Emissions App" Project (10 Deep-Dive Project Questions)

The goal is to evaluate the student's understanding of the applied optimizations and ability to support each one with measurements.

- **Joint review:** Analyze the diff between the starter repository and final version, memoization locations, keys, virtualization implementation, `PERFORMANCE.md`, and `CHANGELOG.md`.

The following 10 deep-dive questions are included in Step 4.

1. **Baseline analysis and bottleneck identification:**

   Which bottlenecks did you find during initial profiling? Which components occupied the most time in the Ranked chart, and what render causes did the profiler report? How are these findings documented in `PERFORMANCE.md`?

2. **Measurement methodology:**

   Describe the methodology: how did you ensure reproducibility (identical actions, number of runs, CPU throttling, disabled extensions, `StrictMode` state)? Which metrics did you consider the main evidence of improvement, and why?

3. **Applying useMemo:**

   Show your `useMemo` usages in the IDE (filtering and sorting the country list, available-year list, and per-country year data map). What improvement did the profiler show after each change? Are dependency arrays correct, and is the value recalculated more often than necessary? Which calculations did you move out of the sort comparator or render rather than memoizing them?

4. **Applying useCallback:**

   Show your `useCallback` usages in the IDE. Which handlers are wrapped, and which memoized consumers receive them? Are there places where `useCallback` has no effect because the consumer is not memoized? How were dependencies on state handled (functional `setState` updates)?

5. **Applying React.memo:**

   Show your `React.memo` usages in the IDE. Which components are wrapped, and why those components? How did you verify that props are stable (no new objects, arrays, or inline functions)? Was a custom comparison function used, and why?

6. **Keys in lists and tables:**

   Show the key assignments in `CountryList` and `DataTable` in the IDE. What key problems existed in the starter code? Which stable identifiers are now used, and why is `iso_code` unsuitable, for example? How did incorrect keys affect behavior during sorting and filtering?

7. **Virtualization:**

   Show your virtualization implementation in the IDE. Explain the chosen approach (`react-window`, `react-virtualized`, or a custom implementation). How is card height handled when it depends on the number of selected columns (fixed height, measurement, recalculation when columns change), as well as overscan, scrolling, and accessibility? By how much was the DOM-node count reduced?

8. **Optimizations without memoization:**

   Did you apply structural optimizations (moving state closer to its use, splitting components, passing content through `children`, splitting context)? Why are these approaches better than memoization in some cases?

9. **Result comparison and improvement calculation:**

   Explain the summary table in `PERFORMANCE.md`: how was the percentage improvement calculated for each metric? Which optimizations had the largest effect? Were any changes ineffective, and what was done with them (reverted or retained)?

10. **Engineering independence and AI coaching:**

    Compare the AI assistant's initial recommendations with the final code. Did the AI suggest "memoizing everything" or enabling React Compiler, and how did you respond? Did you follow the "one change — repeated profiling" principle? Which AI recommendations did you reject based on measurements?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their own codebase, speed in finding files, debugging skills, and profiling skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **Find and Fix Broken Memoization (Debugging):**

   The mentor adds an inline object or inline function to one of the memoized component props (for example, `style={{ ... }}` or `onClick={() => ...}`). The student must use the profiler to identify the cause of the returned redundant renders and fix it.

2. **Deferred Search (Concurrent Rendering):**

   Add `useDeferredValue` (or debounce) to search and show in the profiler how behavior changes during fast text input.

3. **Lazy-Load the Modal (Code Splitting):**

   Convert the column-selection modal to lazy loading with `React.lazy` + `Suspense`, including a fallback, and show in the Network tab that a separate chunk loads when it is opened for the first time.

4. **Programmatic Measurement with Profiler (Measurement):**

   Wrap the country list (`CountryList`) in a `<Profiler>` component and log `actualDuration` and `baseDuration` to the console for each commit during sorting. Explain the difference between these values.

5. **New Memoized Derived Metric (useMemo):**

   Add an aggregate metric above the country list (for example, total CO₂ emissions across filtered countries for the selected year) using `useMemo`, and demonstrate in the profiler that the calculation does not repeat for actions that do not change its inputs (for example, toggling columns).
