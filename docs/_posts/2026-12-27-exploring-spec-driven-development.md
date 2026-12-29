---
title: "Exploring Spec-Driven Development (SDD)"
description: "A recap of spec-driven development."
---

<nav class="toc" aria-label="Contents" markdown="1">
- Contents
{:toc}
</nav>

Spec-driven development (SDD) has been popular for a while. By the time you read this, it may not be, though 😅

In SDD, you write down what to build and how to check it before an AI coding agent writes the code.

Contrary to a common first impression, SDD is not only for greenfield projects, which start from scratch. It also works for brownfield projects, which have existing codebases.

![SDD is great for greenfield projects, which start from scratch, and brownfield projects, which are existing codebases.](/assets/images/sdd-greenfield-brownfield.webp){: width="1344" height="836"}
*Slide from [the course](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)*

This post is a recap of [a course](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents) on SDD and its example project, AgentClinic: a clinic where AI agents get relief from their humans. The goal is to extract a standard set of steps for day-to-day work.

## Greenfield: a new project

### 1. Write the constitution

The constitution is a set of files that guides the whole project.

```text
We are writing AgentClinic, a place for AI agents to get relief from their humans. Look in the README.md for input from stakeholders. Let's create a "constitution" in a specs directory:
- `mission.md`
- `tech-stack.md`
- `roadmap.md` for high-level implementation order, in very small phases of work.

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk
```

This creates three files, which cover who the project is for, what to build it with, and the order of work.

### 2. Write a spec for one feature

```text
Find the next phase on specs/roadmap.md and make a branch, ask me about the feature spec.
Create:
 - A new directory YYYY-MM-DD-feature-name under specs for this feature work
 - In there:
  - `plan.md` as a series of numbered task groups
  - `requirements.md` for the scope, decisions, context
  - `validation.md` for how to know the implementation succeeded and can be merged

Refer to specs/mission.md and specs/tech-stack.md for guidance.

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk
```

This creates three more files: the tasks, the scope, and how to check that the work is done. The next prompt adds a home page to the plan:

```text
Add a task group to the plan to have a minimal AgentClinic home page and update the rest of the feature spec to be in sync
```

### 3. Build it, then merge

```text
Implement the remaining task groups
```

When requirements change during the build, update the spec as well as the code.

```text
Update specs/2026-12-27-hello-clinic/plan.md and implementation of a main layout component with a header/main/footer as three subcomponents. Make a CSS file, import it, and link to it
```

```text
Update the spec to capture that the header, footer, and main components should be in their own files
```

When the feature is done, update the roadmap and merge the branch.

```text
Mark this specs/roadmap.md phase as complete, commit this work, switch to main, and merge this branch, then delete it
```

### 4. Replan

First, add automated tests to the specs and the code.

```text
Update this tech-stack.md to capture that we want to use Vitest tests for validation and write a script in package.json
```

```text
Update existing specs and code to reflect these testing changes
```

```text
Write a new test suite using the specified testing framework
```

Next, make responsive design a requirement, so that pages work on all screen sizes.

```text
The product's web UI should follow responsive design. Update the product specs and all feature specs to reflect this, as well as any code
```

Then, combine several small roadmap phases into one.

```text
Go to the roadmap.md and combine phases 2-4-5-7 into a new phase 2
```

Finally, create a skill (reusable instructions for the agent) to keep a changelog.

```text
I want to keep a CHANGELOG.md in the project root, with headings for dates. If no changelog, examine git commits and add bullets for each date. Then as we work, we will manually invoke this skill before merging. Help me write a skill for this.
```

### 5. Repeat, then review

For the next feature, start with a new spec again:

```text
Find the next phase on specs/roadmap.md and make a branch, ask me about the feature spec.
Create:
 - A new directory YYYY-MM-DD-feature-name under specs for this feature work
 - In there:
  - `plan.md` as a series of numbered task groups.
  - `requirements.md` for the scope, decisions, context
  - `validation.md` for how to know the implementation succeeded and can be merged

Refer to specs/mission.md and specs/tech-stack.md for guidance.

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk.
```

Then build it:

```text
Implement this feature
```

```text
Use extracted props definitions with a TypeScript type instead of inline and re-run tests
```

Before merging, ask for a review:

```text
Do a deep review: Spawn multiple subagents to go through all the changes on this branch from three different perspectives and see if anything does not make sense, could be better, etc
```

The review found that a test meant to protect saved data still passed when the data was wiped. After fixing the findings, update the changelog and merge:

```text
/changelog
```

```text
commit this, switch to main, and merge this branch, then delete it
```

### 6. Build the MVP

