---
name: new-project
description: Add a new project page (EN/NL) to the projects section of this website, matching the existing project pages. Use whenever the user wants to add, showcase or list a project, tool, repository, demo, coursework or workshop on the site, or pastes a GitHub repo link and says it should be on the website.
---

# New project

## 1. Learn the current style

Read both language versions of two or three pages in `content/projects/`: the most recent ones, and the ones closest in kind to the new project (research tool, course project, workshop). Take the front matter keys, the `github` shortcode line, the length (short: one to three paragraphs), tone and link habits from them.

## 2. Gather the facts

If there is a public GitHub repo, read its README, description, languages and dates first (`gh repo view <owner>/<repo>`), so you only ask for what you cannot find. Also search `content/` for the repo or project name: it may already have a page, or be mentioned on the experience or talks page in a way that has to stay consistent.

If the repo belongs to someone else and the user contributed to it, look up their own work (`gh search prs --repo <owner>/<repo> --author <login>`). Take the date from that work instead of the repo history, present the user as a contributor, and do not describe unmerged pull requests as finished.

Needed before writing:

- **Title** and **what it does**
- **Repo** as `owner/name`, or confirmation that there is none
- **Date**: the projects page lists the three AIBoMGen CLI projects first (through `weight`) and the rest by date, newest first. Only give a new project a `weight` if it belongs at the top. Propose one from the repo history and confirm it.
- **Context**: course, thesis, CRACY, hobby, collaborators. The existing pages always mention this and a repo rarely does.
- **Featured image**: every project has a `featured.png`, usually a landscape screenshot of at least 1200x630. For something without a UI, suggest terminal output, a diagram or the docs.

If something is missing, ask for everything missing in one go and wait for the answer. Use AskUserQuestion when there are clear options (for example draft versus publish), and a plain question for free text. Do not guess the context or collaborators. If there is no image yet, offer to continue with `draft: true`.

The `github` shortcode calls the GitHub API at build time and the build fails on warnings, so a private or misspelled repo breaks the deploy. Confirm that `https://api.github.com/repos/<owner>/<repo>` returns 200 before using it.

## 3. Write

- Create `content/projects/<slug>/` with `index.en.md`, `index.nl.md` and `featured.png`. Use a lowercase hyphenated slug: some older folders contain spaces, do not copy that.
- **Description**: write a `description` in both languages. It is the text shown in RSS, search results and link previews (the cards do not show it), so never repeat the title. Say what it is and what it does, starting with "A ..." or "An ..." ("Een ..." in Dutch), in one or two sentences, about 160 characters at most in total, using only facts from the page. HTML entities do not work reliably there: write an accent as a YAML escape such as `\u00eb`. Do not add a `summary`, the site does not use it.
- Tags and categories: reuse existing slugs from `content/tags/` and `content/categories/`, as an inline list of double-quoted slugs. Only create a new tag when nothing existing covers it. A new one needs `content/tags/<slug>/_index.en.md` and `_index.nl.md` with a title, modelled on a neighbour.
- A term page is a draft exactly when every page using it is a draft. So publishing a project can mean removing `draft: true` from a term page, and a new tag used only by a draft project needs it.
- If the project is also a talk or workshop, mention that the talks page could link to it.

## 4. Verify

```bash
scripts/check-ascii.sh && python3 scripts/check-lang-sync.py && hugo build --gc --minify --panicOnWarning -d "$(mktemp -d)"
```

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.

The build above matches the deploy and skips drafts. For a draft, run the same build with `-D` added.

Finish by telling the user the path, the tags used (which are new), and whether it is a draft.
