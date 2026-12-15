---
name: check-ascii
description: Check the website source for non-ASCII characters (curly quotes, em dashes, accented letters, emoji, special dots) with the project script, and fix them. Use when the user asks for an ASCII or special character check, when build.sh or a Vercel deploy fails on "Non-ASCII characters found", or after text was pasted in from Word, a PDF or a website.
---

# Check ASCII

```bash
scripts/check-ascii.sh
```

It covers text files in the site directories. It does not cover `README.md`, `CLAUDE.md` or SVG files.

If it passes, say so and stop. If it fails, it lists `file:line:content`. When the user only asked for a check, report the findings with a proposed replacement. When they asked for a fix, or you introduced the characters yourself, replace them:

| Found | Use |
|---|---|
| curly quotes, en dash, ellipsis, arrow, separator dot | `'`, `"`, `-`, `...`, `->`, `,` or the pipe sign |
| em dash | a period, a comma or a rewrite |
| accented letter in Markdown | HTML entity, such as `&euml;` |
| accented letter in front matter, TOML, YAML or JS | an entity may be shown literally there: reword, or use a Unicode escape in a double-quoted string, as `content/categories/_index.nl.md` does |
| emoji | remove it |
| invisible character (non-breaking or zero-width space) | a normal space, or nothing |

Never drop an accent to make the check pass (`Belgie` is a spelling mistake, `Belgi&euml;` is right). If the meaning of a character is unclear, ask the user.

Run the script again after fixing. If you changed a content page, also run `python3 scripts/check-lang-sync.py`.
