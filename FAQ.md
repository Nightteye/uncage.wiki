# FAQ

## What does Uncage export?

Uncage exports standalone static HTML, CSS, and JavaScript. It captures what a browser can load; it does not copy a site's database, API, CMS, or server code. The experimental React cloner remains paused.

## Which sites can it capture?

Uncage works with many rendered sites, including Framer, Webflow, and client-rendered sites. Login walls, CAPTCHAs, bot checks, external APIs, and content that appears only after special user actions may prevent a complete export.

## Does Uncage follow robots.txt?

Yes, by default. It selects rules for the `Uncage` user agent, falling back to `*`, applies the longest matching `Allow` or `Disallow` rule, and honors `Crawl-delay`. If the policy cannot be fetched, Uncage warns and continues. If it disallows the seed, the crawl stops before page capture.

## What does priority-only do?

It keeps the seed page, navigation links, and sitemap entries with priority `0.5` or higher. Sitemap discoveries do not raise the `--max-pages` cap. Use `--max-depth 0` to keep only the seed page.

## Can I ignore robots rules?

The CLI has `--ignore-robots`, and the Web UI has a robots toggle. Use either only when you have permission to ignore the site's rules. This also bypasses `Crawl-delay`.

## Does Uncage clone a backend or CMS?

No. Uncage captures the rendered pages and resources that the browser can access. It does not copy databases, server logic, or a content management system.

## Can I run several exports together?

The Web UI can run up to three exports at once. Additional jobs wait in the queue.

## Where are exported files saved?

Exports go under `output/<folder-name>/`. The folder contains the captured pages and assets, a preview script, and `export-report.json`.

## What is in the export quality report?

`export-report.json` lists page and asset totals, missing pages and assets, broken local references, and external resources. The Web UI shows a summary when the export finishes.

## Why does the export look different from the original?

Common causes include content loaded after the capture, lazy-loaded assets, external API data, and behavior that needs a live server. CSS selectors are preserved by default. If you used `--purge-css`, try again without it because dynamic classes may not appear in the captured HTML.

## Does it handle single-page applications?

Partially. Uncage uses a real browser to render JavaScript pages, but the export is still static. Client-side routes and API-loaded data may need manual work. `--safe-mode` disables JavaScript and therefore cannot render SPAs.

## Can I customize a crawl with plugins?

Yes. Add a trusted `uncage.config.ts` with hooks for captured pages, downloaded assets, HTML rewriting, or final assembly. See the [plugin guide](https://github.com/Nightteye/uncage/blob/main/docs/PLUGIN-GUIDE.md).

## What version of Node.js do I need?

Uncage v1.1.0 requires Node.js `22.13` or newer. Install Chromium with `npx playwright install chromium` before your first crawl.

## Can I deploy an export?

Yes. The output is static HTML, CSS, and JavaScript, so it can be uploaded to a static host. Preview the site and review `export-report.json` before deploying.

## Can I resume a failed export?

No. Start a new export. Check the logs and `export-report.json` from any completed export to find missing files or references.