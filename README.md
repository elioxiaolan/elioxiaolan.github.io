# elioxiaolan.github.io

The personal website of Xiao (Elio) Lan: <https://elioxiaolan.github.io>

GitHub Pages builds the site from the `docs/` folder each time `main` is pushed.

## Edit the site

| To change | Edit |
|---|---|
| Name, introduction, email, profile links, menu | `docs/_config.yml` |
| Experience, education | `docs/about.md` |
| Colors, spacing, type | `docs/assets/css/style.css` |

## Write a post

1. Create `docs/_posts/YYYY-MM-DD-short-title.md`:

   ```markdown
   ---
   title: My first post
   description: One sentence for the post list and search results.
   ---

   Write the post here in Markdown.
   ```

2. Publish it:

   ```bash
   git add docs/_posts
   git commit -m "Add post: My first post"
   git push
   ```

It can take up to 10 minutes to appear. This repository is public, so keep unfinished posts in
`docs/_drafts/`, which git ignores. See the [full writing rules](specs/001-personal-website/contracts/content-format.md).

## Preview and test

Follow the [quickstart](specs/001-personal-website/quickstart.md) to preview the site at
<http://localhost:4000> and run the release checks.
