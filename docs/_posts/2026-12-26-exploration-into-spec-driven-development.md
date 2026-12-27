---
title: "Exploration into Spec-Driven Development (SDD)"
description: "What I learned about spec-driven development by building this website."
---

I've been hearing about spec-driven development (SDD) for the last couple of months. Over the Christmas break, I finally had time to dig into it and apply it to a brand new project: this website.

I've tried SDD before, but this is my first time exploring it in depth, so I want to record how I used it. The steps I followed are by no means comprehensive, and I may update this post as I get more familiar with SDD.

The idea is simple: write down what you want in a specification, or spec, and agree on it before any code is written. This matters more with AI coding tools. If I only say "build me a personal website", the tool has to guess who it is for, which pages it needs, and what should stay private.

I used [Spec Kit](https://github.com/github/spec-kit), a free toolkit from GitHub, with Claude Code. It gives each step its own command.

## How I see the steps

| Command | The question I ask myself | What I entered |
|---|---|---|
| 1. `/speckit-constitution` | Which rules always apply? | Build a personal website. Its URL should be elioxiaolan.github.io. |
| 2. `/speckit-specify` | What do I want, and who is it for? | A personal website introducing me to the people who visit it, with About, Blog, and Contact sections. I don't know what style is best. Can you give me some options? |
| 3. `/speckit-clarify` | What is still unclear? | Skipped |
| 4. `/speckit-plan` | How should it be built? | Use the simplest static setup that lets me write blog posts in Markdown and publish to GitHub Pages. |
| 5. `/speckit-tasks` | What are the steps, in order? | Just the command |
| 6. `/speckit-analyze` | Do the documents agree? | Skipped |
| 7. `/speckit-implement` | Does it work the way I wanted? | Complete phases 1 to 3 only, then stop so I can review. |

Clarify and Analyze are optional. I skipped both this time, but I would try them on my next project, because they look like cheap ways to catch mistakes early.

The commands in this post are the ones I typed for this website, with small grammar fixes and one shortened.

## 1. Set the rules

The constitution holds the few rules that every later decision has to follow. My input was only one line:

```text
/speckit-constitution Build a personal website. Its URL should be elioxiaolan.github.io.
```

From that, Claude drafted rules such as keeping the site simple, fast, accessible, and private. Next time I would write the rules I care about myself, and include only what I would refuse to break.

## 2. Describe what I want

Here I write about people and what they can do, and leave out the technology.

```text
/speckit-specify A personal website introducing me to the people who visit it, with About, Blog, and Contact sections. I don't know what style is best. Can you give me some options?
```

I didn't need to have every answer. I asked to see a sample of each style, then picked one. I also said I didn't want a photo. Saying what I **don't** want is as useful as saying what I do.

To me, this is the step to review most carefully, because a mistake here carries into everything after it. I look for three things:

- Does it say who the site is for?
- Can each requirement be tested with a yes or no?
- Is there anything I didn't ask for?

## 3. Answer the open questions

`/speckit-clarify` looks for gaps in the spec and asks about them. For a website, useful questions would be:

- What should the blog page show before the first post?
- Should the site remember a visitor's choice of night mode?
- Is contact information its own page, or part of the home page?

The last one is real. My site started with separate About and Contact pages, and I later moved both into the home page. Answering that question first would have saved some work.

## 4. Choose how to build it

This is where technology comes in. I prefer to give my limits and let the tool suggest the rest.

```text
/speckit-plan Use the simplest static setup that lets me write blog posts in Markdown and publish to GitHub Pages.
```

If I don't understand why something is in the plan, I ask. One short question can remove something I never needed.

## 5. Break it into tasks

`/speckit-tasks` turns the plan into a numbered list, grouped so that each group is useful by itself. For a website, that could be the home page first, then contact details, the blog, and night mode.

I only skim this list. I mainly check that the most important part comes first.

## 6. Check that everything agrees

`/speckit-analyze` compares the spec, plan, and tasks without changing them. For example, it could notice that the spec asks for night mode but no task builds it.

## 7. Build in rounds

I like to build one part, look at it, and then continue.

```text
/speckit-implement Complete phases 1 to 3 only, then stop so I can review.
```

Those phases covered the setup and the first version of the page about me.

Then I use the result the way a visitor would: open it on a phone, click the links, and try night mode.

## Changing my mind

At first I wondered whether SDD meant thinking of everything before building. I no longer think so. Some things only became clear once I saw them on the page, such as how big my name should be.

What matters is that the spec stays true. This is how I handle changes now:

| Change | What I do |
|---|---|
| Spacing, wording, or a color | Just change it |
| A requirement, such as removing the contact page | Update the spec first, then build |
| Something new, such as a projects section | Start again from `/speckit-specify` |

## What I think so far

SDD seems most useful when a wrong guess would be expensive. For a typo or a one-line fix, I would skip it.

My main takeaway is to **decide what I want before deciding how to build it.**
