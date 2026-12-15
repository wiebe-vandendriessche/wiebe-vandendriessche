---
name: check-lang-sync
description: Check that the English and Dutch versions of the website are in sync, with the project script plus a read of the translation, and fix differences. Use when the user asks whether the languages match, whether a translation is complete or correct, after only one language was edited, or when build.sh or a Vercel deploy fails on "English and Dutch are out of sync".
---

# Check language sync

```bash
python3 scripts/check-lang-sync.py
```

The script compares structure only: files, front matter, shortcodes, links, headings, table rows, list items, images, menus, i18n keys, and tag and category pages. It cannot see whether the text says the same.

## Read what the script cannot check

Compare the prose of the pages in scope: the ones the user named, otherwise the ones changed on this branch (`git diff --name-only origin/main -- content i18n config` plus uncommitted files). Read everything only when asked to. Look for:

- different facts, names, dates or numbers
- sentences or nuances missing on one side
- untranslated English in the Dutch page, or Dutch that reads like a literal translation
- translated front matter (`title`, `description`), figure `alt` and `caption`, which the script skips on purpose

## Report or fix

When the user only asked for a check, report each difference with both versions and a proposed fix. When they asked for a fix, or you caused the difference yourself, apply it.

The script does not know which side is right. `git log -p -- <file>` usually shows which one was edited last. If it is still unclear which version is correct, ask the user instead of picking one: overwriting the right version loses content.

Run the script again after fixing, and `scripts/check-ascii.sh` as well, since Dutch text easily brings in accents.
