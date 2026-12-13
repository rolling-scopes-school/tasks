# Angular Quest Common Layout Requirements

These requirements apply to all tasks focused on layout, shell, and atomic UI component implementation.

- Use semantically appropriate HTML tags (`<header>`, `<aside>`, `<nav>`, `<main>`, `<section>`, `<button>`, `<article>`) for each section. Using only `<div>` elements is grounds for a score reduction.
- Match the dark-theme UI mockups across target breakpoints (`375px`, `768px`, and `1440px` / `1920px`).
- The layout must not break at any viewport width from `375px` and above.
- Resize fluidly between breakpoints without layout breakage, overlapping elements, or clipped text.
- Avoid horizontal page scrollbars and unnecessary internal section scrollbars.
- Style interactive elements according to the SCSS design tokens, including required states (`default`, `hover`, `active`, `focus-visible`, `disabled`).
- All interactive elements must use an appropriate cursor variant (`cursor: pointer`, `not-allowed` when disabled) that clearly indicates interactivity.

> **Note:** If a task describes a state or interactive detail not explicitly shown in the mockups, its exact visual treatment is left to the student's discretion as long as it follows the project's dark-theme design tokens.

## Back

- [Angular Quest Common Requirements](./common-project-requirements.md)
- [Sprint 1: UI Kit & Base Layout](./sprint-1.md)
