# Web UI Guide

The local browser UI is the easiest way to start and monitor exports.

## Opening the UI

From the Uncage source folder, run:

```bash
npm start
```

For a published npm version, run `npx @nightteye/uncage` after that version is available on npm. The UI opens at `http://localhost:8787` by default. Use `--port 9000` to choose another port.

## Starting an Export

1. Paste the full site URL, such as `https://example.com`.
2. Optionally choose an output folder name. By default, Uncage uses the site's hostname.
3. Open **Advanced** to change crawl or capture settings.
4. Click **Start Export** and follow the progress on the instance card.

The UI can run up to three exports at a time. Extra exports wait in the queue.

## Instance Cards

Each card shows the job status and live log. When the export finishes, use the card to open the local preview, download the ZIP, or view the quality report. Cards remain available after a page refresh.

## Advanced Options

| Option | Default | What it does |
|--------|---------|--------------|
| Max pages | `50` | Hard limit on the number of pages in the export. |
| Timeout | `30000 ms` | Navigation timeout for each page. |
| Max link depth | Unset (unlimited) | Limits link depth from the seed. `0` keeps only the seed page. |
| Headless browser | On | Turn off to watch Chromium while it crawls. |
| Respect robots.txt and crawl delay | On | Follow the site's robots rules and declared `Crawl-delay`. Turn off only when you have permission to ignore them. |
| Priority pages only | Off | Keep the seed, navigation links, and sitemap pages with priority `0.5` or higher. |
| Safe mode | Off | Disable JavaScript. This can be faster but does not render SPAs. |
| Skip JS dependency scanning | Off | Skip recursive discovery of imported JavaScript modules. |
| Keep analytics | Off | Retain third-party tracking scripts. |
| Purge unused CSS | Off | Remove selectors that look unused. Leave off to preserve selectors used by dynamic JavaScript. |

The `--max-pages` limit remains in effect when Uncage finds extra pages in a sitemap. The robots toggle controls page crawling policy; asset allow/block filters are separate CLI options.

## Export Quality Report

When a job finishes, Uncage creates `export-report.json` in the output folder. The UI report summarizes page and asset totals, missing pages or assets, broken local references, and external resources. Use it to spot things to review before deploying the export.

## Preview and Download

The UI starts a local preview server for completed exports and shows its link on the card. Use the ZIP button to download the complete static export. The ZIP contains HTML, CSS, JavaScript, assets, and the report.

## Tips

- Use **Max link depth: 0** for one page only.
- Use **Priority pages only** to focus on the seed, navigation, and high-priority sitemap entries.
- If you want to keep every CSS selector, leave **Purge unused CSS** off. This is the default.
- If the crawler skips the seed, check whether `robots.txt` disallows it. Ignore the rules only when authorized.
- Preview the output and check `export-report.json` before deployment.