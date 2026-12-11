# Deployment notes

The site is static HTML, CSS and JavaScript. There is no build step, no framework and no
runtime server. It is hosted on Sevalla, which deploys automatically when `main` is pushed.

## Sevalla

- `package.json` exists only so Sevalla's Node-based static-site build can find one
  (it previously failed with `npm error enoent Could not read package.json`).
  It has no dependencies. `npm run build` just prints a message; there is nothing to build.
- Publish directory: the repository root (where `index.html` is).
- Hosting and build settings in Sevalla were not changed as part of the portfolio update.
- After a push, check the deployment in the Sevalla dashboard before assuming the live
  site has changed. A deployment that is still running shows the old content.

## Domain-dependent SEO tasks (to do once the public URL is confirmed)

No public site URL was found in the repository, so nothing below was filled in. Placeholder
domains (`example.com`, `yoursite.com`) were removed rather than replaced with a guess.
Once the real URL is known (for example the Sevalla URL or a custom domain), replace
`https://YOUR-DOMAIN` below with it, without a trailing slash.

1. **Canonical, `og:url`, `og:image` and `twitter:image`.** Add to the `<head>` of each page,
   next to the existing `og:` tags. The share images already exist (1200 x 630):

   | page | canonical / og:url | og:image |
   |---|---|---|
   | `index.html` | `https://YOUR-DOMAIN/` | `https://YOUR-DOMAIN/assets/og/home.jpg` |
   | `work/kinsta-customer-experience.html` | `https://YOUR-DOMAIN/work/kinsta-customer-experience` | `https://YOUR-DOMAIN/assets/og/kinsta-customer-experience.jpg` |
   | `work/whc-support-operations.html` | `https://YOUR-DOMAIN/work/whc-support-operations` | `https://YOUR-DOMAIN/assets/og/whc-support-operations.jpg` |
   | `work/oxabox-whmcs-centralization.html` | `https://YOUR-DOMAIN/work/oxabox-whmcs-centralization` | `https://YOUR-DOMAIN/assets/og/oxabox-whmcs-centralization.jpg` |

   ```html
   <link rel="canonical" href="https://YOUR-DOMAIN/">
   <meta property="og:url" content="https://YOUR-DOMAIN/">
   <meta property="og:image" content="https://YOUR-DOMAIN/assets/og/home.jpg">
   <meta name="twitter:image" content="https://YOUR-DOMAIN/assets/og/home.jpg">
   ```
   Change `twitter:card` from `summary` to `summary_large_image` once an image is set.
   Check first whether the host serves the case studies without `.html` (clean URLs).
   If it doesn't, use the `.html` form in the canonical URLs and the sitemap.

2. **JSON-LD.** The `@id` values are relative (`/#person`, `/#website`), which is valid.
   Once the domain is known, make them absolute (`https://YOUR-DOMAIN/#person`) on every page,
   and add `"url": "https://YOUR-DOMAIN/"` to the `Person` and `WebSite` nodes in `index.html`.
   On each case study, add `"url"`, `"mainEntityOfPage"` and `"image"` to the `Article` block.

3. **`sitemap.xml`.** It is intentionally empty but valid. Add one `<url>` per indexable page,
   using the four paths listed in the file's comment, with `<lastmod>` set to the last change date.

4. **`robots.txt`.** Uncomment the `Sitemap:` line and set the domain.

5. **`llms.txt`.** Optionally add the domain to the title line.

6. **Search Console.** Verify the domain and submit `https://YOUR-DOMAIN/sitemap.xml`.

7. **Share cards.** Check the homepage and one case study in LinkedIn Post Inspector.

## Résumé PDF

The homepage has a "Full résumé (PDF)" button in the Experience section that points to
`/assets/Khaled Barbar - Resume.pdf` (URL-encoded as `/assets/Khaled%20Barbar%20-%20Resume.pdf`).
A small script checks that the PDF really exists before showing the button, so visitors never
see a broken link. If the file is ever renamed or removed, the button hides itself; to replace the
résumé, upload the new PDF with exactly the same name and push.

The template's placeholder `assets/resume.pdf` was removed.

## Analytics

No analytics snippet is installed. To add one, paste it at the `<!-- ===== Analytics` marker
in the `<head>` of every page (`index.html`, the three case studies, `404.html`).
