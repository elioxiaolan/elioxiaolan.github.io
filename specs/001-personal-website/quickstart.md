# Quickstart: Validate the Personal Website

Run commands from the repository root. Expected behavior is defined in
[contracts/pages.md](./contracts/pages.md) and [contracts/content-format.md](./contracts/content-format.md).

## Prerequisites

- Homebrew's Ruby 3.2, already installed, and Google Chrome. On a new computer, run `brew install ruby@3.3`
  and use `ruby@3.3` in the path below.
- Homebrew's Node 24, already installed as `node@24`. It runs the checks only.
- Control of the `elioxiaolan` GitHub account

## Set up the local preview (once)

```bash
export PATH="$(brew --prefix)/opt/ruby@3.2/bin:$PATH"
export BUNDLE_GEMFILE="$PWD/docs/Gemfile"
bundle config set --local path "$PWD/vendor/bundle"
bundle install
```

Repeat the two `export` lines in each new terminal.

## Preview

```bash
bundle exec jekyll serve --source docs --destination _site --drafts
```

Open <http://localhost:4000>. Leave out `--drafts` when running the release checks.

## Automated checks

With the preview running, in a second terminal:

```bash
export PATH="$(brew --prefix)/opt/node@24/bin:$PATH"
npx --yes linkinator@6.1.4 http://localhost:4000 --recurse
export PUPPETEER_EXECUTABLE_PATH="/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
npx --yes pa11y-ci@4.1.1 --config tests/pa11y-ci.json
for p in "" about/; do
  npx --yes lighthouse@12.8.2 "http://localhost:4000/$p" --only-categories=performance \
    --chrome-flags="--headless=new" --quiet --output=json |
    node -pe 'Math.round(JSON.parse(require("fs").readFileSync(0)).categories.performance.score*100)'
done
grep -rn "PLACEHOLDER" _site && echo "FAIL: placeholders remain" || echo "OK"
```

**Expected**: no broken links, no accessibility errors in either mode, every performance score at least
90, and `OK`. Some profile sites, including LinkedIn, may reject automated requests; open those links by
hand. Also run Lighthouse on one post when any exist. The accessibility tool can wrongly report low contrast for
code that is scrolled out of view; confirm by checking the same page in a wider window.

## Manual checks

1. **Owner (Story 1)**: Home shows the name, greeting, and purpose without scrolling at 375px and 1280px wide.
2. **Contact (Story 2)**: On About, LinkedIn and GitHub open the correct profiles, and Email starts a message to the correct
   address. No phone number appears.
3. **Blog (Story 3)**: Add two posts with different dates. Home lists both newest first, and they open at their
   own addresses. Remove them, and Home shows only its introduction. `/blog/` opens Home.
4. **Mode (Story 4)**: With the device set to dark, a private window opens in night mode. Switch modes,
   change pages, then close and reopen a normal window. The choice remains and nothing flashes.
5. **Keyboard**: Use Tab and Enter to reach and operate everything. Focus is always visible.
6. **Screen reader**: With VoiceOver, the mode button announces its name and state.
7. **No JavaScript**: Disable it in Chrome. Content and navigation work, and the mode button is hidden.
8. **Blocked storage**: Block site data in Chrome. The mode button still changes the current page.
9. **Narrow screen**: At 320px, no page scrolls sideways, including a post with long code and a wide image.
10. **Not found**: `/missing/` shows the "page not found" page and its link home.
11. **People (SC-001, SC-002)**: With five first-time visitors, at least four can say who the owner is and
    what the site is for after 10 seconds on Home, and what the owner does after 10 seconds on About, and at least four find a contact method within 15 seconds.

## Publish the first time

The owner does steps 1 to 3 because they use the owner's GitHub account.

1. Create a **public**, empty repository named `elioxiaolan.github.io`.
2. In GitHub's email settings, keep the email address private and copy the `noreply` address. Set it before
   the first commit: `git config user.email "<noreply address>"`.
3. Commit, push to `main`, then open **Settings > Pages**. Choose **Deploy from a branch**, `main`, `/docs`,
   and turn on **Enforce HTTPS**.
4. After up to 10 minutes, repeat the main checks at <https://elioxiaolan.github.io>.

## Publish a post

Time this once with a prepared post. It must take under 10 minutes (SC-006).

```bash
git add docs/_posts/2027-01-15-my-first-post.md
git commit -m "Add post: My first post"
git push
```
