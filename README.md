# Chromebook Arcade

A static GitHub Pages launcher with four separate version pages. The launcher and each version page share one website and domain.

## Current status

The website shell is in place. The four local game folders contain instructions only; no playable client binaries have been copied into this repository.

The official Eaglercraft download page currently lists offline builds for 1.8.8 and 1.12.2 (both JS and WASM-GC), plus other releases. Its browser play page lists Alpha 1.2.6, 1.8.8 and 1.12.2. I have not verified an authorized 1.20.1 client build. See the official pages:
- https://dev.eaglercraft.com/play
- https://dev.eaglercraft.com/downloads

## Page URLs

After GitHub Pages is enabled, these pages share the same domain:

- `/games/classic.html` — Alpha 1.2.6
- `/games/legacy.html` — 1.8.8
- `/games/explore.html` — 1.12.2
- `/games/current.html` — 1.20.1

## Add a local client

Only add a client build you are authorized to host. Put its complete browser distribution in the matching folder and make its entry document `index.html`:

- `clients/alpha-1-2-6/index.html`
- `clients/release-1-8-8/index.html`
- `clients/release-1-12-2/index.html`
- `clients/release-1-20-1/index.html`

Keep supporting JavaScript, WASM, worker, resource and asset files in the structure expected by that build. Preserve its required credits, license texts and notices. A disclaimer alone does not grant redistribution permission.

The launcher cannot convert a JavaScript client into WASM. WASM-GC availability depends on the client build and the Chromebook browser.

## GitHub Pages

Open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**. The workflow in `.github/workflows/pages.yml` will publish the site after a push to `main`.

Expected homepage:
https://jodeyroy7-prog.github.io/Chromebook-lab/

## Google Sites

In Google Sites, choose **Insert → Embed → By URL**, paste the published homepage or one of the individual `/games/...` page URLs, resize the embed and publish. Some browser games need pointer lock or fullscreen permissions that an embedded frame may not receive. The version pages include a fullscreen control; test the published embed on the Chromebook.

## Naming

The launcher uses generic page filenames and document titles. This does not change the ownership, licensing or attribution requirements of any client placed here.
