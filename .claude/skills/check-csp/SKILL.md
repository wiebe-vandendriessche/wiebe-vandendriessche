---
name: check-csp
description: Check the Content-Security-Policy header in vercel.json against a fresh build with the project script, and fix outdated script hashes. Use when the user asks to check the CSP or security headers, when an inline script or feature silently stops working, after a Blowfish theme or Hugo update or a layout change, or when a deploy fails with missing or stale hashes.
---

# Check CSP headers

Hashes depend on the minified output, so always test a fresh build. `public/` may be old.

```bash
out=$(mktemp -d) && hugo build --gc --minify --panicOnWarning -d "$out" && python3 scripts/csp-inline-hashes.py "$out"
```

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.

Keep the flags the same as in `build.sh`, and compare `hugo version` with `HUGO_VERSION` there: another version can minify differently and give hashes that are wrong in production.

| Result | Meaning | Fix |
|---|---|---|
| `OK` | hash is in the CSP | nothing |
| `MISSING` | the browser blocks this inline script | find its source, then add the hash |
| `STALE` | no page uses this hash | remove it |

A missing and a stale hash together usually mean that one script changed.

**Before adding a hash, find the script** in `layouts/` or `themes/blowfish/layouts/` and check what it does and why it changed (`git log`, `git submodule status`). Adding a hash allows that code to run on the live site, so do not add one for a script you cannot explain. Ask the user instead. Never solve this with `'unsafe-inline'` or a wider source.

When the user only asked for a check, report and propose the change. When they asked for a fix, edit `script-src` in `vercel.json` and run the command again until it says `0 missing, 0 stale`.

## What the script does not check

It only covers inline script hashes. If the question is wider, or something is still blocked, also compare the other directives with what the site loads: external scripts, `connect-src` for API calls, `img-src` for remote images, `frame-src` for embeds. To see what production really sends:

```bash
curl -sI https://www.wiebevandendriessche.tech/ | grep -iE 'content-security|strict-transport|x-frame|x-content|referrer|permissions'
```

Say which of the two you checked: the hashes only, or also the other directives.
