# Cyganov Carousels — hosted viewer

The carousel system, on a URL. Open it from any phone, anywhere, with nothing running on the laptop.

**Live URL after setup:** `https://<your-github-username>.github.io/cyganov-carousels/`

## One-time setup (about 3 minutes, no terminal)

1. Go to **github.com → New repository**. Name it `cyganov-carousels`. Public. Do **not** add a README (this folder has one). Create.
2. On the empty repo page click **uploading an existing file**, then drag the **contents of this folder** in — `index.html`, the `content` folder, `.nojekyll`, `README.md`. Commit.
3. **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save.**
4. Wait about a minute, then open `https://<username>.github.io/cyganov-carousels/` on your phone. Add it to the home screen — it behaves like an app.

Terminal alternative, if you prefer:

```bash
cd <this folder>
git init && git add -A && git commit -m "Cyganov carousels"
git branch -M main
git remote add origin https://github.com/<username>/cyganov-carousels.git
git push -u origin main
# then enable Pages in Settings as in step 3
```

## How it works

`index.html` is the viewer — fonts, design system, papers and the avatar are baked into it, so it never needs to be rebuilt. On load it reads **`content/manifest.json`**, then fetches every post file listed there.

```
index.html                  the viewer (design system, never changes for content)
content/manifest.json       list of batches → post files → paper textures
content/batch_YYYY-MM-DD…/  one .md file per carousel
content/assets/             default paper textures
```

**Adding carousels = adding files.** Drop new `.md` post files into a batch folder (or a new `batch_…` folder), add them to `manifest.json`, commit. Hit **Refresh** in the viewer — the new posts are there. The HTML is never touched.

The post format is documented in `funnel-os/03-production/FORMAT.md` in the main project.

## What works on the phone

Swipe or tap through slides, switch batches and posts, all-slides grid, IG/TikTok and aspect-ratio modes, captions drawer with copy buttons, design sliders, and the AI-slide dialog for generating images. Slide-image drag-and-drop and PNG export are desktop moves — do those in the local `carousel-viewer.html`.

## Two files, one system

- **`carousel-viewer.html`** (in the project folder, on the Mac) — the workstation: reads live local files, exports 1080px PNGs, drag-drop photos.
- **this hosted `index.html`** — the same viewer as a read-anywhere URL.

Both render identical slides from identical `.md` files.
