# How It Works

Uncage visits pages in a real Chromium browser, captures the rendered HTML and downloaded assets, then writes a static HTML, CSS, and JavaScript project. It does not copy a site's backend or CMS.

## 1. Check the Crawl Policy

Unless robots handling is turned off, Uncage fetches `robots.txt` before crawling. It uses rules for the `Uncage` user agent, falling back to `*` when there is no matching group. It applies the longest matching `Allow` or `Disallow` rule and honors `Crawl-delay`.

If `robots.txt` cannot be fetched, Uncage warns and continues without a policy. If the seed URL is disallowed, the crawl stops before page capture. `--ignore-robots` skips both the rules and crawl delay; use it only when you have permission.

## 2. Discover Pages

Uncage looks for sitemap URLs listed in `robots.txt`. If none are available, it tries `/sitemap.xml` and `/sitemap_index.xml`. Sitemap indexes are followed recursively within safety limits. Only same-origin HTTP or HTTPS pages allowed by robots can be queued.

The seed is always crawled first. Other candidates are ordered deterministically using sitemap priority, navigation links, inbound link count, shallower depth, and canonical URL as a tie-breaker. Sitemap pages start at depth 1.

`--max-depth` limits link depth from the seed; leaving it unset allows unlimited depth, and `0` keeps only the seed. `--priority-only` keeps the seed, navigation links, and sitemap entries with priority `0.5` or higher. `--max-pages` remains a hard cap and sitemaps do not increase it.

## 3. Capture Pages and Assets

Playwright loads each selected page and captures its rendered HTML and network resources. CSS, JavaScript, images, fonts, media, and other resources are saved locally and their URLs are rewritten for the export.

`--allow-url` and `--block-url` filter asset URLs only. They do not control page navigation or robots rules. With robots enabled, Uncage waits at least the declared crawl delay between page navigations, while keeping a short jitter when the delay is smaller.

## 4. Build the Static Export

Uncage rewrites internal links and asset references to local paths, then writes the pages and assets into the output folder. CSS is minified, but selectors are preserved by default. `--purge-css` opts in to removing selectors that appear unused; this can affect classes added dynamically by JavaScript.

## 5. Write the Quality Report

Each export includes `export-report.json` with page and asset totals, missing pages and assets, broken local references, and external resources. The Web UI shows a summary when the job completes.

## 6. Run Optional Plugin Hooks

An optional trusted `uncage.config.ts` can add hooks for page capture, saved assets, HTML rewriting, and final assembly. Hooks work with direct CLI and Web UI exports. See the [plugin guide](https://github.com/Nightteye/uncage/blob/main/docs/PLUGIN-GUIDE.md) for the hook names and examples.