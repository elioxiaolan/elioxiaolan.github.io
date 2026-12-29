# Contract: Content Format

What the owner writes, and what the site guarantees in return.

## Publish a post

Create `docs/_posts/2027-01-15-my-first-post.md`:

```markdown
---
title: My first post
description: One sentence shown in the post list and in search results.
---

Write the post here in Markdown.

## A section heading

![Describe the image](/assets/images/example.jpg)
```

Commit and push to `main`. The site then:

- publishes the post at `/blog/my-first-post/`;
- adds its title, date, and summary to Home, newest first;
- applies the shared layout, navigation, and both color modes.

No other file needs to change. GitHub says updates can take up to 10 minutes to appear.

## Rules

- Quote a title or description that contains a colon: `title: "Writing: one year on"`.
- Use lowercase letters, digits, and hyphens in the filename.
- Resize and compress images before adding them.
- Keep unfinished posts in `docs/_drafts/`, without a date. Git ignores that folder.
- Do not date posts ahead to schedule them. They publish immediately.
- Mark unfinished site text with the word `PLACEHOLDER`. Releases must contain none.

## Site settings

In `docs/_config.yml`:

```yaml
title: PLACEHOLDER name
intro: PLACEHOLDER greeting
purpose: PLACEHOLDER one sentence on what the site is for
description: PLACEHOLDER search description
email: PLACEHOLDER@example.com
profiles:
  - label: LinkedIn
    icon: linkedin
    url: https://www.linkedin.com/in/PLACEHOLDER
```
