# strategicairportsolutions.com: notes for Claude

This is the one-page website for **Les Cappetta** and his firm **Strategic Airport Solutions, LLC
(SAS, LLC)**. Its job is credibility: press, city officials and airport staff should leave sure he
is a serious, experienced advisor. Keep it concise, simple and polished.

## What is here

| File | What it is |
|------|------------|
| `index.html` | The whole site: content, styles (in `<style>`) and search metadata (in `<head>`) |
| `img/les-cappetta.jpg` | Headshot (250×343), a stand-in from his ACI-NA page until Les sends a full-size one |
| `img/og.jpg` | The 1200×630 image shown when the link is shared |
| `favicon.svg` | The LC monogram in the browser tab |
| `404.html` | Page-not-found screen |
| `robots.txt`, `sitemap.xml` | Tell search engines to index the site |
| `CNAME` | `strategicairportsolutions.com`, the custom domain for GitHub Pages |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

There is no build step and no framework. Edit the HTML, commit, push to `main`, and GitHub Pages
publishes it in about a minute. To preview locally: `python3 -m http.server 3131`, then open
http://localhost:3131.

## Hosting

- The site's address is **strategicairportsolutions.com** (moved from lescappetta.com on 2026-12-01).
  **lescappetta.com** (in gratefulstrings88's Namecheap since 2026-12-01) forwards visitors here.
  It is served by GitHub Pages from the repo `gratefulstrings88/lescappetta-site`, whose
  `index.html` and `404.html` are a forwarding page (instant refresh, canonical link and
  `noindex`), so `https://lescappetta.com` keeps its padlock. Namecheap's own URL redirect was
  not used because it doesn't handle `https://`. The old site is in that repo's history (9b01919).
  Its DNS uses the same GitHub A/AAAA records, with `www` → `gratefulstrings88.github.io`, and
  Namecheap email-forwarding MX/SPF records (no forwarders are defined).
- **GitHub Pages**, from the `main` branch, with custom domain `strategicairportsolutions.com` and
  **Enforce HTTPS** turned on.
- **DNS at Namecheap** for strategicairportsolutions.com:
  - A records on `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
  - AAAA records on `@`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`,
    `2606:50c0:8003::153`
  - CNAME `www` → `<github-username>.github.io` (the account that owns the repo)
  - Leave the Google Workspace email records (MX, and any SPF/DKIM TXT) alone.
- If the repo moves to another GitHub account, change the `www` CNAME to that account's
  `github.io`. Then in the repo's Settings › Pages, save the custom domain again so GitHub issues
  the HTTPS certificate. If no certificate arrives within a few minutes, clear the custom domain,
  save, enter it again and save.

## House style (Les's choices)

- Headlines in Title Case. Short words such as "and", "to", "in" and "of" stay lowercase.
- No periods at the end of the short text under the grid headings ("Strategic Planning",
  "Who We Advise" cards and the like). Full paragraphs keep theirs.
- "ACI-NA" is written with a non-breaking hyphen (`ACI&#8209;NA`) so it never splits across lines.
- Don't name any prospective client, partner or deal on the site. Les asked for that.
- Every claim on the page comes from Les. Don't add facts, numbers or quotes he hasn't given.
- Photos are free Unsplash photos loaded from `images.unsplash.com`. Their ids are in `README.md`.
  Photos should read clearly as airports, airport dining or airport retail.

## Keep in step

The email and phone appear in two places: the **Contact** section and the JSON-LD block in
`<head>`. Change both together. The page title, description and share text are also in `<head>`.
If the site gets more pages, add each one to `sitemap.xml`.

## Done (2026-12-01)

- **Google Search Console:** domain property `strategicairportsolutions.com` verified (TXT record
  in Namecheap) under gratefulstrings88's Google account, sitemap submitted, home page indexing
  requested.
- **Email:** `Les.Cappetta@strategicairportsolutions.com` on Google Workspace, tested both ways.
- **Handoff from Cyrus:** lescappetta.com domain and `lescappetta-site` repo now belong to
  gratefulstrings88.

## Still open

- **Headshot:** replace `img/les-cappetta.jpg` with a full-size photo from Les. Keep the
  filename, or update the `<img>` and the JSON-LD `image`.
