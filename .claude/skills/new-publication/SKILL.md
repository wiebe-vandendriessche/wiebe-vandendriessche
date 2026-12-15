---
name: new-publication
description: Get a new publication (published paper, accepted paper or preprint) onto the publications page of this website. Use whenever the user mentions a new paper, preprint, arXiv upload, journal or conference acceptance, DOI, or says a publication is missing, outdated or wrong on the site.
---

# New publication

The publications page is not written by hand. At build time `layouts/shortcodes/biblio.html` fetches the user's records from the UGent Academic Bibliography (Biblio) and renders them. So a paper is added by registering it in Biblio, then rebuilding. Do not add a hand-written entry next to the generated list: it would show up twice once Biblio has the record.

## 1. Make sure you know which paper

Needed: the **title** or **DOI/arXiv link**, and whether it is **published**, **accepted** or a **preprint**. If this is missing, ask for everything missing in one go and wait for the answer. Use AskUserQuestion for the status.

## 2. Check whether Biblio already has it

Read the person ID from `content/publications/_index.en.md`, then:

```bash
curl -s -G "https://biblio.ugent.be/publication/export" \
  --data-urlencode "format=json" --data-urlencode "limit=1000" \
  --data-urlencode "q=author exact <person-id>" \
  | python3 -c "
import sys, json
for line in sys.stdin:
    if line.strip():
        r = json.loads(line)
        print(r['year'], r['type'], r.get('misc_type'), r.get('publication_status'), r['title'], r.get('doi'), r['biblio_id'])"
```

**It is there.** No content change is needed. Hugo caches the list for an hour, so build with `--ignoreCache` to see it locally. The live site shows it after the next deploy. If a field is wrong, it must be corrected in Biblio.

**It is not there.** Only the user can register it, because that needs their UGent login. Look up the metadata from the DOI or arXiv page and give them a block to copy: title, authors in order, year, venue or preprint server, DOI or arXiv ID, link to the PDF. Tell them:

- Register it at https://biblio.ugent.be. A DOI usually lets Biblio import the metadata.
- A preprint is a "Miscellaneous" record with subtype "preprint". The page shows no preprint label, only the title, authors, venue and links.
- The PDF link on the page only appears when the full text is uploaded as open access.
- The author entry must be linked to their own Biblio profile, or the query will not find it.
- When a preprint is later published, update Biblio so the paper is not listed twice.

Stop there and say that it is waiting on Biblio. If the user cannot wait for Biblio, explain the double-entry problem and let them decide.

## 3. Update the pages around it

Search `content/` for the paper's title or topic. Offer, but do not do unasked:

- linking the paper from a related project page or talk. Use the Biblio record URL, as the talks page does.
- a talk entry if it was presented at a conference (`new-talk` skill)

## 4. Verify

```bash
out=$(mktemp -d) && scripts/check-ascii.sh && python3 scripts/check-lang-sync.py \
  && hugo build --gc --minify --panicOnWarning --ignoreCache -d "$out" \
  && grep -c "<part of the title>" "$out/publications/index.html" "$out/nl/publications/index.html"
```

If the build fails on `github shortcode` warnings for pages you did not touch, check `curl -s https://api.github.com/rate_limit`: the project cards use the GitHub API, which allows 60 requests an hour. At 0 remaining, build without `--panicOnWarning`, check that there are no other warnings, and tell the user the strict build has not passed yet.

Say clearly which of these is true: visible in a fresh build, or still waiting on Biblio.
