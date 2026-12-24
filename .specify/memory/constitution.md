# Personal Website Constitution

## Core Principles

### I. Static-First

- The published site MUST consist only of static files that GitHub Pages can serve.
- The site MUST NOT depend on a custom server, server-side rendering at request time, or a
  self-managed database.
- Core content and navigation MUST work with JavaScript disabled.

**Rationale**: GitHub Pages serves static files only, and static pages are cheap to maintain.

### II. Simplicity

- Each feature MUST use the simplest approach that satisfies its specification.
- Every framework, runtime library, or build tool MUST be justified in the feature's plan,
  including the simpler alternative that was rejected.
- Speculative features and abstractions MUST NOT be added.

**Rationale**: One person maintains this site, so every dependency is a lasting personal cost.

### III. Accessible and Responsive

- Pages MUST meet WCAG 2.2 Level AA.
- Pages MUST use semantic HTML, be fully keyboard operable, and give every meaningful image a
  text alternative.
- Pages MUST be usable without horizontal page scrolling at viewport widths from 320px up.

**Rationale**: Visitors arrive on unknown devices with varied needs, and all must be able to read
the site.

### IV. Fast by Default

- Each page MUST score at least 90 in Lighthouse mobile Performance.
- Images MUST be sized and compressed for their display dimensions.
- Any page that cannot meet the threshold MUST have a documented exception in its feature plan.

**Rationale**: A measurable threshold catches gradual slowdowns that go unnoticed in review.

### V. Privacy and Content Integrity

- Secrets, credentials, and private contact details MUST NOT be committed or published.
- Personal details MUST be published only with the owner's explicit approval.
- Biographical facts, projects, and credentials MUST come from the owner; invented content MUST NOT
  be published. Placeholders MUST be clearly marked and removed before release.
- Analytics, trackers, and third-party embeds MUST NOT be added unless a specification approves
  them.

**Rationale**: The site represents a real person, and published information is hard to retract.

## Hosting & Technical Constraints

- The canonical URL MUST be `https://elioxiaolan.github.io`, served from the domain root.
- The site MUST be hosted on GitHub Pages as a user site, from a repository named
  `elioxiaolan.github.io` owned by the `elioxiaolan` GitHub account.
- All pages and assets MUST load over HTTPS, and internal links MUST resolve from the domain root.
- Changing the canonical URL or hosting provider requires a constitution amendment.
- The technology stack is chosen in the feature plan, subject to Principles I and II.

## Development Workflow & Quality Gates

- Each feature MUST follow the Spec Kit sequence: specify, plan, tasks, implement. Typo fixes and
  content-only edits are exempt from this sequence.
- Before release, a change MUST pass all of these gates:
  - Any configured build completes without errors.
  - Internal links and asset references resolve.
  - Affected pages pass an automated accessibility check and a manual keyboard check.
  - Affected pages meet the Lighthouse threshold in Principle IV.
  - Affected pages have been viewed at mobile and desktop widths.
- Production MUST be deployed only from the repository's default branch.
- After deployment, the affected pages MUST be checked at the canonical URL.

## Governance

- **Authority**: This constitution takes precedence over other project practices and documents.
- **Amendments**: Each amendment MUST be made in this file, state its rationale, be approved by the
  site owner, and update the version and amendment date. Changes that invalidate existing work MUST
  include a migration plan.
- **Versioning**: Versions follow semantic versioning. MAJOR covers incompatible removals or
  redefinitions, MINOR covers new or materially expanded guidance, and PATCH covers clarifications.
- **Compliance**: Every feature plan MUST include a constitution check, and compliance MUST be
  reviewed again before release. Violations MUST be fixed or recorded in the plan with a
  justification and the simpler alternative that was rejected.

**Version**: 1.0.0 | **Ratified**: 2026-12-23 | **Last Amended**: 2026-12-23
