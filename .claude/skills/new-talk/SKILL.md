---
name: new-talk
description: Add a talk, presentation, webinar, workshop, panel, guest lecture or demo to the talks page of this website (EN/NL). Use whenever the user says they gave or will give a talk, presented a paper or poster, hosted a webinar or workshop, or has a recording or slides to put on the site.
---

# New talk

All talks are list items on one page: `content/talks/index.en.md` and `content/talks/index.nl.md`. There is no page per talk.

## 1. Learn the current style

Read both files. Copy the format of the closest existing item: what is bold, the order of event, place and date, how links are labelled, and how the Dutch item phrases it.

## 2. Make sure there is enough

- **What**: title or kind of talk
- **Where**: event, conference or project, plus the city if it was in person
- **When**: month and year
- **Link**, if any: recording, slides, paper or material

If the what, where or when is missing, ask for everything missing in one go, including whether there is a link, and wait for the answer. Use AskUserQuestion when there are clear options and a plain question for free text. Some existing items have no date, so if the user does not know it, leave it out. Do not guess it.

## 3. Add it

- Add one item to each file at the same position, with the most recent dated talk first. Undated items stay where they are, and a new undated item goes below the dated ones.
- Link to a page on this site with `relref`, as the existing workshop item does. For a paper, link its Biblio record if there is one.
- Check that external links resolve. Use a link for videos: the CSP blocks embeds.
- For a talk that has not happened yet, ask whether to list it now, since the page only contains past talks.

## 4. Verify

```bash
scripts/check-ascii.sh && python3 scripts/check-lang-sync.py && hugo build --gc --minify --panicOnWarning -d "$(mktemp -d)"
```

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.

Finish by showing the user both new lines.
