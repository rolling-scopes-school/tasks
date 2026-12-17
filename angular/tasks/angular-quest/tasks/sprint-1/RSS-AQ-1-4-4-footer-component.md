# Task RSS-AQ-1-4-4: Implement Footer (`FooterComponent`) (30 points)

## Description

Implement `FooterComponent` as the application footer shown in the Angular Quest layout. The footer should display the team name, a link to the team GitHub repository or organization, GitHub profiles for all three team members, the current year, and the course name.
The team lead creates the repository and grants access to all team members.

For an example of how this component can be used, see below:

```html
<app-footer
  teamName="Angular Quest Team"
  teamGitHubUrl="https://github.com/your-team/angular-quest"
  [teamMembers]="teamMembers"
  [year]="2026"
  courseName="RS School Angular Course"
  courseUrl="https://rs.school/courses/angular"
/>
```

For an example of the component structure, see below:

<!-- prettier-ignore -->
```html
<footer class="app-footer">
  <p>
    {{ teamName }} ·
    <a [href]="teamGitHubUrl" target="_blank">
      Repository
    </a>
  </p>

  <ul class="team-members">
    @for (member of teamMembers; track member.name) {
      <li>
        <a [href]="member.githubUrl" target="_blank">
          {{ member.name }}
        </a>
      </li>
    }
  </ul>

  <p>{{ year }}</p>
  <p>
    <a [href]="courseUrl" target="_blank">
      {{ courseName }}
    </a>
  </p>
</footer>
```

## Acceptance Criteria

- `FooterComponent` is created under `src/app/shared/components/footer/` (or the equivalent layout components directory).
- The footer is displayed inside `AppLayoutComponent` below the scrollable main content workspace.
- The component exposes typed inputs:
  - `teamName: string` — the team name;
  - `teamGitHubUrl: string` — the team GitHub repository or organization URL;
  - `teamMembers: TeamMember[]` — an array containing exactly three team members;
  - `year: number` — the year displayed in the footer;
  - `courseName: string` — the name of the course;
  - `courseUrl: string` — the URL of the RS School Angular course.

  A team member can be represented with the following type:

  ```ts
  interface TeamMember {
    name: string;
    githubUrl: string;
  }
  ```

  You may implement inputs with the `@Input()` decorator or Angular signal inputs:

  ```ts
  // @Input() style
  @Input() teamName = 'Angular Quest Team';
  @Input() teamGitHubUrl = 'https://github.com/your-team/angular-quest';
  @Input() teamMembers: TeamMember[] = [];
  @Input() year = new Date().getFullYear();
  @Input() courseName = 'RS School Angular Course';
  @Input() courseUrl = 'https://rs.school/courses/angular';

  // Signal input style
  public teamName = input<string>('Angular Quest Team');
  public teamGitHubUrl = input<string>('https://github.com/your-team/angular-quest');
  public teamMembers = input<TeamMember[]>([]);
  public year = input<number>(new Date().getFullYear());
  public courseName = input<string>('RS School Angular Course');
  public courseUrl = input<string>('https://rs.school/courses/angular');
  ```

  When signal inputs are used, call the getters in the template, for example `teamName()`, `teamGitHubUrl()`, `teamMembers()`, `year()`, `courseName()`, and `courseUrl()`.

- The footer displays links to the GitHub profiles of exactly three team members.
- Each team member is shown with a readable name and a valid GitHub profile URL.
- The team repository, team-member profiles, and course link open in a new tab using `target="_blank"`.
- The course name is rendered as a link to `https://rs.school/courses/angular`.
- The footer uses semantic `<footer>` markup and accessible link text.
- Layout styles use SCSS design tokens and adapt without horizontal overflow at `375px`, `768px`, and `1440px+` viewports.
