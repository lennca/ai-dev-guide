# AGENTS.md

Instructions for AI agents working in this repository.

## Project

AI Dev Guide is a public, beginner-friendly guide to AI-driven development, and a place for the author's personal thoughts. It is built with [Quartz](https://quartz.jzhao.xyz/) and published to GitHub Pages: https://lennca.github.io/ai-dev-guide/

## Where things are

- Pages are in `content/`. `quartz/` is the upstream engine: don't edit it unless asked.
- Install, serve and publish commands are in `DEVELOPERS.md`.

## Writing

- Write in English, in plain language that a beginner can follow.
- Keep pages short and practical. Explain a term the first time you use it.
- Use sentence case for titles and headings.
- Don't repeat the frontmatter `title` as a `#` heading.
- After the introduction of a page with content, add "This page covers how to:" and a list of links to its sections, such as `[[#Install|Install Docker Sandboxes]]`. Update it when headings change.
- Link between pages with wikilinks, such as `[[sandbox|Sandboxing agents]]`, so they work in both Quartz and Obsidian. Don't use HTML links for this.
- Name files in lowercase with hyphens. Renaming a published page changes its URL, so add the old one under `aliases`.
- An unwritten page has `(TBU)` in its title and a TBU callout. Remove both when you add content.
- When you add a page, add it to the reading order in `content/index.md`.

## Accuracy

- Check commands, versions and product behavior against official documentation, and link to it.
- Cite sources with footnotes (`[^name]`) right after the statement. Put the footnote definitions last on the page, under a `## Sources and further reading` heading.
- On pages where exact commands can change, such as tool setup, add `(checked YYYY-MM-DD)` after a source you have read and compared with the page. Don't date a source you haven't read.
- Never invent the author's opinions, experiences or test results. Ask, or leave a TBU.
- Say so if something has not been tested.

## Public repository

Everything here is public, including the Git history. Never commit API keys, tokens, passwords, private hostnames, personal file paths or information about an employer. Use placeholders such as `my-project` in examples.

## Checking your work

Run `npx quartz build` after changing content or settings. It must finish without errors. A successful build does not prove that links work, so check that every new wikilink points to an existing file. Report the command you ran and its result.

`node_modules/` belongs to the operating system that installed it. If you run in a Linux sandbox on a folder shared with macOS, don't run `npm ci` in that folder. Build from a copy instead.

## Git

- Commit or push only when asked. A push to `main` publishes the site.
- Use [Conventional Commits](https://www.conventionalcommits.org/), for example `docs: add sandbox guide`.
- Keep each commit to one topic.
