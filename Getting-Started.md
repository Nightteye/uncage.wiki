# Getting Started

Uncage v1.1.0 captures rendered websites and exports static HTML, CSS, and JavaScript. The experimental React cloner is paused indefinitely; see the [pivot announcement](https://github.com/Nightteye/uncage/blob/main/docs/ANNOUNCEMENT.md).

## Requirements

- Node.js `22.13` or newer for v1.1.0.
- npm.
- Chromium installed with Playwright before your first crawl:

```bash
npx playwright install chromium
```

## Install v1.1.0 from GitHub

The v1.1.0 npm package command works once that version is available on npm. To use the current release from source:

```bash
git clone --branch v1.1.0 --single-branch https://github.com/Nightteye/uncage.git
cd uncage
npm install
npx playwright install chromium
npm start
```

This opens the browser UI at `http://localhost:8787`.

## Run from npm

When v1.1.0 is published to npm, launch the UI with:

```bash
npx @nightteye/uncage@1.1.0
```

Or clone a site directly from the terminal:

```bash
npx @nightteye/uncage@1.1.0 https://example.com -o example-site
```

## Make Your First Export

### Using the Web UI

1. Start the UI with `npm start` from the source folder, or use the npm command above when the package is available.
2. Paste a full website URL, such as `https://example.com`.
3. Set an output folder if you want a custom name.
4. Open **Advanced** to set the page cap, link depth, robots policy, or priority-only mode.
5. Start the export and follow its progress card.

### Using the CLI from Source

```bash
npm run uncage -- https://example.com -o example-site
```

## Review and Preview the Export

Exports are written to `output/<folder-name>/`. Each contains the captured pages, local assets, and `export-report.json` with missing pages, assets, broken local references, and external resources.

Open the local preview from the Web UI card, or run this from the export folder:

```bash
cd output/example-site
npm run preview
```

The output is static and can be deployed to any static web host. Preview it and check `export-report.json` before deploying.

## Next Steps

- Read the [Web UI Guide](Web-UI-Guide) for advanced controls and reports.
- Read the [CLI Reference](CLI-Reference) for every command option.
- Read [How It Works](How-It-Works) for robots, sitemaps, crawl ranking, CSS, and plugins.