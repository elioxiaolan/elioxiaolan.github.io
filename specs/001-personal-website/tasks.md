---

description: "Task list for the personal website"
---

# Tasks: Personal Website

**Input**: Design documents from `/specs/001-personal-website/`

**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: The spec does not request test-first development, so there are no test-writing tasks. Each story
ends with a validation task, and Phase 7 runs the release checks the constitution requires.

**Organization**: Tasks are grouped by user story so each story can be built and checked on its own.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependency on an incomplete task)
- **[Story]**: The user story the task belongs to
- **(Owner)**: Needs the site owner's content, decision, or GitHub account

## Path Conventions

Paths are relative to the repository root. Only `docs/` is published. Design documents named without a path,
such as `data-model.md`, are in `specs/001-personal-website/`.

---

## Phase 1: Setup

**Purpose**: Create the project and a local preview that matches GitHub Pages

- [X] T001 Run `git init -b main` in the repository root and create `.gitignore` with the entries listed in plan.md, plus `.DS_Store`
- [X] T002 Create `docs/Gemfile`, pinning `github-pages` to 232 in line with research.md R8
- [X] T003 Using the Homebrew Ruby 3.2 already installed, follow "Set up the local preview" in quickstart.md and generate `docs/Gemfile.lock`

---

## Phase 2: Foundational

**Purpose**: The shared layout and style used by every page

**⚠️ CRITICAL**: Complete this phase before starting any user story

- [X] T004 [P] Create `docs/_config.yml` with `url`, `repository`, `timezone: UTC`, `future: true`, a `/blog/:title/` post permalink, `exclude` entries for the Gemfiles and `vendor`, an empty `nav` list, and `PLACEHOLDER` values that satisfy `Owner Profile.title`, `Owner Profile.intro`, and `Owner Profile.description` in data-model.md
- [X] T005 [P] Add the Latin variable WOFF2 file of Instrument Sans and its Open Font License text to `docs/assets/fonts/`, using a pinned release of `@fontsource-variable/instrument-sans`
- [X] T006 Create `docs/_layouts/default.html` following "Every page" in contracts/pages.md: unique title and description, skip link, landmarks, the owner's name linking home, and navigation built from the `nav` list with `aria-current` set from each page's `section` value
- [X] T007 Create `docs/assets/css/style.css` with the self-hosted font, the research.md R6 colors through `light-dark()` and `color-scheme: light dark`, the Clean Minimal layout from FR-009, wrapping navigation, visible focus, 44px targets, a current-page mark that does not rely on color alone, and safe wrapping for long words, wide images, and code
- [X] T008 [P] Create `docs/404.html` using the default layout, with a "Page not found" heading and a link home

**Checkpoint**: The preview builds, and `/missing/` shows the styled 404 page

---

## Phase 3: User Story 1 - Learn who the owner is (Priority: P1) 🎯 MVP

**Goal**: Visitors understand who the owner is and what they do, then can read the background

**Independent Test**: Someone who does not know the owner can say who they are and what they do after seeing
only Home and About

- [X] T009 [P] [US1] Create `docs/index.html` with the owner's name as the `<h1>`, the introduction from `docs/_config.yml`, and an "About me" button, with no photo or space for one
- [X] T010 [P] [US1] Create `docs/about.md` at `/about/` with an introduction, experience, and education, using `PLACEHOLDER` text that meets `Owner Profile.Background` in data-model.md
- [X] T011 [US1] Add About to the `nav` list in `docs/_config.yml`
- [X] T012 [US1] Add styles for the introduction, buttons, and background sections to `docs/assets/css/style.css`, based on sample A
- [X] T013 [US1] Validate Story 1 in the preview using manual checks 1, 5, and 9 in quickstart.md, for `docs/index.html` and `docs/about.md`

**Checkpoint**: Home and About work alone and can be shown as the first version

**Later change (2026-12-24)**: At the owner's request, About moved onto Home. `docs/index.md` replaces
`docs/index.html` and `docs/about.md`, and the "About me" button was removed.
The About heading, its menu link, and the "Read the blog" button were then removed, and logos were added.
Contact also moved onto Home, replacing `docs/contact.html` and its menu link.
LinkedIn and GitHub then became icons beside the greeting, leaving the email address under Contact.

**Later change (2026-12-28)**: At the owner's request, the blog list became Home (`docs/index.html`), with a
smaller greeting and a sentence on what the site is for. Experience, Education, and Contact moved to
`docs/about.md`, and LinkedIn and GitHub moved under Contact. About replaced Blog in the menu, and
`docs/blog.html` now sends `/blog/` to Home.

---

## Phase 4: User Story 2 - Contact the owner (Priority: P2)

**Goal**: Visitors can reach the owner through approved public profiles

**Independent Test**: From any page, find Contact and confirm that each link opens the right profile

- [X] T014 [US2] Add Contact to `nav`, and a `profiles` list with `PLACEHOLDER` entries that follow `Contact Method.label` and `Contact Method.url` in data-model.md, to `docs/_config.yml`
- [X] T015 [US2] Create `docs/contact.html` at `/contact/`, listing every `profiles` entry as a labeled link and showing no phone number or form
- [X] T016 [US2] Validate Story 2 in the preview using manual checks 2 and 5 in quickstart.md, for `docs/contact.html`; test the final links after T027

**Checkpoint**: Contact works without the blog

---

## Phase 5: User Story 3 - Read the blog (Priority: P3)

**Goal**: The owner publishes Markdown posts, and visitors can browse, read, and share them

**Independent Test**: Add two posts with different dates, then find, open, and link to both

