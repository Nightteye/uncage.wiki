# CLI Reference

## Basic Usage

```bash
uncage [url] [options]
```

When you run Uncage from a source checkout, use:

```bash
npm run uncage -- [url] [options]
```

Omit the URL to open the Web UI. The npm command for v1.1.0 is available after that version is published to npm.

## Arguments

| Argument | Required | Description |
|----------|----------|-------------|
| `url` | No | Website URL to clone. Without it, Uncage opens the Web UI. |

## Options

### Output and Web UI

| Flag | Default | Description |
|------|---------|-------------|
| `-o, --output <dir>` | Site hostname | Output folder name under `output/`. |
| `--ui` | Off | Open the Web UI even when a URL is provided. |
| `--port <number>` | `8787` | Port for the Web UI server. |

### Crawling

| Flag | Default | Description |
|------|---------|-------------|
| `--max-pages <number>` | `50` | Maximum pages to crawl. This is a hard cap, including when sitemaps list more pages. |
| `--max-depth <number>` | Unlimited | Maximum link depth from the seed. `0` crawls only the seed page. |
| `--priority-only` | Off | Crawl the seed, navigation pages, and sitemap pages with priority `0.5` or higher. |
| `--ignore-robots` | Off | Ignore `robots.txt` rules and crawl delay. Use only when you have permission to do so. |
| `--timeout <ms>` | `30000` | Page navigation timeout in milliseconds. |

By default, Uncage reads `robots.txt`, follows the target site's rules, and honors `Crawl-delay`. Sitemaps affect crawl order but never increase `--max-pages`. See [How It Works](How-It-Works) for discovery and ranking details.

### Browser

| Flag | Default | Description |
|------|---------|-------------|
| `--no-headless` | Off | Show the Chromium browser window during the crawl. |
| `--safe-mode` | Off | Disable JavaScript execution. This is faster but cannot render SPAs. |

### Assets

| Flag | Default | Description |
|------|---------|-------------|
| `--skip-deps` | Off | Skip recursive JavaScript module dependency scanning. |
| `--max-memory <mb>` | `0` (unlimited) | Maximum memory for page buffers. |
| `--allow-url <pattern>` | None | Allow asset URLs matching a glob pattern. Can be repeated. |
| `--block-url <pattern>` | None | Block asset URLs matching a glob pattern. Can be repeated. |

Asset allow and block filters apply only to downloaded assets. They do not filter page navigations or replace robots rules.

### CSS and Scripts

| Flag | Default | Description |
|------|---------|-------------|
| `--purge-css` | Off | Remove CSS selectors that appear unused in captured HTML. This can affect styles added by JavaScript. |
| `--no-purge` | Off | Legacy compatibility flag. CSS selectors are already preserved by default. |
| `--keep-analytics` | Off | Keep third-party analytics and tracking scripts in the export. |

### Examples

Clone one page:

```bash
uncage https://example.com --max-depth 0
```

Limit the export to the seed, navigation, and high-priority sitemap pages:

```bash
uncage https://example.com --priority-only
```

Set a page and depth cap:

```bash
uncage https://example.com --max-pages 100 --max-depth 3
```

Ignore robots rules only when permitted:

```bash
uncage https://example.com --ignore-robots
```

Opt in to removing unused CSS selectors:

```bash
uncage https://example.com --purge-css
```

Show the browser during a crawl:

```bash
uncage https://example.com --no-headless
```

Launch the Web UI on another port:

```bash
uncage --port 9000
```