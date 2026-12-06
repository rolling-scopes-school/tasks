# Mentor Code Review Session Plan: Task 6 Forms - Form Playground

The online Code Review session follows a clear format. It helps objectively evaluate code quality and the student's engineering independence and conscious use of AI tools, while confirming that the student remains the owner of their codebase.

---

### Step 1. Theoretical Knowledge Evaluation

Forms are a primary channel for user input and one of the most common sources of validation, accessibility, and performance issues. The student should understand how controlled forms differ from uncontrolled ones, how validation schemas work, and how React Hook Form works. Brief, technically accurate answers supported by the official React, React Hook Form, Zod / Yup, and WAI-ARIA documentation demonstrate the student's engineering maturity and readiness to justify architectural decisions within a team.

#### 1.1. React Form Fundamentals

1. How do controlled and uncontrolled form elements differ? What are the advantages and disadvantages of each approach in terms of performance and usability?
2. How can values from an uncontrolled form be read on submission: through `FormData` (`new FormData(event.currentTarget)`, `Object.fromEntries`) or through refs? What are the limitations of each approach (checkboxes, files, and numeric fields)?
3. What are `defaultValue` / `defaultChecked` used for, and why should `value` and `defaultValue` not be passed simultaneously?
4. Why should `event.preventDefault()` be called in an `onSubmit` handler in an SPA, and how can a form be reset after a successful submission?
5. How should `label` be associated with an input (`htmlFor` + `id`), and why is this important for accessibility and testing?

#### 1.2. React 19 and Forms

1. How does the `action` prop on a React 19 `<form>` work, and how does it differ from the traditional `onSubmit`?
2. What is the `useActionState` hook used for, and which arguments does an action function receive (`previousState`, `formData`)?
3. How does `useFormStatus` expose submission state (`pending`) in a child button component, and why must it be called inside `<form>`? Why does it not reflect submissions handled through a regular `onSubmit`, such as `handleSubmit` from React Hook Form?

#### 1.3. React Hook Form

1. Why is React Hook Form built around uncontrolled fields by default, and how does this affect the number of re-renders?
2. How do `register`, `handleSubmit`, and `formState` (`errors`, `isValid`, `isSubmitting`, `isDirty`) work? Why is `formState` implemented as a Proxy, and why should only the fields being used be subscribed to?
3. What are the validation modes `mode` (`onSubmit`, `onChange`, `onBlur`, `onTouched`, `all`) and `reValidateMode` used for?
4. When is `Controller` / `useController` needed instead of `register` (for example, for a custom combobox)?
5. How can an external validation schema be connected through a `resolver` (`zodResolver` / `yupResolver`), and how are form types derived from the schema?
6. What are `watch`, `reset`, `setValue`, and `trigger` used for?

#### 1.4. Schema-Based Validation (Zod / Yup)

1. What are the advantages of a declarative validation schema over manual checks in handlers? Why is it convenient to use one schema for both forms?
2. How do Zod and Yup differ (type inference through `z.infer` / `InferType`, synchronous and asynchronous validation, bundle size)?
3. How can cross-field validation be implemented (password matching) through `refine` / `superRefine` in Zod or `oneOf([ref('password')])` / `test` in Yup, and how can the error be attached to a specific field (`path`)?
4. How can input data be transformed (age string to number, `FileList` to `File`) during validation (`z.coerce`, `transform`, `preprocess`)?
5. How can a file be validated by type and size in a schema, and why are `File` / `FileList` used in the browser for this purpose?

#### 1.5. File Upload and Form Accessibility

1. How does `<input type="file">` work, what is the `accept` attribute used for, and why does it not replace file-type validation?
2. How can a file be converted to base64 with `FileReader.readAsDataURL`, and why is this an asynchronous operation? What are the limits of storing base64 in a store or `localStorage`?
3. How can error messages be made accessible to screen readers (`aria-invalid`, `aria-describedby`, `role="alert"` / `aria-live`)?
4. How can forms be tested with `userEvent.type`, `userEvent.upload` in RTL and `setInputFiles` in Playwright?

---

### Step 2. Preliminary Mentor Review of Deployment, PR Structure, and Penalty Criteria (may be conducted before the meeting or in parallel with Steps 3–5 while the student demonstrates the application, answers questions, and performs live coding)

