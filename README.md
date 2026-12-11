# Khaled Barbar · Professional portfolio

Technical Support &amp; Customer Success · Cloud &amp; Hosting Infrastructure · Technical Operations &amp; Team Leadership.

![Homepage](screenshots/home.jpg)

A personal portfolio site: a single-page homepage plus three public case studies. Every page is
hand-written static HTML with its own CSS and JavaScript. There is no build step, no framework
and no runtime dependency. It is built on [Portfolio Starter](https://github.com/mullinsben/Portfolio-Starter)
by Benjamin Mullins (MIT).

## What's inside

```
.
├── index.html                          # Home: hero, About, Experience, Case Studies,
│                                       #   Technical Expertise (interactive explorer), How I Work, Beyond Work
├── work/
│   ├── kinsta-customer-experience.html # Case study: Kinsta (Support Engineer)
│   ├── whc-support-operations.html     # Case study: WHC (Specialist → Team Lead → CX Manager)
│   └── oxabox-whmcs-centralization.html# Case study: Oxabox (Operations Manager)
├── 404.html
├── robots.txt · sitemap.xml · llms.txt # discovery files (see DEPLOYMENT-NOTES.md for the domain step)
├── package.json                        # for Sevalla's static-site build only; no dependencies
├── assets/
│   ├── favicon.svg                     # KB monogram
│   └── og/                             # 1200 x 630 share images, one per page
├── screenshots/                        # images for this README only
├── GIVE-THIS-TO-YOUR-AI.md             # operating manual for AI assistants (CLAUDE.md / AGENTS.md point here)
└── DEPLOYMENT-NOTES.md                 # Sevalla, domain-dependent SEO tasks, résumé PDF
```

<table>
  <tr>
    <td width="50%"><img src="screenshots/expertise.jpg" alt="Technical Expertise explorer with category tabs, employer filter and expandable skill cards"><br><sub><b>Technical Expertise</b>: category tabs, an employer filter and expandable skill cards.</sub></td>
    <td width="50%"><img src="screenshots/case-study.jpg" alt="Kinsta case study cover with customer satisfaction figures"><br><sub><b>Case studies</b>: public, scrolling slide-style pages with a section rail.</sub></td>
  </tr>
</table>

<img src="screenshots/mobile-home.jpg" alt="Homepage on a phone" width="240">

## Run it locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Serve the site rather than opening the files directly,
because the pages use root-absolute paths such as `/assets/favicon.svg`.

## Deploy

The site is connected to Sevalla and deploys on every push to `main`. `package.json` is there
only so Sevalla's build can find one; `npm run build` has nothing to build. Domain-dependent SEO
(canonical URLs, share-image URLs, sitemap entries) is listed in [DEPLOYMENT-NOTES.md](DEPLOYMENT-NOTES.md).

## Editing with an AI assistant

Read (or paste) [`GIVE-THIS-TO-YOUR-AI.md`](GIVE-THIS-TO-YOUR-AI.md) first. It describes how each
page is wired, the content rules (no invented metrics, no confidential details) and the checks to run
before a change is done.

## Accessibility and performance

Skip links, visible focus rings, `aria-current` in the navigation, keyboard-operable tabs and
expandable cards, a polite live region for the expertise filter, and `prefers-reduced-motion`
support are built in. On screens under 900px the fixed background and `backdrop-filter`
blur are switched off, because both can freeze scrolling on some Android devices.

## Credits and licence

- Template: [Portfolio Starter](https://github.com/mullinsben/Portfolio-Starter) by
  [Benjamin Mullins](https://benjaminmullins.tv), MIT. The credit line in the homepage footer stays.
- Fonts: [Archivo](https://fonts.google.com/specimen/Archivo) and [Inter](https://fonts.google.com/specimen/Inter) via Google Fonts (Open Font License).
- [MIT](LICENSE).
