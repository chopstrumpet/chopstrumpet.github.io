# Sam Tschopp: Website

A simple, multi-page website: a professional "digital business card" for a college
jazz/classical trumpet player. Built as plain HTML + CSS so it will keep working for
years with little or no maintenance.

**Live at: https://chopstrumpet.github.io**

> **Design intent:** this is *not* a marketing funnel. It exists so that when a
> contractor, band director, or prospective lesson student looks Sam up, they find
> something legitimate and current. Keep it clean and simple. No analytics, no
> tracking, no blog, no shop, on purpose.

---

## What's in this folder

It's a **multi-page site**: one HTML file per tab in the top navigation, all sharing
one stylesheet. Dark "after-hours" jazz look: warm brass on near-black.

| Page | File | What it is |
|---|---|---|
| Home | `index.html` | Hero + short intro. |
| Bio | `bio.html` | Full biography: school, bands, honors, teachers. |
| Lessons | `lessons.html` | Virtual trumpet lessons: format, rate, how to book. |
| Gear | `gear.html` | Instruments and the KraftGeek endorsement. |
| Contact | `contact.html` | Phone, email, Instagram. |

| Other file | What it is |
|---|---|
| `styles.css` | Colors, fonts, layout, shared by every page. You rarely need to touch it. |
| `media.html` | An earlier "Watch/Listen" page. **Not part of the live site**; kept on disk in case it's wanted back (see below). |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is. Leave it alone. |
| `assets/` | Put photos here (e.g. a hero photo, once one is chosen). |
| `CONTENT-NOTES.md`, `QUESTIONS-FOR-SAM.md`, `planning/`, `archive/` | Working notes, source material, and an old design draft. Reference only, never part of the site. |

> **One thing to know about multi-page sites:** the top navigation bar is copied into
> every `.html` file. If you ever **rename a tab or add a page**, update the nav block
> (the `<nav class="topnav">...</nav>` near the top) in *all* of them so they match.
> Just editing text within a page needs no such care.

### What publishes vs. what stays local

`.gitignore` is a strict **allowlist**: it ignores everything, then re-enables only the
files that make up the live site: the five pages above, `styles.css`, `.nojekyll`,
`assets/`, and this `README.md`. Everything else (the notes files, `planning/`,
`archive/`, and `media.html`) stays on the computer and can never be pushed by
accident, including any new notes file you add later. To publish something new, add a
matching `!/filename` line to `.gitignore` yourself; nothing publishes unless you say so.

---

## How to edit the site

1. Open the page you want to change in a text editor (VS Code is great), e.g.
   `bio.html` for the bio, `lessons.html` for lesson details, `gear.html` for
   instruments/endorsement.
2. Change the text between the tags, save.
3. Push it live (see below).

**Swapping the hero photo**, once one is chosen:
1. Drop the image into `assets/`, e.g. `assets/hero.jpg`.
2. In `styles.css`, find the `.hero` comment about a hero photo and follow the
   two-line instruction there.
3. In `index.html`, add the schema.org `"image"` line noted in the JSON-LD comment
   at the top of the file.

---

## How to push a change live

The GitHub repo and Pages are already set up, so this is a two-command update from here on:

```bash
git add .
git commit -m "Describe what changed"
git push
```

The live site updates within about a minute.

**If you're setting this up fresh on a new machine** (repo doesn't exist locally yet):
```bash
git clone https://github.com/chopstrumpet/chopstrumpet.github.io.git
cd chopstrumpet.github.io
# edit files, then:
git add .
git commit -m "Update site"
git push
```

---

## Adding a custom domain later (optional)

The free `github.io` URL works forever. If you later want a custom domain (e.g.
`samtschopp.com`, ~$10-15/year from a registrar like Namecheap):

1. Buy the domain.
2. In this folder, create a file named `CNAME` (no extension) containing just the
   domain, e.g. `samtschopp.com`. Add a `!/CNAME` line to `.gitignore` so it publishes,
   then commit and push it.
3. In your registrar's DNS settings, point the domain at GitHub Pages (GitHub's
   **Settings → Pages** screen shows the exact records to add).
4. Back on **Settings → Pages**, enter the custom domain and enable **Enforce HTTPS**.

This is a non-breaking add-on; nothing about the site needs to change to support it.
> Note: a custom domain must be renewed yearly. If it lapses, the site falls back to
> the `github.io` URL, which never expires.

---

## Notes

- **No analytics or tracking** of any kind. This is intentional: please don't add
  Google Analytics, Meta Pixel, or similar.
- **No backend.** Contact is a plain `mailto:`/`tel:` link: nothing to maintain,
  nothing to break.
- The **Gear** page is a deliberate exception to "keep it minimal": it exists because
  of a real sponsorship (KraftGeek), which is exactly the kind of thing worth a page.
  Resist adding others (discography, press kit, blog) without a similar real reason.