- **Deployment and PR review:** The mentor opens the deployed live version of the application and reviews the Pull Request structure in the repository (work in a separate branch, commits, and absence of conflicts).
- **Form review:** The mentor fills out both forms with invalid and valid data and checks error output, password-strength indication, image upload, and highlighting of the new card.
- **Documentation review:** Check `CHANGELOG.md` for a chronological record of development decisions and architectural branches: validation-library choice (Zod or Yup), state-library choice (Redux Toolkit or Zustand), uncontrolled-form strategy (`FormData` or refs), reuse or recreation of the Task 5 modal and autocomplete, and the scope and structure of E2E tests. Also check for a brief description of AI-assistant usage that does not disclose sensitive data.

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
- [ ] **AI documentation (`CHANGELOG.md`):** The journal records architectural decisions (validation library, state library, uncontrolled-form strategy, reuse of the modal and autocomplete, and E2E strategy) and briefly describes AI usage without disclosing sensitive data. _(Penalty: -90 points if `CHANGELOG.md` is missing)_.
- [ ] **UI library ban:** MUI, Ant Design, Radix, Headless UI, and similar libraries are not used. The code is written from scratch (Tailwind and icon libraries are allowed). _(Penalty: -100 points if they are used)_.
- [ ] **Schema-based validation:** Validation for both forms is performed with one Zod or Yup schema rather than manual checks. _(Penalty: -25 points if validation is implemented without Zod / Yup)_. If Zod / Yup is used but the forms are validated with different schemas, no penalty is applied, but this is considered during Step 4 evaluation (question 4.4).
- [ ] **DOM manipulation ban:** Direct DOM manipulation inside components (`document.getElementById`, `querySelector`, and so on) is prohibited. Allowed exceptions: reading uncontrolled form values through refs or `FormData`, managing focus through refs, rendering through a portal, subscribing to `document` / `window` events inside effects with proper cleanup (for example, closing a modal on an outside click), and temporarily changing `document.body` styles to lock scrolling and restoring them when the modal closes. _(Penalty: -50 points for each occurrence)_.
- [ ] **TypeScript is required:** The project is implemented using TypeScript. _(Penalty: -95 points if TypeScript is missing)_.
- [ ] **TypeScript strictness:** The `any` type and ignoring directives such as `@ts-ignore` are prohibited. _(Penalty: -20 points for each `any` or `@ts-ignore`)_.
- [ ] **Test coverage metrics (Vitest + RTL):** Statement coverage ≥ 80%; branch, function, and line coverage ≥ 50%. _(Penalties: statements < 80% (≥ 70%): -10; statements < 70% (≥ 50%): -30; every metric < 50%: -50)_.
- [ ] **E2E tests (Playwright):** Specs in the `e2e/` folder cover filling and submitting each form, displaying validation errors, uploading an image, and showing and highlighting a new card. Tests run against the built application (`pnpm build && pnpm preview`) and pass in headless mode. _(Penalty: -30 points if E2E tests are missing)_.
- [ ] **Quality tooling:** Oxlint, Oxfmt, and Husky are configured for automated pre-commit checks.
- [ ] **Two form strategies:** The uncontrolled form is implemented **without** React Hook Form, its field values are not stored in React state (derived data such as password-strength level may be stored), and it is validated only on submission. The React Hook Form-based form uses live validation and has its submit button disabled while the form is invalid. Both forms open in an accessible modal dialog (portal, focus trap, Escape, outside click, and focus restoration), while submission history and the country list are stored in the store.

---

### Step 3. Student Application Demonstration (Screen Sharing)

- **Functional requirements:** The student starts the application in development mode and demonstrates opening each form in a modal dialog, filling in all fields (name, age, email, gender, terms consent, password and confirmation, country through autocomplete, and image), submitting successfully, closing the modal, resetting the form, and displaying a highlighted card on the main page.
- **Difference in validation strategies:** Demonstrate that the uncontrolled form shows errors only after submission, while the React Hook Form-based form validates immediately during input and keeps the submit button disabled.
- **Edge cases:** Name starting with a lowercase letter, negative or nonnumeric age, invalid email, mismatched passwords, weak password (strength indicator), country outside the list, unsupported or oversized image file, and submitting multiple forms consecutively (card history and highlighting only the latest card).
- **Run E2E tests:** The student runs the Playwright tests (in headless mode or UI mode) and demonstrates that they pass.

---

### Step 4. IDE Source Code Review and In-Depth Discussion of the "Form Playground" Project (10 Deep-Dive Project Questions)

