# Research: Personal Website

Checked 2026-12-23 against GitHub's documentation, `pages.github.com/versions.json`, RubyGems, and npm.
No open clarifications remain.

## R1. Site generator and publishing

- **Decision**: GitHub Pages' built-in Jekyll, using "Deploy from a branch" with `main` and `/docs`.
- **Rationale**: Pages turns Markdown into pages after each push. There is no workflow to maintain and
  nothing the owner must install to publish. GitHub recommends branch publishing when no control over
  the build is needed. Its Jekyll page also recommends Actions for automation, which this site does
  not need.
- **Alternatives considered**:
  - Eleventy, Astro, or Hugo with GitHub Actions: more modern, but adds a workflow plus dependencies
    to update.
  - Plain HTML with no generator: does not support Markdown posts, and repeats the header on each page.
  - Rendering Markdown in the browser: content would need JavaScript, violating Principle I.
- **Trade-off**: Pages runs Jekyll 3.10.0, not 4.x. This site needs no 4.x feature. The content is
  ordinary Markdown, so it can move to another generator later.

## R2. Source folder

- **Decision**: Keep the site in `docs/`. Pages allows only the root or `/docs`.
- **Rationale**: Pages enables `jekyll-optional-front-matter`, which can turn any Markdown file into a
  page. Publishing from the root could put `specs/` on the live site. With `docs/`, only site files are
  published.
- **Alternatives considered**: Root with an `exclude` list, which leaks any file someone forgets to list.

## R3. Pages and navigation

- **Decision**: Separate pages at `/` and `/about/`, plus one page per post. Home lists the posts, and
  About includes Contact, so there is no Blog or Contact page, at the owner's request. `/blog/` was
  public before this change, so a small page there sends visitors to Home.
- **Rationale**: The current page can be marked in HTML without scroll-tracking JavaScript (FR-003),
  and each page gets its own title and description (FR-011).
- **Alternatives considered**: One long page like sample A. Marking the current part would need
  JavaScript. The sample's visual style is kept; its sections become pages.
- **Phone navigation**: Links wrap and are always visible, so no menu button is needed.

## R4. Light and night mode

- **Decision**: CSS `light-dark()` colors controlled by `color-scheme`, plus one small inline script in
  `<head>` and a native `<button>`.
- **Rationale**: CSS alone follows the device setting, so it works without JavaScript. The script applies
  a saved choice before the page is drawn, preventing a flash. Colors are defined once.
- **Alternatives considered**: Duplicate palettes in a media query (more code to keep in sync); a theme
  library (unnecessary dependency).
- **Limit**: Browsers older than mid-2024 may ignore these colors and show browser defaults. Content
  stays readable.

## R5. Typeface

- **Decision**: Self-host one Latin variable WOFF2 file of Instrument Sans, the font in sample A, with
  its Open Font License and a system-font fallback.
- **Rationale**: Keeps the approved look without sending visitor requests to a font service, which
  Principle V would require a specification to approve.
- **Alternatives considered**: Google Fonts link (third-party request); system fonts only (simplest,
  but look different on each device).

## R6. Colors

Contrast against each background; WCAG AA requires 4.5:1 for body text.

| Use | Light | Ratio | Night | Ratio |
|---|---|---|---|---|
| Background | `#ffffff` | - | `#12151c` | - |
| Text | `#14171f` | 17.9 | `#e8ebf2` | 15.3 |
| Muted text | `#5b6270` | 6.1 | `#a9b1c0` | 8.5 |
| Accent | `#1f4fd8` | 6.6 | `#8fb0ff` | 8.5 |

Filled buttons use the page background color for their text, which gives the accent ratio.

## R7. Post addresses, dates, and drafts

- **Decision**: Posts live in `_posts/YYYY-MM-DD-slug.md` and publish at `/blog/slug/`. Set `future: true`.
- **Rationale**: Leaving the date out of the address means a date correction does not break links. Pages
  builds in UTC, so without `future: true` a post dated "today" could be hidden in time zones ahead of UTC.
- **Consequence**: Every file in `_posts/` is public once pushed. Scheduled posts are not supported.
- **Drafts**: `docs/_drafts/` is ignored by git. The repository is public on GitHub Free, so a committed
  draft would be readable there even if absent from the site. Drafts therefore have no GitHub backup.

## R8. Local preview

- **Decision**: Optional for publishing, required for the release checks. Use the Homebrew Ruby
  3.2.2 already on the owner's computer with `github-pages` 232.
- **Rationale**: The gem matches the live Pages build. Pages uses Ruby 3.3.4, but 3.2.2 builds this site
  correctly, so nothing new needs installing. macOS's Ruby 2.6 is too old for
  the pinned dependencies. Gem 233 exists, but Pages does not report using it yet.
- **Alternatives considered**: Installing Ruby 3.3 (not needed); the newest Ruby (untested with
  Jekyll 3.10); plain Jekyll 4 (differs from the live build); Docker (not installed).

## R9. Release checks

- **Decision**: Run pinned tools through `npx`, without a `package.json`: `linkinator@6.1.4` for links,
  `pa11y-ci@4.1.1` for accessibility in both modes, and `lighthouse@12.8.2` for performance.
- **Rationale**: They cover the constitution's gates without adding site dependencies. These older
  releases suit the installed Node 22.6; the newest `pa11y-ci` and Lighthouse need a newer Node, and
  `linkinator` 8.1.0 crashed on 22.6 when tested.
- **Alternatives considered**: A Playwright test suite, which is too much for one small script. The mode
  control is checked by hand using the quickstart.

## R10. Repository privacy

- **Decision**: Use a public repository and commit with a GitHub `noreply` email address.
- **Rationale**: GitHub Free requires a public repository for Pages. Commit emails are visible in public
  repositories, and Principle V forbids publishing private contact details.
- **Consequence**: Specs, history, and unreleased text in the repository are public too.
