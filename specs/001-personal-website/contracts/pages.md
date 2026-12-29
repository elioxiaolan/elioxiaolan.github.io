# Contract: Pages and Controls

## Addresses

| Address | Content | Current navigation item |
|---|---|---|
| `/` | Greeting, the site's purpose, and all posts, newest first; only the introduction when there are no posts | Home |
| `/about/` | Experience, Education, and Contact (email, LinkedIn, and GitHub) | About |
| `/blog/` | Redirect to `/`, which now lists the posts | None |
| `/blog/<slug>/` | One post: title, date, body | None |
| `/404.html` | "Page not found" and a link home, shown for unknown addresses | None |

These addresses are permanent. Changing one breaks links that people have shared.

## Every page

The `/blog/` redirect is exempt.

- One `<h1>`, a unique `<title>`, and a unique meta description.
- `lang="en"`, a skip link, and `header`, `nav`, and `main` landmarks. There is no footer.
- Navigation order: owner's name (Home), About, mode control.
- The current page's link has `aria-current="page"`. Posts have no link in the navigation, so none is marked.
- On About, the current item is also marked visually, not by color alone.
- Visible keyboard focus, and touch targets at least 44px high.
- No sideways page scrolling at 320px. Long code scrolls inside its own box, which the keyboard can
  reach. Plain `text` blocks, such as prompts, wrap instead, so Tab skips them.
- No requests to third-party servers.

## Mode control

A native icon button: a moon in light mode and a sun in night mode, showing the mode it switches to. Its
accessible name is "Night mode", with `aria-pressed`: `true` in night mode, `false` in light mode. A tooltip
says what it does.

| Situation | Behavior |
|---|---|
| No saved choice | Follows the device, including changes while the page is open |
| Button used | Switches immediately, keeps scroll position, saves the choice |
| Saved choice exists | Applied before the page is first drawn |
| Storage blocked | Still switches the current page; nothing is saved |
| JavaScript off | Button hidden; the page follows the device |
