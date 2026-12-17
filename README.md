# Chromebook Arcade

A static GitHub Pages launcher with four version pages and iframe-ready game areas.

## Current status
The website shell is deployed from this repository, but **game client files are not included**. The pages will show an installation placeholder until a compatible browser client is added. This project does not download, repackage, or convert third-party game clients.

## Client folder locations
For a browser client distribution that you are authorized to host, put its complete contents in the matching folder and name its entry page `index.html`:

- `clients/alpha-1-2-6/index.html`
- `clients/release-1-8-8/index.html`
- `clients/release-1-12-2/index.html`
- `clients/release-1-20-1/index.html`

Keep supporting JavaScript, WASM, worker, resource, and asset files in the folder structure expected by that client. Do not rename internal asset files unless its documentation says that is safe. Preserve required credits, license texts, and notices.

## WASM notes
The launcher cannot turn a JavaScript client into WASM. WASM/WASM-GC support depends on the specific client build and the browser/runtime on the target Chromebook. Use a WASM build only when that build's own documentation supports it; otherwise use its supported browser build.

## GitHub Pages
A workflow is included at `.github/workflows/pages.yml`. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions** if it is not already selected. The workflow will then publish the site after a push to `main`.

The expected URL is `https://jodeyroy7-prog.github.io/Chromebook-lab/`.

## Google Sites
In Google Sites, choose **Insert → Embed → By URL**, paste the published site URL (or an individual `/games/...` page), resize the embed, and publish your Google Site. Test the published page on the Chromebook browser: some client builds require browser features or permissions that an iframe may not provide.

## Generic page names
The page filenames and document titles use generic launcher labels. This does not change ownership, licensing, attribution, or other obligations for any client placed in this repository.