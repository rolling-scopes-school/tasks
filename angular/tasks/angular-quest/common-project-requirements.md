# Angular Quest Common Requirements

## Technical Requirements

- The application is displayed correctly and functions properly in the latest version of [Google Chrome](https://www.google.com/chrome/).
- The application is built with [Angular](https://angular.dev/) and [TypeScript](https://www.typescriptlang.org/) in strict mode (`strict: true`).
- Using utility CSS frameworks (e.g., `Bootstrap`, `Tailwind`) to bypass custom component styling **is not allowed** unless explicitly specified by a sprint requirement.
- Adding layout blocks as static images/screenshots pasted into the markup **is not allowed**. Use semantic HTML and CSS/SCSS for layout elements (buttons, cards, badges, navigation, sections), and use images/SVGs only for logos, avatars, illustrations, and icons.
- Follow the [Angular Quest Common Layout Requirements](./common-layout-requirements.md) for all layout and UI component tasks.
- The codebase must be clean, readable, and free of `console.log` calls and explicit `any` types.

## Working with the Repository

The project is divided into separate sprints. To ensure that reviewers see only the changes relevant to the current sprint, follow this branch and Pull Request workflow:

1. **First Sprint (`sprint-1`):**
   - Create a base branch `sprint-1` from `main`.
   - For each individual task (or small, logically related group of tasks), create a feature branch from `sprint-1`, make the changes, and create a Pull Request to merge into `sprint-1`.
   - **Merge** task Pull Requests into `sprint-1`.
   - Once all tasks for Sprint 1 are complete, create a Pull Request from `sprint-1` into `main`.
   - **DO NOT merge** this final Pull Request (`sprint-1` → `main`). Submit its link for Cross-Check review in the [RS App](https://app.rs.school/).

2. **Subsequent Sprints (`sprint-N`):**
   - Create the sprint base branch `sprint-N` from `sprint-(N-1)`.
   - Merge task feature branches into `sprint-N`.
   - Open an unmerged Pull Request from `sprint-N` into `sprint-(N-1)` for Cross-Check review in the [RS App](https://app.rs.school/).

## Commit Requirements

- Commits should show your step-by-step personal development history for each task.
- Follow the [RS School Git Commit Convention](https://rs.school/docs/git-convention).

> [!CAUTION]
> **CRITICAL REQUIREMENT:** Implementing an entire sprint in 1–2 bulk commits is strictly forbidden.

## Deployment

The project **must be deployed** and accessible via a public URL using any hosting platform of your choice, for example:

- [GitHub Pages](https://pages.github.com/)
- [Vercel](https://vercel.com/)
- [Netlify](https://www.netlify.com/)
- [Firebase Hosting](https://firebase.google.com/docs/hosting)

Make sure the deployed link opens cleanly in an incognito browser window.

## Responsive Behavior Verification

Verify the application layout across the following target viewports using [Chrome DevTools Device Mode](https://developer.chrome.com/docs/devtools/device-mode):

- **Mobile:** `375px`
- **Tablet:** `768px`
- **Desktop:** `1440px` / `1920px`

Ensure there is no horizontal overflow, overlapping text, or broken layout at any viewport width.
