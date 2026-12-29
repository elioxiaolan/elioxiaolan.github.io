# Feature Specification: Personal Website

**Feature Branch**: `build-personal-website`

**Created**: 2026-12-23

**Status**: Approved

**Input**: User description: "A personal website introducing me to audience who review this website, with About, Blog, Contact sections in [?] style, I dont know what style is the best, can you give me some options"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Learn who the owner is (Priority: P1)

A visitor opens the site and quickly understands who the owner is and what the site is for, then
opens About to read their experience and education.

**Why this priority**: Introducing the owner is the purpose of the site. This story alone is a
useful website.

**Independent Test**: Show the site with only Home and About to someone who does
not know the owner, then ask them to say who the owner is, what the site is for, and what the owner does.

**Acceptance Scenarios**:

1. **Given** a first-time visitor, **When** they open the canonical URL, **Then** they see the
   owner's name and a short introduction without scrolling.
2. **Given** a visitor on any page, **When** they choose About in the header, **Then** they
   reach the owner's background information.
3. **Given** a visitor on a phone, **When** they read Home or About, **Then** all of it is
   readable without zooming or horizontal scrolling.

---

### User Story 2 - Contact the owner (Priority: P2)

A visitor who wants to get in touch uses the email, LinkedIn, or GitHub link in
the Contact section of About.

**Why this priority**: Contact turns a visitor's interest into a conversation, and needs little
content.

**Independent Test**: Starting from any page, find Contact and use each listed method to confirm it
reaches the owner.

**Acceptance Scenarios**:

1. **Given** a visitor on any page, **When** they open About, **Then** they
   see every approved contact method, each clearly labeled.
2. **Given** a visitor viewing Contact, **When** they select a method, **Then** it opens the correct
   destination for reaching the owner.

---

### User Story 3 - Read the blog (Priority: P3)

A visitor browses the owner's posts and reads the ones that interest them.

**Why this priority**: Posts show the owner's thinking in depth, but need ongoing writing, and the
site is useful without them.

**Independent Test**: Publish two posts with different dates, then confirm both can be found from the
navigation, opened, read, and shared by link.

**Acceptance Scenarios**:

1. **Given** at least two published posts, **When** a visitor opens Home, **Then** they see each
   post's title, date, and summary, with the newest first.
2. **Given** a visitor viewing the post list, **When** they select a post, **Then** the full post
   opens at its own permanent address.
3. **Given** a visitor who opened a post from a shared link, **When** they finish reading, **Then**
   they can reach Home, which lists all posts, and About, which includes Contact, from that page.

---

### User Story 4 - Choose light or night mode (Priority: P4)

A visitor switches the site between light and night mode to suit their surroundings or preference.

**Why this priority**: It makes reading more comfortable, but every other story works without it.

**Independent Test**: On any page, switch modes, move to another page, then close and reopen the
site. Confirm that the chosen mode is kept throughout.

**Acceptance Scenarios**:

1. **Given** a first-time visitor whose device is set to dark, **When** they open the site, **Then**
   it appears in night mode. Otherwise it appears in light mode.
2. **Given** a visitor on any page, **When** they use the mode control, **Then** the page changes
   immediately, without reloading or losing their reading position.
3. **Given** a visitor who has chosen a mode, **When** they open another page or return later in the
   same browser, **Then** their choice is kept, even if it differs from their device setting.

---

### Edge Cases

- With no published posts, Home shows only the introduction, with no message.
- An unknown address shows a "page not found" message with a link to the home page.
- Long titles, long words, wide images, and code samples do not cause the page to scroll sideways.
- If an image fails to load, its text alternative appears and the page stays readable.
- With JavaScript disabled, all content and navigation still work. The site follows the device's
  light or dark setting, and the mode control is hidden.
- If the browser cannot save the visitor's mode choice, the control still works on the current page.
- Pages do not flash the wrong mode while loading.
- Draft posts do not appear on the public site.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The site MUST show the owner's name and a short introduction on the home page.
- **FR-002**: The site MUST provide Home and About pages. Home greets visitors, says what the site is
  for, and lists the blog posts. About ends with a Contact section, so there are no separate Blog or
  Contact pages. The former Blog address, `/blog/`, MUST lead to Home.
