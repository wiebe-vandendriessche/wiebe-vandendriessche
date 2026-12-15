---
name: new-teaching
description: Add or update something on the teaching page of this website (EN/NL) - a course, lab or role, a supervised master thesis, or an open thesis topic. Use whenever the user mentions a new course they teach or assist, a thesis they supervise or promote, a thesis topic that opened, was assigned to a student or was finished, or any other teaching activity for the site.
---

# New teaching entry

Everything is on one page: `content/teaching/index.en.md` and `content/teaching/index.nl.md`.

## 1. Learn the current style

Read both files. The headings and table columns show which kinds of entry exist, and neighbouring rows show how titles, names and roles are written. Reuse the exact spelling and academic titles of people who are already listed.

## 2. Make sure there is enough

Work out which section it belongs to. Every column of that section's table must be filled:

- **Course**: official name, lecturer with academic title, and what the user does in it
- **Supervised thesis** or **open topic**: title, and promoters with academic titles

If the section is unclear or a column cannot be filled, ask for everything missing in one go and wait for the answer. Use AskUserQuestion for choices (such as supervised versus open) and a plain question for free text. Do not assume the usual promoters. When one request holds several changes, wait for the answers before editing, so the page is never left half done.

Courses have an official Dutch and English name. Look both up in the UGent study guide (https://studiekiezer.ugent.be) and ask if you cannot find them, do not translate them yourself. Thesis titles may be translated. Student names are not on the page, so leave them out even if the user mentions them.

## 3. Add it

- Add the row at the end of the same table in both files, unless the user wants another order.
- If an open topic is now assigned, move its row to the supervised table and keep its promoters. If the open topics table is empty after all requested changes, ask what should happen to the section.
- If it fits no existing section (a guest lecture series, for example), propose a heading and columns and let the user confirm. A single lecture may belong on the talks page instead.
- For a new or dropped course, also update the teaching assistant item in `content/career/experience/` in both languages, because it names the courses.

## 4. Verify

```bash
scripts/check-ascii.sh && python3 scripts/check-lang-sync.py && hugo build --gc --minify --panicOnWarning -d "$(mktemp -d)"
```

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.

Finish by showing the user the new rows in both languages.
