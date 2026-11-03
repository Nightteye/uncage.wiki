# Troubleshooting

## The exported site looks broken or unstyled

CSS selectors are preserved by default. If you enabled `--purge-css`, try the export again without it; JavaScript may add classes that do not appear in the captured HTML. Also open `export-report.json` to check for missing assets and broken local references.

## Pages are missing

The default page cap is `50`. Increase `--max-pages` or remove the `--max-depth` limit if you need to explore more of the site. Check whether **Priority pages only** is enabled, because it excludes pages that are neither navigation links nor high-priority sitemap entries. If the seed page is disallowed by `robots.txt`, the crawl stops before page capture.

## The export takes a long time

A site may have many pages, a large JavaScript dependency tree, or a long `Crawl-delay`. Try lowering `--max-pages`, setting `--max-depth`, or using `--skip-deps`. `--safe-mode` disables JavaScript and may be faster, but it cannot render SPAs.

## Images, fonts, or other assets are missing

Check `export-report.json` for missing assets or local references. Some assets load only after scrolling or interaction and may not appear during capture. The CLI's `--allow-url` and `--block-url` options filter downloaded assets only.

## The seed or a page is blocked by robots.txt

Uncage follows `robots.txt` by default. Check its rules for the `Uncage` user agent and then `*`. If the site disallows the seed, the crawl stops. If the policy cannot be fetched, Uncage warns and continues. You can bypass the policy with `--ignore-robots` or the Web UI toggle only when you have permission; doing so also ignores `Crawl-delay`.

## The site blocks the browser

Some sites may show a CAPTCHA, bot check, login page, or blank response. Uncage cannot guarantee a workaround. Only capture sites you have permission to access.

## `EPERM` or access denied on Windows

Another program may have a file in the output folder open. Close file explorer windows, preview servers, and editors that use the folder, then try again. If it continues, restart the terminal and use the latest Uncage release.

## Port 8787 is already in use

Start the UI on another port:

```bash
uncage --port 9000
```

## Playwright says Chromium is missing

Install the browser before starting a crawl:

```bash
npx playwright install chromium
```