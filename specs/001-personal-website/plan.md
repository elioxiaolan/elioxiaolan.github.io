# Implementation Plan: Personal Website

**Branch**: `001-personal-website` | **Date**: 2026-12-23 | **Spec**: [spec.md](./spec.md)

**Input**: "Use the simplest static setup that lets me write blog posts in Markdown and publish to GitHub
Pages"

## Summary

Build a small site with Home and About pages in the Clean Minimal style, with light and
night modes. Write posts in Markdown and let GitHub Pages' built-in Jekyll publish each push to `main`.
Use one stylesheet, one small script, and no theme, custom workflow, or third-party requests. The reasons
are in [research.md](./research.md).

## Technical Context

**Language/Version**: HTML, CSS, browser JavaScript, Markdown, and Liquid templates

**Primary Dependencies**: Jekyll 3.10.0, provided by GitHub Pages. Local preview uses Ruby 3.2 and the
`github-pages` 232 gem

**Storage**: Files in git; the mode choice is kept in the visitor's browser

**Testing**: `linkinator`, `pa11y-ci`, and Lighthouse through `npx`, plus manual checks

**Target Platform**: GitHub Pages; current Chrome, Safari, Firefox, and Edge on phones and desktops

**Project Type**: Static website

**Performance Goals**: Lighthouse mobile Performance of at least 90; main content visible within 2.5 seconds

**Constraints**: Works without JavaScript; WCAG 2.2 AA in both modes; usable at 320px; no third-party
requests; public repository

**Scale/Scope**: Two main pages, a 404 page, and one page per post; one author

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

| Principle or rule | Before research | After design | Evidence |
|---|---|---|---|
| I. Static-First | Pass | Pass | Pages serves generated files; JavaScript only switches modes |
| II. Simplicity | Pass | Pass | One generator, justified below; no theme or browser library |
| III. Accessible and Responsive | Pass | Pass | [Page contract](./contracts/pages.md); checks in both modes |
| IV. Fast by Default | Pass | Pass | One stylesheet, one font file; Lighthouse check |
| V. Privacy and Content Integrity | Pass | Pass | Self-hosted font, `PLACEHOLDER` check, private commit email |
| Hosting | Pass | Pass | User site at the canonical URL, served from the domain root |
| Workflow | Pass | Pass | [Quickstart](./quickstart.md) covers each release gate |

**Dependency justification (Principle II)**: Jekyll is needed to turn Markdown into pages and to share one
layout. Plain HTML was the simpler option, but it cannot meet the Markdown request. The preview gem and the
`npx` tools are used only on the developer's computer and are never sent to visitors.

These results assess the design. The gates must be run against the finished site before release.

## Project Structure

### Documentation (this feature)

```text
specs/001-personal-website/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── content-format.md
│   └── pages.md
├── checklists/
│   └── requirements.md
└── tasks.md                 # Created later by /speckit-tasks
```

### Source Code (repository root)

```text
docs/                        # The only folder that is published
├── _config.yml              # Name, introduction, profiles, build settings
├── Gemfile                  # Local preview only; excluded from the site
├── Gemfile.lock
├── _layouts/
│   ├── default.html         # Head, header, navigation, mode control
│   └── post.html
├── _includes/               # Email, LinkedIn, and GitHub icons
├── _posts/                  # Published posts
├── _drafts/                 # Ignored by git
├── index.html               # Home, with the introduction and post list
├── about.md                 # Experience, Education, and Contact
├── blog.html                # Sends the old /blog/ address to Home
├── 404.html
└── assets/
    ├── css/style.css
    ├── fonts/               # Instrument Sans and its license
    └── images/              # Organization logos and post images

tests/
└── pa11y-ci.json            # Pages checked in light and night mode

.gitignore                   # _site/, vendor/, .bundle/, docs/_drafts/, caches
README.md                    # How to write a post, preview, and publish
```

**Structure Decision**: One static site in `docs/`, so specs and tooling cannot be published by accident.
The mode script is inline in `default.html` because it must run before the page is drawn.

## Complexity Tracking

No constitution violations.