The goal is to evaluate how well the student understands the architectural decisions made in the "Form Playground" project and can justify their choices.

- **Joint review:** Analyze the two form implementations, shared validation schema, utilities (password strength and base64 conversion), modal dialog, store, TypeScript strictness, linter configuration, and unit and E2E tests.

The following 10 deep-dive questions are included in the Step 4 evaluation.

1. **Validation and state library choices:**

   Explain the choice between Zod and Yup and between Redux Toolkit and Zustand. Which trade-offs did you consider, and how are these decisions recorded in `CHANGELOG.md`?

2. **Uncontrolled form:**

   Explain the uncontrolled form implementation. How are values read (`FormData` or refs), and why was this approach selected? How are checkboxes, radio buttons, numeric fields, and files handled? How are validation errors shown only after submission and reset on a repeated attempt?

3. **React Hook Form-based form:**

   Show the `useForm` configuration: validation mode and resolver, default values. How is the submit button disabled for an invalid form? How is the custom autocomplete connected in RHF (`register` or `Controller`)?

4. **Shared validation schema:**

   Explain the schema: checking that the name starts with a capital letter, that age is a non-negative number, email structure **without custom regular expressions** (`z.string().email()` / `.email()` built-ins are allowed), matching passwords, image type and size, and country membership in the list. How is one schema applied to both forms if the uncontrolled form provides strings from `FormData`?

5. **Password-strength indicator:**

   How is password strength calculated (digits, uppercase and lowercase letters, special characters, and length)? Is the logic extracted into a pure utility and tested? How does the indicator work in the uncontrolled form without React state for the field values?

6. **Image upload and base64:**

   Explain the file-to-base64 utility (`FileReader`): how are read errors and asynchrony handled? At what stage does conversion happen (before or after validation), and why? What are the risks of storing base64 in a store or `localStorage`?

7. **Modal and autocomplete reuse or recreation:**

   Did you reuse the modal and combobox from Task 5 or create them again? Justify the choice. How are the focus trap, closing with Escape and outside clicks, focus restoration, and autocomplete's connection to the country list in the store implemented?

8. **Store and submission display:**

   How are the slices / store for submission history and the country list structured? How is the newest card identified, and how is its temporary highlight implemented (timer, cleanup on unmount, and resubmission before the highlight ends)?

9. **Form accessibility and typing:**

   How are `label` elements associated with fields (`htmlFor` + `id`), and how are errors linked to fields (`aria-invalid`, `aria-describedby`)? How is the form data type derived from the schema (`z.infer` / `InferType`) and used in RHF and the store? Are `any`, `@ts-ignore`, or unsafe casts used with `FormData`?

10. **Testing strategy, AI coaching, and quality tooling:**

    How are rendering, validation, and submission for both forms, the modal, the store, and utilities tested in Vitest + RTL (`userEvent.upload` for files)? Which scenarios are covered by Playwright (`setInputFiles`)? Has the statement coverage threshold of ≥80% been reached? Which decisions did you make independently, rejecting AI suggestions? How are Husky pre-commit hooks configured with Oxlint and Oxfmt?

---

### Step 5. Live Coding (Practical Code Modification)

The goal is to evaluate the student's understanding of their own codebase, speed in finding files, and debugging skills.

#### Live-Coding Practical Tasks (the student completes 1 task: either 1 from the list below or an equivalent-complexity task assigned by the mentor)

1. **New field in both forms (Schema + Forms):**

   Add a new field to the schema and both forms (for example, "Phone" or "Date of birth", with a check that the user is at least 18 years old), display it on the card, and verify that validation errors appear in both forms.

2. **Change a validation rule (Schema Refinement):**

   Change the password rule by adding a minimum length of 8 characters and prohibiting the password from matching the username, with the error attached to the password field through `path`.

3. **Delete a card (Store Action):**

   Add a "Delete" button to a submission card that removes the entry from store history (and from `localStorage` if persistence is used).

4. **Image preview (File Handling):**

   Add a preview of the selected image to both forms before submission, with proper resource cleanup (`URL.revokeObjectURL` or reuse of base64).

5. **Write a test (Testing):**

   Write one new test: either a Vitest + RTL unit test verifying that the uncontrolled form shows the "Passwords do not match" error only after submission, or a Playwright E2E test verifying that uploading a file of an unsupported type through `setInputFiles` produces an error message.
