# General requirements for all the tasks

Those requirements are applied to all the tasks, if not provided in the task explicitly

> **Pilot notice.** This course is running in this AI-era format for the **first time**. Tasks,
> templates and AI harnesses are new and may still contain rough edges. Please leave feedback and
> report any issue you hit for **each task** (confusing wording, broken links, template bugs, AI
> assistant quirks, etc.) via this form: **<https://forms.gle/KSnW2ST7XPtAS2PE6>**. Your reports
> directly shape fixes for the next cohort.

## Questions

You should be using Discord as the main mean of the communication.
We will try to collect your questions regarding each of the tasks using special form, which will be provided via the Discord with the 1st Module start. Questions will be collected in respective section of the spreadsheet, which also will be provided via the Discord with the 1st Module start.
Please, check answers carefully before posting the question, may be your question has been answered already.

## Repository requirements

Tasks 1–8 (`task-1-functional-components.md` … `task-8-nextjs-ssr-ssg.md`) are built on top of a single
shared starter template: **[rs-react-setup](https://github.com/rolling-scopes-school/rs-react-setup)**.
Each task lives in its own branch of that template, pre-configured with:

- **Project setup:** Vite + React + TypeScript + Oxlint + Oxfmt + Husky + Vitest/RTL, Playwright where applicable.
- **AI assistants:** Claude Code, Codex, Cursor, Copilot, … already wired to **coach** you through the
  task rather than write it for you.

Read the task's own `docs/TASK.md` and `docs/README.md` inside the branch — they point you to the exact
theory to read for each decision.

- **Create your repository from the template once**, at the start of the course:
  1. Open **[rs-react-setup](https://github.com/rolling-scopes-school/rs-react-setup)**.
  2. Click **Use this template → Create a new repository**.
  3. **Important:** tick **Include all branches** — this is the only way to get every task's branch into
     your own repository:
     - `functional-components` — Task 1
     - `routing` — Task 2
     - `state-management` — Task 3
     - `queries` — Task 4
     - `advanced-hooks` — Task 5
     - `forms` — Task 6
     - `performance` — Task 7
     - `nextjs-ssr-ssg` — Task 8
  4. Make the repository **private** under your personal account.
- **Per task:** switch to the branch for the current task, create **your own working branch from it**
  named `<task-branch>_{your-github-account}` (e.g. `routing_johndoe`), and do the work there. Do not
  create your working branch from `main` — `main` is a task-less template and does not contain the
  task's starter code.
- The commit history should reflect the process of creating the app. Refer to [Commit requirements](https://rs.school/docs/git-convention#commit-requirements) for details.
- Once development is complete, open a Pull Request from **your working branch into the task's branch** (e.g. `routing`), **not** into `main` and **not** into another task's branch — the task branches have no shared git history with `main` or with each other, so a PR targeting `main` cannot be opened. Refer to [Pull Request requirements](https://rs.school/docs/mentoring/pull-request-review-process#pull-request-requirements-pr) for details.
- After completing the module, private repository should be made **public** for the duration of the cross-check (please check the schedule). When the cross-check is finished, repository should be made private again.
- For all tasks **except Task 7 (Performance)**, deploy the app (e.g. GitHub Pages, Netlify, Vercel) and add the live link to the PR description — see the task's own Technical Requirements. Task 7 has no deployable app (it's a profiling exercise on a provided starter), so this step is skipped there.

**Do not merge the Pull Request from your working branch into the task's branch, and do not merge task branches into `main`.**

## Cross-check process

General cross-check rules (how reviewers are assigned, scoring, deadlines) are described in the
[cross-check flow](https://rs.school/docs/cross-check-flow) docs.

For all tasks submit a link to your Pull Request for cross-check — no need to clone the repository (**except Task 7 (Performance)**, which has no deployable app and must be cloned and run locally).
The reviewer will:

1. Open the deployed app via the link in the PR description and check that the required functionality
   actually works.
2. Review the code structure and the diff in the Pull Request itself.
3. Check the CI run attached to the PR (the `pull_request` workflow / `check` job): linting and formatting
   must be clean (no errors or warnings), all tests must pass, and the coverage report must meet the
   thresholds. Where the task includes end-to-end tests (Playwright, tasks 2 onward except Performance),
   the `e2e` job must be green too.
4. Follow the **Pull Request template** when filling in the review — it already has checkboxes for the
   cross-check criteria and the penalties; go through them one by one.
5. Review the code, paying extra attention to **`CHANGELOG.md`** — it's the main record of whether the
   student actually drove the decisions and understands the result. Pay attention at the following "code
   smells":

- props drilling;
- large, complex components aka "god" components;
- direct DOM manipulation, methods like `appendChild`, `setAttribute`, `innerHTML`, and other - anything that makes React to lose track of the DOM changes. Argument of `createRoot` is an exception;

When reviewing the code try pay attention at the following principles:

- Write code as simply as possible: KISS
- Avoid unnecessary repetition: DRY
- Delete what is not needed: YAGNI

We also need to mention the [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single-responsibility_principle) and other [SOLID](https://en.wikipedia.org/wiki/SOLID) principles
Please, check [this article](https://dmitripavlutin.com/7-architectural-attributes-of-a-reliable-react-component/) for reference
Last, but not least - check the presence of the comments. Ideally there shouldn't be any comments at all. Sometimes people just comment code which is not needed. So why not to remove it entirely? In case you will need to restore this code, you can always refer to the git history. And more - [comments are lies](https://blog.devgenius.io/code-should-be-the-one-version-of-the-truth-dont-add-comments-b0bcd8631a9a)

If the work raises doubts, or you simply want to double-check something, any task's repository can
additionally be cloned and run locally. **Task 7 (Performance)** has no deployed app (it's a profiling
exercise on a provided starter), so for that task cloning and running locally is **mandatory**, and the
process stays as before: clone the repository, install dependencies, and run lint, format, test and build
locally.

## Mentor's review process

AI assistants in this course are configured to **coach, not author**: an assistant may explain concepts,
suggest a plan, help weigh a decision, or restyle existing code — but the student must write the
implementation themselves. The mentor's review exists precisely to verify what the student actually built
and understood, not to re-review the code line by line (with agentic AI assistance in the loop, a classic
code review is no longer the meaningful check here).

A mentor check must be submitted to the Mentor's review block in the Dashboard section of the RS App
before the deadline. The process is:

1. **Weekly live session with the mentor.** Once a week, the student has a live conversation with their
   mentor (not a written code review) covering:
   - what the student learned this week, in theory and in practice;
   - whether the student can explain and defend the decisions behind their own code;
   - whether the student remains the actual author of the work being defended.
2. **Theory questions.** The mentor asks from a prepared set of questions on the week's required theory.
3. **Task questions.** The mentor asks from a prepared set of questions about the student's own
   implementation of the practical task.
4. **A small live exercise.** The mentor gives a short, simple change to implement on top of the student's
   already-working project, on the spot, to confirm the student can independently extend their own code.

Check the per-task Code Review Session guide in [`mentors-review-sessions`](mentors-review-sessions) for
the concrete question sets and exercises per task.
