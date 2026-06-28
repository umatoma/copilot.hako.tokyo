---
on:
  workflow_dispatch:

permissions:
  contents: read
  issues: read
  pull-requests: read

network: defaults

safe-outputs:
  create-issue:
    max: 1
    title-prefix: "[team-status] "
    labels: [report, daily-status]

---

Create an upbeat daily status report for the team as a GitHub issue.

Begin the issue body with the greeting `こんにちは`.

- Recent repository activity (issues, PRs, discussions, releases, code changes)
- Progress tracking, highlights, and blockers
- Practical recommendations for maintainers
- Actionable next steps for the next 24 hours

Keep the issue concise and skimmable, with clear section headings and bullet points.
