# Create Children's Book

A reusable Codex skill for co-creating books that explain complex concepts to children ages 8–10, across science, mathematics, technology, humanities, and social topics.

The user and AI explore the learning goal, character identity, story, analogies, page-level text, visual language, and revisions together. It is not a one-click book generator.

## Try it with just one idea

> $create-childrens-book I want to explain why maps disagree. I have no plot yet. Show me two openings and help me choose.

If you have a draft, try “Read this as a beginner. Show me the first page where the picture and words disagree. Suggest a fix without editing.” You can work in your own language and choose a different language for the book.

[See a complete exchange](create-childrens-book/references/from-idea-to-page.md) from a vague idea to a two-spread trial. You can stop at a written storyboard. Image tools and separate reviewers are optional. [Try the review exercises](docs/evaluations.md) when adapting the skill.

## What it includes

- Early character co-design, descriptions, prompts, and front/true-side/back turnaround sheets.
- Learning goals, prerequisite mapping, analogy boundaries, and copy-ready storyboards.
- Clearly labeled simulated reader and expert perspectives when requested.
- Small illustration trials before larger production, reusable art references, editable typesetting, and precise local revisions.
- Input/output templates, asset manifests, PDF and link checks, and an optional historical case study.

## Install and use

Copy the `create-childrens-book` folder into your Codex skills directory, typically `~/.codex/skills/`. Keep its internal files together.

Invoke it as `$create-childrens-book`. Its displayed name is **Create Children's Book**.

Example:

> Use $create-childrens-book to help me explain probability to children ages 8–10. Start by exploring learning goals, characters, and story ideas with me. Do not draft the entire book or generate images yet.

Start with [SKILL.md](create-childrens-book/SKILL.md). Supporting references are loaded as needed rather than all at once.

## Archive scope

All packaged instructions and documentation are in English. This archive preserves the reusable workflow and an anonymized production retrospective, not raw private conversations or original book-production assets. The historical electrical book is an example rather than a default topic or setting.

The skill uses whatever suitable tools are available in the host environment. Image generation remains subject to the user's authorized scope and current tool rules. No standalone book-generation program or additional runtime dependency is bundled.
