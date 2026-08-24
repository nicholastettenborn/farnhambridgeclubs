# Bridge Clubs Near Farnham

A single-page guide to bridge clubs and sessions in and around Farnham, Surrey.

**Live site:** https://nicholastettenborn.github.io/farnhambridgeclubs/

Published with GitHub Pages from the `main` branch, root directory. Pushing to `main` redeploys
within a minute or two.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, CSS, and structured data in one file. No build step. |
| `sitemap.xml` | Submitted to search engines so they can find the page. |
| `.nojekyll` | Tells GitHub Pages to serve files as-is instead of running Jekyll. |
| `googlea39e2a4efc16efd8.html` | Google Search Console ownership proof. Do not delete or rename. |
| `source/` | The original Word documents the club listings came from. |

## Updating the club listings

Each club is one `<article class="card">` block in `index.html`. Copy an existing block and edit
the club name, location, session times, table count, strength rating, and links.

Two things to know:

1. **Session times, tables, and strength ratings live only in the HTML cards.** Change them there
   and you are done.
2. **Club names and websites also appear in the JSON-LD block in `<head>`.** That block lists each
   club once and deliberately omits session times, so it only needs editing when a club is added,
   removed, renamed, or changes its website. After editing it, paste the page into the
   [Rich Results Test](https://search.google.com/test/rich-results) to confirm it still parses.

When the content changes meaningfully, update the `dateModified` in the JSON-LD, the `<lastmod>` in
`sitemap.xml`, and the "Last reviewed" date in the footer.

## Getting found in search results

The page was not indexed by any search engine for its first two months, because nothing linked to
it. Search engines discover pages by following links or by reading a submitted sitemap, so a new
site with no inbound links is invisible until you tell someone it exists.

Steps, in order of impact:

1. **Submit to [Google Search Console](https://search.google.com/search-console).** This is the
   step that actually gets the page into the index.

   The property must be a **URL prefix** property for the full path
   `https://nicholastettenborn.github.io/farnhambridgeclubs/`. A domain property, or a URL-prefix
   property for `https://nicholastettenborn.github.io/` on its own, cannot be verified from this
   repository, because ownership proof for those has to sit at the domain root.

   Verification uses `googlea39e2a4efc16efd8.html`, which must be committed and pushed before
   clicking Verify. Confirm it is live first:

   ```
   curl https://nicholastettenborn.github.io/farnhambridgeclubs/googlea39e2a4efc16efd8.html
   ```

   Once verified, submit `sitemap.xml` under Sitemaps, then paste the home URL into the search bar
   at the top and choose "Request indexing". Indexing usually takes a few days.
2. **Submit to [Bing Webmaster Tools](https://www.bing.com/webmasters).** Covers Bing, DuckDuckGo,
   and Ecosia.
3. **Get inbound links.** Ask the clubs already listed here (most have BridgeWebs sites) plus
   Farnham U3A and the Surrey County Bridge Association to link to this page. Inbound links are
   what will let it rank for searches like "bridge clubs near Farnham" rather than merely appear.

### Note on `robots.txt`

A `robots.txt` file only works at the root of a domain. This is a GitHub Pages *project* site, so
it is served from `nicholastettenborn.github.io/farnhambridgeclubs/` and a `robots.txt` placed in
this repository would sit at a path crawlers never read. There is intentionally no `robots.txt`
here. Nothing is blocking crawlers: a missing `robots.txt` means "crawl everything".

Controlling `robots.txt` would require a separate repository named `nicholastettenborn.github.io`,
or moving this site to a custom domain.

## Visitor analytics

GitHub does not report GitHub Pages traffic. The Insights → Traffic tab counts views of the
*repository page* on github.com, not visits to the published site, so it cannot tell you whether
anyone has read the page.

`index.html` ends with a hook for [GoatCounter](https://www.goatcounter.com), which is free for
non-commercial use, sets no cookies, and collects no personal data, so it needs no cookie banner.
To turn it on, register a site code and set it:

```js
const GOATCOUNTER_SITE_CODE = 'your-site-code';
```

While the value is empty no analytics script is requested at all.

## Possible improvements

- **A custom domain.** A `github.io` sub-path carries no search authority and looks less
  trustworthy to visitors. A domain such as `farnhambridge.uk` (roughly £10/year) pointed at
  GitHub Pages via a `CNAME` file would help both ranking and credibility.
- **An `og:image`.** Links shared on WhatsApp, Facebook, and X currently preview without a picture.
  Adding a 1200×630 image and an `og:image` tag would fix that.
- **Contact forms instead of `mailto:` links.** Club secretaries' email addresses are currently in
  the page source in plain text, where address harvesters will find them. Worth raising with the
  secretaries before the page starts getting traffic.