- **FR-003**: Every page MUST provide consistent navigation to the home page and all sections,
  and MUST mark the link to the page the visitor is on.
- **FR-004**: About MUST present owner-supplied background information, covering
  work experience and education, each entry with its organization's logo, for recruiters and hiring managers, the primary audience. It MUST be
  understandable to any visitor, with specialist terms and acronyms explained or avoided.
- **FR-005**: Home MUST list all published posts, newest first, with title, date, and summary.
- **FR-006**: Each published post MUST have its own permanent, shareable address.
- **FR-007**: The owner MUST be able to add, edit, or remove a post without redesigning any page.
- **FR-008**: About MUST let visitors reach the owner through exactly three methods: LinkedIn and GitHub,
  which open in a new tab, and an owner-approved public email address. All three are links under
  Contact, each with an icon and a visible label. It MUST NOT show a phone number or contact form.
- **FR-009**: All pages MUST share the Clean Minimal style: generous empty space, one simple modern
  typeface, and a single blue accent color used only for links and actions. The Contact
  links are the exception: with their icons, they use the text color, dark in light mode and light in night mode. Light mode MUST use a
  white background, and night mode a dark background with light text and the same layout. The site MUST NOT include a photo of the owner or a space reserved for one.
- **FR-010**: All pages MUST be usable on phones, tablets, and desktops, by keyboard, and with
  screen readers.
- **FR-011**: Each page MUST have a unique title and description for search results and shared links.
- **FR-012**: The site MUST show a helpful "page not found" page for unknown addresses.
- **FR-013**: The released site MUST NOT contain placeholder text, invented facts about the owner, or
  personal details the owner has not approved.
- **FR-014**: The site MUST be publicly available at `https://elioxiaolan.github.io`.
- **FR-015**: Every page MUST provide a clearly labeled control for switching between light and night
  mode, usable by touch, keyboard, and screen reader.
- **FR-016**: The site MUST follow the visitor's device setting until they choose a mode, then keep
  their choice across pages and later visits in the same browser.
- **FR-017**: All text, controls, and images MUST remain legible in both modes.

### Key Entities

- **Owner Profile**: The person introduced by the site. Includes name, short introduction,
  and background.
- **Blog Post**: One piece of writing. Includes title, publication date, summary, body, permanent
  address, and draft or published status.
- **Contact Method**: An approved way to reach the owner. Includes a label and a destination.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 4 of 5 first-time test visitors can say who the owner is and what the site
  is for after viewing Home for 10 seconds, and what the owner does after viewing About for 10 seconds.
- **SC-002**: At least 4 of 5 test visitors can find a contact method within 15 seconds from any page.
- **SC-003**: Visitors can reach every page from any other page in one selection, or two on a phone.
- **SC-004**: The main content of each page is visible within 2.5 seconds on a typical mobile
  connection.
- **SC-005**: All pages meet WCAG 2.2 Level AA in both light and night mode, with no known unresolved violations at release.
- **SC-006**: The owner can publish a prepared post in under 10 minutes, excluding writing time.
- **SC-007**: At release, there are no broken internal links and no placeholder content.
- **SC-008**: Visitors can switch modes from any page in one selection, or two on a phone, and the
  change appears immediately.

## Assumptions

- The owner supplies or approves all biographical text, posts, and contact details.
- The owner supplies the exact profile links and public email address before release.
- The approved visual reference is sample A, "Clean Minimal", without its photo area:
  <https://claude.ai/artifact/DYaxxFgF4FxkcrGfHsKD77>. Its text is placeholder content, and it shows light mode only.
- The site is in English only.
- The owner is the only author, and is comfortable editing files to publish posts.
- Comments, newsletter signup, search, visitor accounts, analytics, and a browser-based editor are
  out of scope for this version.
- About has no Skills or Achievements sections, at the owner's request.
- A projects or portfolio section is out of scope because it was not requested. Notable work can be
  mentioned in Experience.
- The owner controls the `elioxiaolan` GitHub account, which the canonical URL requires.
