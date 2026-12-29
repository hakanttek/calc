# GridCraft Web (static build)

A static, browser-hosted build of **GridCraft** — the open-source, high-performance spreadsheet
application from the [ArtCraft](https://getartcraft.com/) team, written in Rust and compiled to
WebAssembly.

**Live:** https://hakanttek.github.io/calc/

GridCraft runs entirely in the browser. There is no server-side code, no build step and no
account: open a workbook from your computer (or drop it on the window), edit it, and save it back
to your disk. Files are never uploaded anywhere.

GridCraft supports XLSX as its native format (styles, formulas, dynamic arrays, tables,
conditional formatting, charts, pivot tables, pictures, sparklines, print settings), plus CSV and
TSV import/export, and more than 500 worksheet functions.

## What's in this repository

This repository contains the unpacked static web release of GridCraft, ready to be served by any
static host (here: GitHub Pages).

| File | What it is |
|---|---|
| `index.html` | The page. All asset URLs are relative, so it works at a domain root or under a path prefix. |
| `gridcraft-web-<hash>.js` | The wasm-bindgen glue code (ES module). |
| `gridcraft-web-<hash>_bg.wasm` | The application itself, compiled to WebAssembly. |
| `snippets/` | Helper module loaded by the app. |
| `gridcraft-<hash>.ico` | Favicon. |
| `_headers`, `.htaccess` | Example caching/header rules for Netlify/Cloudflare Pages and Apache. GitHub Pages does not use them. |
| `HOSTING.md` | Detailed deployment notes: required headers, nginx example, iframe embedding, the parent bridge, `window.gridcraft` API. |
| `LICENSE`, `LICENSE-MIT`, `LICENSE-APACHE`, `NOTICE`, `ATTRIBUTION.md` | Licences and third-party attribution. |

## Run locally

WebAssembly can't be loaded from `file://`, so serve the folder over HTTP:

```sh
python -m http.server 8765
# then open http://localhost:8765/
```

Or with `npx serve .`, `caddy file-server`, or any other static server.

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository (default branch `main`).
2. Open **Settings → Pages** and choose **Deploy from a branch → `main` → `/ (root)`**.
3. The site is published at `https://<user>.github.io/<repo>/`.

GitHub Pages serves `.wasm` with the correct `application/wasm` MIME type and compresses the
assets automatically. Adding an empty `.nojekyll` file to the repository root is recommended so
Pages serves the files as-is without running Jekyll.

For other hosts (nginx, Apache, Netlify, Cloudflare Pages), or to embed GridCraft in another page
with an iframe or the JavaScript host bridge, see [`HOSTING.md`](HOSTING.md).

## Credits and licence

GridCraft is created by the **ArtCraft Team** and the GridCraft contributors. The upstream project,
including the full desktop apps, source code, documentation and release downloads, lives at
[storytold/gridcraft](https://github.com/storytold/gridcraft) and
[getartcraft.com/apps/gridcraft](https://getartcraft.com/apps/gridcraft).

- **GridCraft** is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at your
  option. Copyright (c) 2026 ArtCraft Team and the GridCraft contributors. See [NOTICE](NOTICE)
  for required notices and [ATTRIBUTION.md](ATTRIBUTION.md) for bundled third-party assets.
- The ArtCraft name, wordmark and logos are trademarks of the ArtCraft Team and are not covered by
  those licences. This repository does not include ArtCraft brand files.
- GridCraft is one of the [Crafting Apps](https://getartcraft.com/apps) by
  [ArtCraft](https://getartcraft.com/) — free, open-source creative tools built in Rust.

This repository only hosts a prebuilt static web bundle of GridCraft; it is not the upstream
source repository.
