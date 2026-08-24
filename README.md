# Bridge Clubs Near Farnham

A single-page guide to bridge clubs and sessions in and around Farnham, Surrey.

**Live site:** https://www.farnhambridgeclubs.org.uk/

## Hosting

The site is hosted on Vercel, deployed from the `main` branch of this repository. Pushing to `main`
redeploys within a minute or two.

Three addresses reach it, and only one is canonical:

| URL | Role |
| --- | --- |
| https://www.farnhambridgeclubs.org.uk/ | **Canonical.** The address to share and print. |
| https://farnhambridgeclubs.vercel.app/ | Vercel's default deployment URL. |
| https://nicholastettenborn.github.io/farnhambridgeclubs/ | Legacy GitHub Pages copy. |

All three serve identical HTML from the same repository, and that HTML names the `www` custom
domain as canonical, so search engines index it and ignore the other two. The duplicates are
therefore harmless. Disabling GitHub Pages under Settings → Pages → Source → None would remove one
of them if you prefer fewer addresses in circulation; nothing depends on it.

### DNS

Registered at Namecheap, DNS managed by Namecheap BasicDNS.

| Type | Host | Value |
| --- | --- | --- |
| CNAME | `www` | `9d39e10c13a4c8d7.vercel-dns-017.com` |
| A | `@` | the IP shown on the Vercel project's domain card |

The CNAME target is specific to this Vercel project. The generic `cname.vercel-dns.com` and
`76.76.21.21` values found in older guides still work but are not what this project was assigned,
so always read the current values off the domain card in Vercel rather than copying them from
documentation.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole site: markup, CSS, and structured data in one file. No build step. |
| `sitemap.xml` | Submitted to search engines so they can find the page. |
| `robots.txt` | Allows all crawlers and points them at the sitemap. |
| `googlea39e2a4efc16efd8.html` | Google Search Console ownership proof. Do not delete or rename. |
| `BingSiteAuth.xml` | Bing Webmaster Tools ownership proof. Do not delete or rename. |
| `.nojekyll` | Stops GitHub Pages running Jekyll. Ignored by Vercel. |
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

### If the site URL ever changes again

Moving to a custom domain means updating the canonical URL in five places. Search `index.html` for
the current domain to find all of them:

- the `canonical` link tag
- the `og:url` meta tag
- three `@id` values plus two `url` values in the JSON-LD block

Then update `<loc>` in `sitemap.xml` and the `Sitemap:` line in `robots.txt`, and add the new
property in Google Search Console and Bing Webmaster Tools.

## Getting found in search results

The page was not indexed by any search engine for its first two months, because nothing linked to
it. Search engines discover pages by following links or by reading a submitted sitemap, so a new
site with no inbound links is invisible until you tell someone it exists.

Steps, in order of impact:

1. **Submit to [Google Search Console](https://search.google.com/search-console).** This is the
   step that actually gets the page into the index.

   Add a **URL prefix** property for `https://www.farnhambridgeclubs.org.uk/`. Verification uses
   `googlea39e2a4efc16efd8.html`, which is served on every address the site answers to, so the
   same file that verified the earlier properties works here too.

   Once verified, submit `sitemap.xml` under Sitemaps, then paste the home URL into the "Inspect any
   URL" box at the top of the page and choose **Request indexing** on the result. Indexing usually
   takes a few days to two weeks.
2. **Submit to [Bing Webmaster Tools](https://www.bing.com/webmasters).** Covers Bing, DuckDuckGo,
   and Ecosia, and is usually faster than Google. Verify with `BingSiteAuth.xml`, then use **URL
   Submission** to submit the home URL.
3. **Get inbound links.** Ask the clubs already listed here (most have BridgeWebs sites) plus
   Farnham U3A and the Surrey County Bridge Association to link to this page. Inbound links are
   what will let it rank for searches like "bridge clubs near Farnham" rather than merely appear.

Check progress at any time by searching `site:farnhambridgeclubs.org.uk` on Google. Nothing means
not yet indexed.

## Visitor analytics

Neither GitHub nor a plain static host tells you who visited. GitHub's Insights → Traffic tab
counts views of the *repository page* on github.com, not visits to the published site.

### Vercel Web Analytics

`index.html` carries the Vercel Web Analytics snippet, pointing at Vercel's default
`/_vercel/insights/script.js`. **The snippet alone does not start collection** — Web Analytics has
to be enabled for the project in the Vercel dashboard, under the project's Analytics tab.

To check whether it is on, request the script:

```
curl -o /dev/null -w '%{http_code}\n' https://www.farnhambridgeclubs.org.uk/_vercel/insights/script.js
```

`200` means enabled and collecting. `404` means it is still switched off and no data is being
recorded.

If you would rather serve it from an unguessable path so content blockers do not strip it, change
the `src` to a path of your choosing and add a matching rewrite in `vercel.json`:

```json
{
  "rewrites": [
    { "source": "/your-chosen-path/script.js", "destination": "/_vercel/insights/script.js" }
  ]
}
```

### GoatCounter

`index.html` also has an inert hook for [GoatCounter](https://www.goatcounter.com), a host-agnostic
alternative that is free for non-commercial use, sets no cookies, and collects no personal data, so
it needs no cookie banner. To turn it on, register a site code and set it:

```js
const GOATCOUNTER_SITE_CODE = 'your-site-code';
```

While the value is empty no analytics script is requested at all. There is no harm in leaving both
in place; whichever is unconfigured stays silent.

## Possible improvements

- **An apex A record.** `farnhambridgeclubs.org.uk` without the `www` currently does not resolve,
  so anyone typing the short form gets a browser error. Add an A record on `@` at Namecheap
  pointing to the IP on the Vercel domain card; Vercel will then redirect it to the `www` form.
- **An `og:image`.** Links shared on WhatsApp, Facebook, and X currently preview without a picture.
  Adding a 1200×630 image and an `og:image` tag would fix that.
- **Contact forms instead of `mailto:` links.** Club secretaries' email addresses are currently in
  the page source in plain text, where address harvesters will find them. Worth raising with the
  secretaries before the page starts getting traffic.
