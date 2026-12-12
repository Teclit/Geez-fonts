# Free Geez Fonts

Free Geez Fonts helps individuals, schools, businesses, and community organizations find, preview, and download Geez typefaces for documents, designs, websites, and everyday communication.

**Current version:** v1.00, May 24, 2023

## Overview

- **Content:** Geez font families grouped under `fonts/<City>/`.
- **Use cases:** Word, LibreOffice, Google Docs, PDFs, posters, signs, websites, apps, and design tools.
- **Preview app:** `index.html` loads the app from `assets/`.
- **Non-technical guide:** see `docs/Non-Technical-Guide-Word-GoogleDocs.md`.
- **GeezFonts extension guide:** `extension/index.html` (served at `/extension/`) explains the GeezFonts browser extension, which shows your Geez fonts in Google Docs, Sheets and Slides. Its PDF is `extension/GeezFonts-User-Guide.pdf`; rebuild it with `scripts/build-extension-guide-pdf.mjs`.

## Project Structure

```text
.
|-- index.html
|-- api/
|   |-- download.js
|   `-- download-stats.js
|-- assets/
|   |-- css/
|   |   `-- styles.css
|   |-- data/
|   |   |-- city_name.json
|   |   |-- fonts.json
|   |   |-- fonts.min.json
|   |   |-- geez.ts
|   |   `-- tigrinya.ts
|   |-- images/
|   |   |-- free-geez-fonts.png
|   |   |-- og-image.png
|   |   `-- og-image-wide.png
|   `-- js/
|       `-- app.js
|-- docs/
|   |-- Eritrean-city.md
|   `-- Non-Technical-Guide-Word-GoogleDocs.md
|-- extension/
|   |-- index.html            (GeezFonts extension user guide)
|   |-- guide.css, guide.js, print.css
|   |-- GeezFonts-User-Guide.pdf
|   `-- images/
|-- fonts/
|   `-- <City>/*.ttf
|-- scripts/
|   |-- build-extension-guide-pdf.mjs
|   |-- cities_enum.py
|   `-- scan_fonts.py
|-- lib/
|   `-- download-stats-store.js
|-- package.json
|-- LICENSE.md
`-- README.md
```

`fonts/` stays at the project root so generated manifests and copied CSS snippets can use stable paths like `fonts/Asmara/AsmaraSansGeez-Regular.ttf`.

## Browser Preview

Run a local server from the project root:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Open:

```text
http://127.0.0.1:8000/index.html
```

A local server is recommended because the preview app loads `assets/data/fonts.min.json`, `assets/data/city_name.json`, and `assets/data/geez.ts` with `fetch()`.

Static preview servers such as VS Code Live Server only serve files. In that mode, the frontend downloads `.ttf` files directly and keeps the visible download count in browser storage.

For local testing of the Vercel API routes, run Vercel's local runtime:

```powershell
npx vercel dev
```

If Blob credentials are not configured locally, the API writes a local `download-counts.json` file in the project root so refreshes keep the incremented count during development. That file is ignored by git.

## Download Tracking

Downloads are tracked by Vercel API functions. In production, do not write counters into the deployed project folder: Vercel's runtime filesystem is read-only and not persistent. The production counters live in Vercel Blob at:

```text
download-counts.json
```

The public display count starts at `1126` and increments by `1` for each tracked font download. The stored JSON keeps `rawTotalDownloads`, `displayTotalDownloads`, `perFont`, `daily`, `createdAt`, and `updatedAt`. Display totals are computed as:

```text
displayTotalDownloads = 1126 + rawTotalDownloads
perFont[file].displayDownloads = 1126 + perFont[file].downloads
```

Download links use the API route:

```text
/api/download?file=fonts/Asmara/AsmaraSansGeez-Regular.ttf
```

The API validates that `file` starts with `fonts/`, ends with `.ttf`, is relative, is not an HTTP URL, and does not contain `..`. Valid requests read `download-counts.json`, increment the counters, write the JSON back to Vercel Blob when credentials are configured, and redirect with HTTP 302 to the real font file under `fonts/`. When running locally without Blob credentials, the same JSON schema is written to the ignored local `download-counts.json` file.

Stats are available at:

```text
/api/download-stats
```

The frontend fetches this endpoint and shows the exact total downloads count when available. It also stores the visible count in browser storage after a click, so the number does not reset on refresh if the stats endpoint is unavailable or returns the default value.

The stats endpoint also returns non-secret storage diagnostics. In production, persistence is working only when it includes:

```json
"storage": {
  "mode": "blob",
  "configured": true,
  "persistent": true
}
```

If it shows `"mode": "memory"`, the running Vercel deployment cannot see Blob credentials. Reconnect the Blob store to the project environments, then redeploy the project. If you used a custom environment-variable prefix in Vercel, the API also detects variables ending in `_BLOB_READ_WRITE_TOKEN` and `_BLOB_STORE_ID`.

### Vercel Blob Setup

The API functions use the official `@vercel/blob` SDK.

In Vercel, create or connect a Blob store to this project from the Storage tab. A private Blob store is recommended for `download-counts.json` because the browser does not need direct Blob access. Vercel provides the Blob credentials to the API functions through `BLOB_STORE_ID` and `VERCEL_OIDC_TOKEN`, or through `BLOB_READ_WRITE_TOKEN` for older/manual setups. If credentials are missing in production, global tracking is skipped and the font download still continues.

For local API testing, pull the environment variables after connecting storage:

```powershell
npx vercel env pull .env.local
```

The API supports `BLOB_ACCESS=public` if you intentionally use a public Blob. Without that variable it writes and reads the counter as a private Blob.

## Regenerating Font Data

Install the font scanning dependency:

```powershell
pip install fonttools
```

Generate the full manifest:

```powershell
python scripts/scan_fonts.py
```

Generate the smaller preview manifest:

```powershell
python scripts/scan_fonts.py --minimal --output assets/data/fonts.min.json
```

## Installing Fonts

### Windows

Select `.ttf` files in File Explorer, right-click, and choose **Install**.

For a per-user PowerShell install:

```powershell
$dest = Join-Path $env:LOCALAPPDATA "Microsoft\Windows\Fonts"
New-Item -ItemType Directory -Force -Path $dest | Out-Null

Get-ChildItem -Path ".\fonts" -Recurse -Filter "*.ttf" |
  Copy-Item -Destination $dest -Force

Write-Host "Fonts copied. Restart your apps to see the new fonts."
```

### macOS

```bash
mkdir -p ~/Library/Fonts
find fonts -type f -name "*.ttf" -exec cp -f {} ~/Library/Fonts \;
```

### Linux

```bash
mkdir -p ~/.local/share/fonts
find fonts -type f -name "*.ttf" -exec cp -f {} ~/.local/share/fonts \;
fc-cache -f -v
```

## Web Usage

For quick prototypes, loading `.ttf` can work. In production, prefer `.woff2`, preload only the variants you need, and use long-lived cache headers.

```css
@font-face {
  font-family: "AsmaraSansGeez";
  src: url("fonts/Asmara/AsmaraSansGeez-Regular.ttf") format("truetype");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "AsmaraSansGeez", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
}
```

## License

These fonts are free for personal, educational, community, commercial, print, design, app, and web projects. See `LICENSE.md` for the full terms.

## About FidelPE

FidelPE is a small toolkit for people who are not comfortable with digital technology. It focuses on making text clearer, offering helpful fonts, and keeping Tigrinya learning resources in one place.

Copyright FidelPE Asmara 2023 - 2026.
