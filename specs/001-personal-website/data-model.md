# Data Model: Personal Website

All data is stored in files. There is no database.

## Owner Profile

Name, introduction, and site settings are in `docs/_config.yml`. Background text is in `docs/about.md`.

| Field | Location | Rules |
|---|---|---|
| `title` | `_config.yml` | Required. The owner's public name. |
| `intro` | `_config.yml` | Required. One short greeting. |
| `purpose` | `_config.yml` | Required. One sentence on what the site is for, shown under the greeting. |
| `description` | `_config.yml` | Required. Default description for search results. |
| Background | `about.md` body | Required. Work experience and education in plain language (FR-004). |

## Contact Method

In `docs/_config.yml`. LinkedIn, GitHub, and the email address are all required at release (FR-008).

| Field | Rules |
|---|---|
| `email` | The approved public address, shown under Contact. |
| `profiles[].label` | Required and unique, such as `LinkedIn`. Read aloud by screen readers. |
| `profiles[].icon` | Required. Matches a file named `docs/_includes/icon-<icon>.svg`. |
| `profiles[].url` | Required. A public `https://` profile. |

## Blog Post

One Markdown file per post. The authoring format is in
[contracts/content-format.md](./contracts/content-format.md).

| Field | Source | Rules |
|---|---|---|
| `title` | Front matter | Required and unique. |
| `description` | Front matter | Required. Used as the list summary and the search description. |
| Date | Filename | Required, `YYYY-MM-DD`. Controls order, newest first. |
| Slug | Filename | Required and unique. Lowercase letters, digits, and hyphens. Sets the address. |
| Body | File content | Required Markdown. Headings start at `##`. Images need alternative text. |

### States

| From | Action | To |
|---|---|---|
| Draft (`_drafts/`, on the owner's computer only) | Move to `_posts/` with a date, commit, push | Published |
| Published | Edit and push | Published, same address |
| Published | Delete and push | Removed; the address shows the 404 page |

A removed post remains in the public git history. Renaming the slug breaks existing links.

## Mode Preference

Stored only in the visitor's browser.

| Field | Values | Rules |
|---|---|---|
| `localStorage["theme"]` | `light`, `dark`, or absent | Absent or invalid means follow the device. Set only when the visitor uses the control. |