- [X] T017 [P] [US3] Create `docs/_layouts/post.html` on top of the default layout, showing `Blog Post.title`, `Blog Post.Date`, and `Blog Post.Body` as defined in data-model.md, and marking Blog as the current section
- [X] T018 [P] [US3] Create `docs/blog.html` at `/blog/`, listing posts newest first with a linked title, date, and `Blog Post.description` as defined in data-model.md, or only the page heading, with no message, when there are none
- [X] T019 [US3] Add Blog between About and Contact in `nav`, and set default `layout` and `section` values for posts, in `docs/_config.yml`
- [X] T020 [US3] Add a "Read the blog" button to `docs/index.html`
- [X] T021 [US3] Add styles for the post list and for post text, headings, quotes, lists, tables, images, and code to `docs/assets/css/style.css`
- [X] T022 [US3] Validate Story 3 using manual checks 3 and 9 in quickstart.md with two temporary files in `docs/_posts/` that follow contracts/content-format.md and `Blog Post.Slug` in data-model.md; include long code, a wide image, a long title, and a missing image, then delete both files

**Checkpoint**: Posts can be added by creating one file, and an empty blog shows only its heading

---

## Phase 6: User Story 4 - Choose light or night mode (Priority: P4)

**Goal**: Visitors can switch modes, and their choice is remembered

**Independent Test**: Switch modes, change pages, then close and reopen the site; the choice remains

- [X] T023 [US4] Add the "Night mode" button, hidden by default, and the inline `<head>` script to `docs/_layouts/default.html`, implementing every row of "Mode control" in contracts/pages.md and `Mode Preference.localStorage["theme"]` in data-model.md
- [X] T024 [US4] Add the saved-choice color rules and the button's styles, including its pressed state, to `docs/assets/css/style.css`
- [X] T025 [US4] Validate Story 4 using manual checks 4 to 8 in quickstart.md, for `docs/_layouts/default.html`

**Checkpoint**: All four stories work in both modes

---

## Phase 7: Polish and Release

**Purpose**: Add the real content, pass the release checks, and publish

- [X] T026 [P] Create `README.md` with short steps for writing, previewing, and publishing a post, linking to quickstart.md and contracts/content-format.md
- [X] T027 (Owner) Supply and approve the name, introduction, search description, background, exact profile links, and public email address; use them to replace every `PLACEHOLDER` in `docs/_config.yml` and `docs/index.md`
- [X] T028 [P] Create `tests/pa11y-ci.json` using the axe runner at WCAG 2 AA, listing Home, Blog, and 404 twice: once in light mode and once after clicking the mode button
- [X] T029 Run every automated check in quickstart.md, including a temporary post in `docs/_posts/`, fix any failure in `docs/`, then delete the post
- [ ] T030 Repeat all manual checks in quickstart.md except 11 at phone and desktop widths, review WCAG 2.2 AA items that tools cannot detect, and fix any failure in `docs/`
- [ ] T031 (Owner) Run manual check 11 in quickstart.md with five first-time visitors, and revise `docs/index.html` or `docs/about.md` if either target is missed
- [X] T032 (Owner) Follow steps 1 and 2 of "Publish the first time" in quickstart.md: create the public repository and set the private commit email
- [X] T033 Remove the temporary Sync Impact Report comment from `.specify/memory/constitution.md`, and review all files to be committed for private information
- [X] T034 (Owner) Approve the first commit and push to `main`, then turn on Pages for `/docs` and HTTPS using step 3 of "Publish the first time" in quickstart.md
- [X] T035 Repeat the main checks at `https://elioxiaolan.github.io`, confirming that an unknown address shows `docs/404.html` and that no `specs/` file is published
- [ ] T036 (Owner) Publish the first real post in `docs/_posts/` and confirm that it takes under 10 minutes (SC-006); do this whenever a post is ready, as it does not block release

---

## Dependencies & Execution Order

### Phase Dependencies

```text
Setup → Foundational → US1 ─┐
                     → US2 ─┤
                     → US3 ─┼→ Polish and Release
                     → US4 ─┘
```

- **Setup**: T001 → T002 → T003
- **Foundational**: T004 and T005 → T006 → T007. T008 can start any time and be checked after T007.
- **User stories**: Each needs only Phase 2. T020 (US3) is the exception: it edits the home page from T009.
- **Release**: T027, T028, and all stories → T029 → T030 → T031 → T032 → T033 → T034 → T035

### Shared Files

Stories edit `docs/_config.yml` and `docs/assets/css/style.css`, so do them in priority order unless working
on separate git branches.

### Parallel Opportunities

- **Phase 2**: T004, T005, and T008
- **US1**: T009 and T010
- **US3**: T017 and T018
- **Phase 7**: T026 and T028, alongside the owner's work on T027
- US2 and US4 have no parallel tasks inside the story

---

## Parallel Examples

```text
User Story 1: T009 docs/index.html          + T010 docs/about.md
User Story 3: T017 docs/_layouts/post.html  + T018 docs/blog.html
```

---

## Implementation Strategy

### MVP First

1. Complete Phases 1 to 3 (T001 to T013).
2. Stop and review Home and About in the local preview.
3. To publish at this point, still complete the Phase 7 tasks that apply. The constitution's release checks
   cannot be skipped, and T028 must list only the pages and modes that exist.

### Incremental Delivery

Add US2, US3, then US4, checking each before moving on. Navigation lists only finished pages, so there are no
broken links along the way.

---

## Notes

- Commit only with the owner's approval, and only after T032 sets the private email address.
- Owner tasks T027, T031, T032, T034, and T036 cannot be completed by an assistant alone.
- Use `PLACEHOLDER` for missing facts. Never invent details about the owner.
