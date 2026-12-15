---
name: new-blogpost
description: Create a new bilingual (EN/NL) blog post on this website, in the style of the existing posts. Use whenever the user wants to write, add, draft or publish a blog post, article or opinion piece on the site, or hands over notes or a text and says it should go on the blog, even if they do not say "skill" or "blogpost".
---

# New blog post

## 1. Learn the current style

Read both language versions of the two most recent non-draft posts in `content/blog/` (ignore `post1` and `post2`, those are placeholders). Take the front matter keys, heading levels, intro style, figure markup, link density and tone from them. They are the standard, so follow them where they differ from what is written here.

## 2. Make sure there is enough to write from

Needed before writing:

- **Topic and substance**: the actual story, opinions, facts or source text. A bare topic is not enough, because the posts are first-person and personal. Invented experiences, numbers or opinions would be published under the user's name.
- **Title**, or permission to propose one.
- **Featured image** (`featured.jpg` or `featured.png`) and its credit if it is not the user's own.
- **Where it was published before**, if it is a republication.

If something is missing, ask for everything missing in one go and wait for the answer. Use AskUserQuestion when there are clear options (for example "publish now or keep as draft", or a choice of titles), and a plain question for free text. If the user has no image yet, offer to continue with `draft: true`.

Date: default to today. Hugo skips pages dated in the future (`buildFuture = false`), so tell the user if they pick a later date.

## 3. Write

- Create `content/blog/<slug>/` with `index.en.md`, `index.nl.md` and the images. The slug is the English title in lowercase with hyphens.
- Write the version in the language the user supplied first, then translate it faithfully. Keep the user's own wording where they gave a text: fix errors, do not rewrite their voice.
- **Description**: write a `description` in both languages. It is the text shown in RSS, search results and link previews (the cards do not show it), so never repeat the title. Say what the post is about and why someone would read it in one or two sentences, about 160 characters at most in total, using only facts from the page. HTML entities do not work reliably there: write an accent as a YAML escape such as `\u00eb`. Do not add a `summary`, the site does not use it.
- Use the existing category. Add tags only if the recent posts have them or the user asks.
- Put images in the post folder. The CSP blocks remote images and all iframes, so no hotlinked images and no YouTube embeds: link to the video instead.
- Run `file` on every photo. If it reports `GPS-Data`, the location where it was taken would be published with the original file. Strip the metadata with a tool that is installed, or ask the user for a clean export.
- Check that every external link resolves and supports the sentence it is in.

## 4. Verify

```bash
scripts/check-ascii.sh && python3 scripts/check-lang-sync.py && hugo build --gc --minify --panicOnWarning -d "$(mktemp -d)"
```

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.

The build above matches the deploy and skips drafts. For a draft, run the same build with `-D` added.

Finish by telling the user the path, whether it is a draft, and any claim or translation choice they should look at.
