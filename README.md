# AI Skills by Vijay Kumar

Public showcase page for the AI skills I publish on
[Agensi](https://www.agensi.io/creators/vijay-kumar-1).

Live at **https://ai-skills.theintelliwise.com** (GitHub Pages, Jekyll, same
look as [theintelliwise.com](https://theintelliwise.com/)).

## What is in this repo

Only the page and the listing text. The skill files themselves are **not** here.
They stay in the private `ai-skills` repo. Do not copy them into this repo.

## Update the page

Everything on the page comes from one file: [`_data/skills.yml`](_data/skills.yml).

Each skill has:

| Field | Meaning |
|---|---|
| `slug` | Short id, same as the folder in the private repo |
| `name` | Listing name on Agensi |
| `summary` | One line under the title |
| `bullets` | 3 to 5 short points |
| `demo_request`, `demo_result`, `demo_note` | Short demo excerpt (note is optional) |
| `access` | `free` or `paid`. Shows a Free or Paid badge. The button says "Get it free on Agensi" or "Buy on Agensi" |
| `price` | Exactly what Agensi shows, for example `Free` or `$6`. Shown next to the badge |
| `status` | `submitted` or `live` shows the card. Anything else hides it |
| `listing_url` | Agensi listing page. Empty means the button goes to the creator page |

Access and price must match Agensi, not the suggested price in `listing.md`.

- Live skill: copy `access` and `price` from the public listing page (Free, or the amount and currency).
- Submitted skill that is not yet public: copy from `agensi/LISTINGS.md` (the price it was submitted at).
- If the private repo and a live Agensi page disagree, use what Agensi shows.

Steps when a skill is submitted or goes live:

1. Open `agensi/LISTINGS.md` and `agensi/<slug>/listing.md` in the private repo.
2. Add or edit the entry in `_data/skills.yml`. Copy listing text only.
3. Set `access` and `price` as above. When Agensi gives a listing URL, set `listing_url`. When it is approved, set `status: live`.
4. Commit to `main`. GitHub Pages rebuilds in about a minute.

Do not add skills that are only `packaged`. This repo is public.

## Local preview

```bash
bundle init   # once, then add: gem "github-pages", group: :jekyll_plugins
bundle exec jekyll serve
```

## Domain

`CNAME` holds `ai-skills.theintelliwise.com`. DNS needs one record:
`CNAME ai-skills -> vijaykumarjob0701.github.io` (same as `blogs`).
Domain changes are logged in the private `intelliwise-domains` repo.
