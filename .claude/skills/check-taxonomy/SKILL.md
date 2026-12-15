---
name: check-taxonomy
description: Check whether the tags and categories on this website are correct, consistent and complete across all projects and blog posts, and fix them. Use when the user asks to review, clean up, audit or fix tags, categories or taxonomies, wonders whether a page has the right tags, or wants to rename, merge or remove a tag.
---

# Check tags and categories

## 1. Run the script

```bash
python3 scripts/check-lang-sync.py
```

It already checks that values are slugs, are equal in both languages, have a term page, that term pages are used, and that their draft state is right. Do not repeat that by hand.

It only reads double-quoted values and does not complain about a page without tags or categories. List everything to see those, and to review the rest:

```bash
grep -rHE '^(title|tags|categories|draft):' content/projects content/blog --include=index.en.md
grep -rHE '^(title|draft):' content/tags content/categories --include='_index.*.md'
```

## 2. Review what needs judgement

Read every project and post (folder names can contain spaces, so quote paths).

- **Complete**: every project and post has a category. Every project has tags. Whether posts have tags follows from what the published posts do. A technology or topic that is central to the page (in the description, body or repo languages) has its tag, if sibling pages tag it that way.
- **Correct**: each tag is supported by the page. To be sure about a technology, check the README and manifests (`package.json`, `go.mod`, `requirements.txt`) in the repo, on the branch the page names. The language list alone does not show frameworks. If the repo has moved on and the page text is outdated too, report that and ask whether the text should be updated, instead of changing only the tags. The category fits the kind of page.
- **Consistent**: no two tags for one concept (`ml` and `machine-learning`), related pages tagged alike, the same spelling style in titles, official product spelling (`Next.js`, `CycloneDX`), and Dutch titles translated where the neighbours are.

A tag that is used once is not wrong by itself. Mention it only if a broader existing tag says the same.

## 3. Report, then fix

Give a table with page, problem and proposed change, with clear mistakes separate from suggestions. If they only asked for a check, change nothing and offer the fixes. Taste is the user's call: if they asked for fixes, apply the clear mistakes and ask about the rest, with AskUserQuestion when there are clear options.

When applying:

- Change `tags` and `categories` in both language files, as an inline list of double-quoted slugs.
- A new term needs `_index.en.md` and `_index.nl.md` with a title in `content/<taxonomy>/<slug>/`. Delete the folder of a term that nothing uses any more.
- A term page has `draft: true` exactly when every page using it is a draft.
- Renaming or removing a published term breaks its URL. Put the old path in `aliases` on the term page that replaces it, in both languages. The same happens when only drafts still use the term. If nothing replaces it, ask where the URL should go. A term that was never published needs no alias.

Run the script and `scripts/check-ascii.sh` again, then `hugo build --gc --minify --panicOnWarning -d "$(mktemp -d)"`.

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.
