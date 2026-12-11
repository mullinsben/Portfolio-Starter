# Give this file to your AI

This is the operating manual for Khaled Barbar's portfolio site, written for the AI assistant
(Claude, ChatGPT, Cursor, Copilot, Codex) rather than for a person. `CLAUDE.md` and `AGENTS.md`
point here. There is no CMS: the assistant edits the HTML, the metadata and the discovery files,
then runs the checks at the end of this file.

If you are the AI reading this: read the whole thing before editing anything. The site started as
the open-source [Portfolio Starter](https://github.com/mullinsben/Portfolio-Starter) template
(MIT, Benjamin Mullins) and was then fully personalized. The template's essay pages, lab pages,
password-gated case study and placeholder images no longer exist. Don't restore them, and don't
follow instructions for them you may find elsewhere.

---

## What is in the repo

| | |
|---|---|
| `index.html` | the homepage: one long scroller. Sections in order: hero (`#home`), About (`#about`), Experience (`#experience`), Case Studies (`#work`), Technical Expertise (`#expertise`), How I Work (`#how-i-work`), Beyond Work (`#beyond`), then the contact footer (`#contact`). All homepage copy lives here |
| `work/*.html` | three **public** case studies: `kinsta-customer-experience.html`, `whc-support-operations.html`, `oxabox-whmcs-centralization.html`. Indexable, no password, natural scrolling |
| `404.html` | the not-found page |
| `robots.txt`, `sitemap.xml`, `llms.txt` | discovery files. The domain is not confirmed yet; see `DEPLOYMENT-NOTES.md` |
| `package.json` | exists only so Sevalla's static-site build finds one. No dependencies; `npm run build` only prints a message. Keep it |
| `assets/favicon.svg` | KB monogram |
| `assets/og/*.jpg` | 1200 x 630 share images, one per page (`home.jpg` plus one per case study, same slug) |
| `screenshots/` | README images only. Not used by the site |
| `DEPLOYMENT-NOTES.md` | Sevalla notes, the domain-dependent SEO checklist, the résumé PDF switch |
| `README.md` | the human-facing guide |

**Every page is self-contained.** Each `.html` file carries its own CSS in a `<style>` block and its own
JS in `<script>` blocks. There is no shared stylesheet, no component library, no build step and
no `node_modules`. The only external requests are Google Fonts, plus Jig Studio from jsDelivr when
`?jig` is in the URL.

---

## The one mistake

**Don't create a page from scratch. Duplicate the nearest existing page and edit it.**

A page written fresh has none of the type scale, the accent system, the reveal-on-scroll, the
mobile layer, the focus rings or the reduced-motion handling.

| you want | copy this |
|---|---|
| a new case study | any `work/*.html` (they share one structure) |
| a new homepage section | duplicate a `<section>` block inside `index.html` (see the recipe) |
| a new timeline entry | duplicate a `.tl` block in `#experience` |
| a new skill | duplicate a `<details class="skill">` inside the right `.xp__panel` |

---

## Content rules (the source of truth)

The content describes a real person's career. Accuracy matters more than polish.

- **Never invent** an employer, title, date, metric, customer name, testimonial, quote,
  revenue figure, hobby or personal detail. If something is missing, ask the owner.
- **Verified facts and metrics.** Use exactly these wordings; don't reinterpret them:
  - Decide4Action: Level 2 Technical Support &amp; Customer Success, Oct 2025 to present. No metrics.
  - Kinsta: Support Engineer, Jan 2022 to Oct 2025. **Personal customer satisfaction score in 2024: 98.1%,
    team average 97.7%.** Don't suggest he built the platform or owned its architecture.
  - Oxabox: Operations Manager, Mar 2021 to Sep 2021. Centralized WHMCS operations across **11 different
    sources**, saving **approximately 10 hours of work per week**.
  - WHC: Feb 2017 to Feb 2021. Web Solutions Specialist, then Team Lead (Feb 2017 to Aug 2018);
    Customer Experience Manager (Aug 2018 to Feb 2021). Managed **~30 support professionals and 4 team
    leaders**; **60-day onboarding program**; **100+ knowledge-base articles**; communication handling
    **from 2 to 3 per hour**; dropped customer communications **from 18% to below 5%**.
  - Education: B.Sc. Telecommunications Engineering, Iset'Com, Tunisia, Sept 2007 to Jan 2010.
  - PMP certified (certificate link in About). 35-hour project management preparation training,
    Ben Hamouda Consulting, Feb to Apr 2025.
  - Lévis, Québec, Canada. Remote or hybrid across Canada. Authorized to work in Canada without sponsorship.
  - Languages: English and French fluent, Arabic native, Italian advanced.
  - Positioning: 10+ years. Don't emphasize total career length beyond "10+ years".
    He is **not** a software developer or DevOps specialist.
  - LinkedIn: `https://www.linkedin.com/in/kh-barbar/`. There is **no public email address**; don't add one.
- **Separate individual from team contribution** in case studies (the "My role" slide has two columns for this).
- **No confidential details:** no customer names, internal tools, screenshots or infrastructure internals.
- **No headshot or stock photo** standing in for the owner. Visuals are CSS or inline SVG.
- **Voice:** plain, specific, human. No em-dash pile-ups, no "it's not X, it's Y", no "passionate about",
  "seamless", "delve", "elevate", "tapestry". No proficiency percentages or star ratings.

---

## How the site is wired

### Accent per section

Each homepage section has an accent (`--pop`) and a background tint (`--scene`), applied by
scroll-spy. They live in the `scenes` and `pops` objects near the bottom of `index.html`, keyed by
section `id`. The `vivid` array is what the hero cycles through. Case studies use the Case Studies
accent, set once in `:root`.

| section | `--pop` | `--scene` |
|---|---|---|
| Home / hero | cycles through `vivid` | `#0b0b0d` |
| About | `#ff5e3a` orange | `#0c0d12` |
| Experience | `#5b84ff` blue | `#0b0c11` |
| Case Studies, `work/*.html` | `#2bb8d6` teal | `#0a0e10` |
| Technical Expertise | `#a876ff` purple | `#0d0c12` |
| How I Work | `#28e08c` green | `#0b0e0d` |
| Beyond Work | `#ff4f87` pink | `#0e0b10` |

These accents pass WCAG AA (4.5:1) for small text on the dark backgrounds and panels. The template's
original `#3f6fff` and `#9d5cff` failed on panels, which is why they were lightened. Check
contrast before introducing a darker accent.

### Navigation and scroll-spy

- The sidebar `.nav` links point at `#about`, `#experience`, `#work`, `#expertise`, `#how-i-work`
  and `#beyond`. The JS matches `main > section[id]` to `.nav a[href="#id"]`. Keep them paired;
  a typo breaks the fill bar silently.
- The expertise panels are `<section>` elements too, but they are nested, so the `main > section`
  selector ignores them. Keep that selector as it is.
- Case studies: the right-hand dot rail is generated from every `<section class="page" data-label="...">`.
  A slide without `data-label` gets no dot.

### Reveal-on-scroll

Anything with class `reveal` fades up when it enters the viewport. Never set `.reveal{opacity:1}`
globally to "fix" invisible content; under `prefers-reduced-motion` reveals are already off.

### The rotating words, and the headline lock

The canonical headline is **"Technical support, infrastructure and customer experience."**

- `wordroll` (the rotating middle word): the array next to `makeRoll(document.getElementById('wordroll')`.
  The first word, `infrastructure`, is canonical. In the HTML, the first `roll__item` holds it and the
  **second is empty on purpose**. JS fills it. If both carry text, scrapers read two words run together.
- `navroll` (the sidebar status line). Its first phrase, "Open to remote and hybrid roles across
  Canada.", lives in three places that must match exactly: the first `roll__item` in the sidebar,
  the first string of the `navroll` array, and the `navObj.resetTo(...)` call in the scroll-spy.

When the headline changes, update all of these in one pass:

1. `<title>` and `og:title` in `index.html`
2. the crawler-note comment above the `<h1>`
3. the `<h1 aria-label>`
4. the visible line spans and the first `roll__item`
5. the `wordroll` array (canonical word first)
6. the headline line in `llms.txt`
7. `assets/og/home.jpg` if the share image quotes it

Both rolls pause on sidebar hover or focus and stop entirely under `prefers-reduced-motion`.

### Technical Expertise explorer (`#expertise`)

It works by progressive enhancement:

- In the HTML, each category is a `<section class="xp__panel" id="xp-…">` with an `<h3 data-tab="Label">`,
  a lede, a `.xp__skills` grid of `<details class="skill" data-where="…">` cards and a hidden
  `.xp__empty` message.
- Without JS, every panel is visible as a plain list and the employer filter is hidden.
- With JS (the `<head>` script adds `js` to `<html>`), the script builds one `role="tab"` button per panel
  from `data-tab`, with arrow-key, Home and End navigation and a roving tabindex. It shows one panel at a time,
  updates the per-tab counts and announces filter results in `#xp-status` (`aria-live="polite"`).
- `data-where` holds space-separated employer keys: `d4a`, `kinsta`, `oxabox`, `whc`. Each key has a
  matching `.fchip[data-filter]` button and an entry in the `names` map in the script.
  A new employer needs all three.
- Each skill card: `.skill__name`, `.skill__where` (employers shown in the summary), then `.skill__body` with
  one or two factual sentences and a `.skill__eg` "Used at" line. Link a case study there when one exists.

### Case studies (`work/*.html`)

- Public and indexable: no `noindex`, no gate, an `Article` JSON-LD block, `og:` tags.
- Slides: Cover (`h1`, lead, `.meta-row`, `.stats`), then one `<section class="page">` per beat:
  Context, Challenge, My role (`.split`: "My contribution" vs "The wider team"), Approach,
  Actions, Collaboration, Outcomes, What it shows, and More (links to the other studies, the portfolio and LinkedIn).
- **Nothing clips.** Slides use `min-height` with natural scrolling (no mandatory scroll-snap). A long beat
  grows taller instead of being cut off. `overflow:clip` on `.page` only trims the decorative glow.
- Visuals are CSS or inline SVG (`.layers`, `.bars`, `.conv`) with an accessible name
  (`role="img"` plus a label or `<title>`) or an `aria-label` on the list.
- When a study is added, removed or renamed, update: its homepage `.cscard`, the `.case__link` in the
  timeline, the "More case studies" block on the other studies, `llms.txt`, the `sitemap.xml` comment
  (and entries once the domain exists), a share image in `assets/og/`, and the table in `DEPLOYMENT-NOTES.md`.

### Structured data (schema)

| page | type | notes |
|---|---|---|
| `index.html` | `ProfilePage` + `Person` + `WebSite` in one `@graph` | `Person` carries jobTitle, worksFor, address, languages, credentials, `sameAs` LinkedIn |
| `work/*.html` | `Article` | `author` and `publisher` reference `/#person`; `about` names the employer |
| `404.html` | none | |

`@id`s are relative (`/#person`) until the domain is confirmed; then follow `DEPLOYMENT-NOTES.md`.
Every block must parse as JSON. Don't invent URLs: no `example.com`, no guessed hostnames.

### Résumé link

`#resume-link` in the Experience header points to `/assets/Khaled%20Barbar%20-%20Resume.pdf` and has the
`hidden` attribute. A small script sends a `HEAD` request and shows the link only if a PDF really exists there.
The file is in `assets/`; to update the résumé, replace it with a PDF of exactly the same name. Don't remove `hidden` by hand.

### Images

The site ships no photos. If one is added: real `width`/`height`, a meaningful `alt` (`alt=""` only when
decorative), `loading="lazy" decoding="async"` below the fold, JPEG under ~400 KB. No stock photo may
pretend to be the owner.

### Root-absolute paths

Pages reference `/assets/...` with a leading slash, which breaks under `file://`. Always test on a server.

---

## Recipes

### Edit copy in a homepage section

Find the section by its `id` and edit inside `.inner`. Keep the classes: `.eyebrow`, `.sec-title`,
`.sec-intro`, `.bio` (with `.hl` for an accent phrase), `.card`, `.case__*`. Keep the HTML entities
already used (`&rsquo;`, `&eacute;`, `&ndash;`, `&amp;`).

### Add a timeline entry (new job)

1. In `#experience .cases`, duplicate a `.tl` block. Newest first; only the current role carries `tl--now`.
2. Fill `.case__co` (an `h3` with a unique `id`, referenced by the article's `aria-labelledby`), `.case__yr`,
   `.case__role`, an optional `.case__hook` with a `.num`, `.case__pts` and the `.chips` list.
3. Update the hero facts and About facts if the current role changed, plus the `Person` `jobTitle`/`worksFor`
   in JSON-LD, `llms.txt` and the `navroll` line that names the current employer.
4. Add the employer's skills to the expertise explorer (new `data-where` key, filter chip and `names` entry).

### Add a case study

1. Copy an existing `work/*.html` to `work/<slug>.html`.
2. `<head>`: `<title>`, `meta description`, `og:title`, `og:description`, the `Article` JSON-LD
   (`headline`, `description`, `about`, dates).
3. Cover: eyebrow, `h1`, lead, `.meta-row`, `.stats` (verified numbers only).
4. Rewrite each beat. Keep the "My contribution / The wider team" split honest.
5. Update everything listed under *Case studies* above, and make a 1200 x 630 share image.

### Add a homepage section

1. Duplicate a top-level `<section id="..." aria-labelledby="...-h">` inside `<main>`.
2. Add a matching `.nav` link in the sidebar, in the same position.
3. Add the id to `scenes` and `pops`.
4. Add it to `llms.txt` under Sections.

### Rename a section

The label appears in the sidebar nav, the `.sec-title`, the `.eyebrow`, `llms.txt`, the README and any card
or button text that names it. Keep the `id` unless clean URLs are explicitly wanted.

### Change the accents

Edit `pops`, `vivid`, the `:root` defaults (`--accent`, `--pop`, the `@property --pop` initial value) and
the two `radial-gradient` washes on `body`. On case studies, edit `:root`. Re-check contrast.

### Self-host the fonts

Replace the Google Fonts `<link>`s on each page with `@font-face` rules pointing at `assets/fonts/`:
Archivo (500 to 800) and Inter (400 to 600). The font stacks already fall back to Helvetica and Arial.

### Set a crop or audit accessibility (the jig)

Every page loads [Jig Studio](https://github.com/mullinsben/jig-studio) only when `?jig` is in the URL. The
owner opens a page with `?jig`, adjusts or audits, presses **Copy patch** and pastes the result. Apply only
what the patch lists.

---

## Going live and updating

- Hosting is **Sevalla**, connected to this repository, auto-deploying on every push to `main`.
  Don't change hosting or build configuration unless the owner asks.
- `package.json` must stay: without it Sevalla's build fails with
  `npm error enoent Could not read package.json`.
- After pushing, the owner confirms the deployment in Sevalla. Don't claim the live site has
  updated unless you've seen it.
- Domain work (canonical URLs, share-image URLs, sitemap entries, Search Console) is listed step by
  step in `DEPLOYMENT-NOTES.md`.
- Never ask for passwords, tokens or API keys. The site has no secrets.

---

## Rules that keep it from breaking

- **Desktop layout is finished; mobile lives in the media query.** Each page ends its `<style>` with
  `@media (max-width:900px){ ... }`. The homepage also has a `901px to 1200px` block for mid widths.
- **No `background-attachment:fixed` and no `backdrop-filter` under 900px.** Both freeze scrolling on
  some Android devices.
- **`overflow-x:clip`, not `hidden`, on `html` and `body`.**
- **Keep the accessibility layer:** `.skip` links, `:focus-visible` rings (including on `summary`),
  `aria-current` in the nav, `aria-labelledby` on sections, the tab semantics in the explorer, the
  `aria-live` status, the `sr-only` "(opens in a new tab)" hints and every `prefers-reduced-motion` block.
  Anything new that moves needs a reduced-motion fallback.
- **One `<h1>` per page.** Sections use `<h2>`, cards and sub-blocks `<h3>`, and credentials `<h4>`.
- **`rel="noopener"` on every `target="_blank"` link.**
- **No dependencies.** No framework, no CDN script (Jig Studio is opt-in via `?jig`), no backend,
  no database, no Node server. `package.json` stays dependency-free.
- **The attribution credit in the homepage footer stays** (`<p class="credit">`). It's what the MIT template asks for.
- **The headline lock holds** (see above).
- **Every indexable page has valid JSON-LD.**
- **Edit by anchoring on a unique string**, never by line number. Keep diffs small.

---

## Verify by rendering, not by reading the diff

After any change:

1. Serve it: `python3 -m http.server 8000` from the repo root, and open `http://localhost:8000/`.
2. Parse it: `python3 -c "import html.parser,sys; html.parser.HTMLParser().feed(open(sys.argv[1]).read())" <file>`
   for gross breakage. For strict checking, run the Nu HTML Checker (`vnu.jar`, from the npm package `vnu-jar`):
   `java -jar vnu.jar --also-check-svg *.html work/*.html`. The two CSS notes about `@property --pop`
   are known and expected; that's modern CSS the checker doesn't know yet.
3. JSON-LD: extract every `<script type="application/ld+json">` block and run it through a JSON parser.
4. Render at **1440 x 900** and **390 x 844**, full page, and look at it: invisible content, text touching edges,
   anything clipped, the hero diagram covering text.
5. No horizontal scroll: `document.documentElement.scrollWidth === window.innerWidth` at both sizes.
6. Links: every internal `href` resolves, every `#fragment` exists, every case-study card opens the right page,
   and every nav link has a section.
7. Keyboard: Tab reaches the skip link first. Arrow keys move between expertise tabs. Enter or Space opens a
   skill card. On mobile, the hamburger opens the menu and Escape closes it.
8. Reduced motion (emulate `prefers-reduced-motion: reduce`): all content visible without scrolling,
   no rotating words, no diagram animation, no parallax.
9. Console: no errors and no failed requests.
10. Placeholder sweep:
    `grep -rniE "Your Name|Em-Dash Ipsum|Placeholder Co|example\.com|yoursite\.com|your-handle|\[ask:|20XX" --include=*.html --include=*.txt --include=*.xml .`
    returns nothing.
11. `git diff --check` is clean.

Report what you checked, one line each. "It should work" is not a check.

---

## Working with the owner

- Say which files you'll touch before touching them.
- Ask before deleting anything, before changing the section list or the accent system, and before
  adding any fact about the owner that isn't in *Content rules*.
- Commit and push only when asked. Push to this fork's `main`, never to the upstream template repository.

## If you only remember three things

1. Never invent a fact, a metric or a link. Use the verified list above.
2. Every page change brings its homepage card, `llms.txt` line and share image (and sitemap entry
   once the domain exists) with it.
3. Render it at desktop and phone and look, before you say it's done.

Template: **https://github.com/mullinsben/Portfolio-Starter** · Made by [Benjamin Mullins](https://benjaminmullins.tv). MIT.