```text
Go through all the features on specs/roadmap.md, make a mvp branch, and ask me about the feature specs needed to complete an MVP.
Create:
 - A new directory under specs for this feature work
 - In there:
  - `plan.md` for the task list
  - `requirements.md` for the scope, decisions, context
  - `validation.md` for how to know the implementation succeeded and can be merged

Refer to specs/mission.md and specs/tech-stack.md plus the existing features specs for guidance

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk.
```

```text
Implement this plan
```

This single spec covers phases 3 to 12 of the roadmap, which make up the minimum viable product (MVP).

### 7. Ask what was unclear

```text
Based on the MVP, did you find anything that needs clarification in the specs?
```

## Brownfield: an existing project

This part starts from [a version of AgentClinic](https://github.com/elioxiaolan/sc-spec-driven-development-files/tree/fix/video12-legacy-starter/Video12_Legacy_support) that already has code and a `TODO.md` file, but no specs.

### 1. Write the constitution from the existing project

```text
We have an AgentClinic project, a place for AI agents to get relief from their humans.

Look in README.md for input from stakeholders. Make a constitution in a specs directory:
- `mission.md`
- `tech-stack.md`
- `roadmap.md` should be based on the TODO.md for high-level implementation order, in very small phases of work.

Interview me about mission, target audience, tech stack gaps.

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk.
```

The files are the same as in a new project, but the content comes from what already exists. The tech stack describes the current code, and the roadmap lists the finished features before following `TODO.md`.

### 2. Write a spec for the next phase {#brownfield-step-2}

```text
Find the next phase on specs/roadmap.md and make a branch, ask me about the feature spec.
Create:
 - A new directory YYYY-MM-DD-feature-name under specs for this feature work
 - In there:
  - `plan.md` as a series of numbered task groups.
  - `requirements.md` for the scope, decisions, context
  - `validation.md` for how to know the implementation succeeded and can be merged

Refer to specs/mission.md and specs/tech-stack.md for guidance.

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk.
```

The first phase was to declare the supported Node.js versions, because the tests did not start on an older version.

### 3. Build it, then merge {#brownfield-step-3}

```text
Implement the plan
```

When every check in the validation file passes, update the roadmap and merge the branch.

```text
Mark this specs/roadmap.md phase as complete, commit this work, switch to main, and merge this branch, then delete it
```

Then repeat [Step 2](#brownfield-step-2) and [Step 3](#brownfield-step-3) for each remaining phase.

## Build your own workflow

The same prompts come up in every phase, so this part turns them into a reusable workflow.

### 1. Turn the repeated prompt into a skill

```text
I want to stop repeating the feature spec prompt. Use your skill creator to help me write a "feature spec" local skill. Here is the previous prompt:

Find the next phase on specs/roadmap.md and make a branch, ask me about the feature spec.
Create:
 - A new directory YYYY-MM-DD-feature-name under specs for this feature work
 - In there:
  - `plan.md` as a series of numbered task groups.
  - `requirements.md` for the scope, decisions, context
  - `validation.md` for how to know the implementation succeeded and can be merged

Refer to specs/mission.md and specs/tech-stack.md for guidance.

Important: You *must* use your AskUserQuestion tool, grouped on these 3, before writing to disk.
```

This creates a `/feature-spec` skill in the project. It finds the next phase, makes a branch, asks its questions, writes the three files, and then stops for review.

### 2. Use the skill for the next feature

```text
Use your feature-spec skill to work on the next roadmap feature.
```

One short sentence now replaces the long prompt. For this project, it wrote the spec for an About Us page.

### 3. Check current documentation

```text
what is the most recent version of SQLite? Use context7
```

An agent's built-in knowledge can be out of date. [Context7](https://context7.com) is a tool that gives it current documentation.

### 4. Research now, decide later

> Sometimes in the middle of a feature, you have an idea. You want to research it with the agent, but you don't want to stop your branch work. For example, a choice of databases. But you're not yet committed to this idea, so you don't want it on the roadmap.

```text
What are my database choices if we want to deploy with Vercel but also have a good local DX?
Important: You *must* use your AskUserQuestion tool to ask me follow-up questions.
```

The agent asked some questions, compared several databases, and recommended one. The next step is to save the result:

> You don't want to lose it. So, let's keep a backlog of research by telling the agent to write a report in a well-known location.

```text
Write this research to a backlog document in a `backlog/` directory, with a file name like YYYY-MM-DD-{description}
```

> This file is a record of your conversation and results. You can later ask the agent to schedule this research on the roadmap with a link to the backlog file. As this grows, you can write a skill to automate your research.

## Resources

- [Spec-driven development course](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents)
- [AgentClinic code: greenfield](https://github.com/elioxiaolan/sc-spec-driven-development-files/tree/main/my-agentclinic)
- [AgentClinic code: brownfield](https://github.com/elioxiaolan/sc-spec-driven-development-files/tree/main/Video12_Legacy_support)
- [Spec Kit](https://github.com/github/spec-kit)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [Context7](https://context7.com)
