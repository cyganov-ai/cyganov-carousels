# Cyganov Carousels — hosted viewer

The carousel system, on a URL. Open it from any phone, anywhere, with nothing running on the laptop.

**Live:** https://cyganov-ai.github.io/cyganov-carousels/

## Publishing

Double-click **`PUBLISH-CAROUSELS.command`** in the project folder and press Enter. It commits, pushes to
`github.com/cyganov-ai/cyganov-carousels`, turns Pages on if the GitHub CLI is installed, and opens the site.

Live at:

- **https://cyganov-ai.github.io/cyganov-carousels/** — the viewer
- **https://cyganov-ai.github.io/cyganov-carousels/exports/slides.html** — every slide, phone gallery

If the push is refused, the Mac has no saved GitHub credentials: either `brew install gh && gh auth login`
once and run it again, or use **Add file → Upload files** on the repo page and drag the folder contents in.

## How it works

`index.html` is the viewer — fonts, design system, papers and the avatar are baked into it, so it never needs to be rebuilt. On load it reads **`content/manifest.json`**, then fetches every post file listed there.

```
index.html                  the viewer (design system, never changes for content)
content/manifest.json       list of batches → post files → photos → paper textures
content/batch_YYYY-MM-DD…/  one .md file per carousel, plus any slide images
content/assets/             default paper textures
```

**Adding carousels = adding files.** Drop new `.md` post files into a batch folder (or a new `batch_…` folder), add them to `manifest.json`, commit. Hit **Refresh** in the viewer — the new posts are there. The HTML is never touched.

## Slide images

A post's hook slide can carry a photo three ways:

- `PHOTO:` alone — an empty slot you drag an image onto in the desktop viewer
- `PHOTO: file.png` — an image sitting in the same batch folder (add it to `photos` in the manifest)
- `PHOTO: https://…` — a remote image, e.g. an AIGE generation; it is copied into the page automatically so PNG export still works

The post format is documented in `funnel-os/03-production/FORMAT.md` in the main project.

## Every slide as an image

`exports/` holds all 337 slides rendered at 1080 × 1350, organised `exports/<batch>/<Nº>_<post>/01.jpg …`.

On the published site, **`/exports/slides.html`** is a phone gallery: pick a batch, tap a slide to open it full size, press and hold to save it to your camera roll. The hosted viewer links to it with the **All slides ▸** button.

To re-export after content changes, ask Claude — it renders them straight from the same `.md` files.

## What works on the phone

Swipe or tap through slides, switch batches and posts, all-slides grid, IG/TikTok and aspect-ratio modes, captions drawer with copy buttons, design sliders, and the AI-slide dialog for generating images. Slide-image drag-and-drop and PNG export are desktop moves — do those in the local `carousel-viewer.html`.

## Two files, one system

- **`carousel-viewer.html`** (in the project folder, on the Mac) — the workstation: reads live local files, exports 1080px PNGs, drag-drop photos.
- **this hosted `index.html`** — the same viewer as a read-anywhere URL.

Both render identical slides from identical `.md` files.
