---
name: cyganov-image
description: |
  Generating images of Roman with GPT Image 2 through AIGE — the mandatory likeness rules, the image-to-image reference workflow, the house style, ratios per surface, and how the result reaches a slide. Use whenever he asks for a slide image, a hook photo, a picture of himself, "generate an image", "make a visual", "regenerate this slide", "use my face", "gpt2" or "GPT Image 2", or when a carousel hook slide needs a photo. Every generation of him is image-to-image with references — never text-only — and every generated likeness triggers the disclosure rule in cyganov-fact-check.
---

# Generating Roman

Every image of Roman is image-to-image. The prompt describes; the references decide. A text-only generation of him is a failure even when it looks good, because the likeness will drift and the drift compounds across a feed.

## The call

`antix_generate_image` via AIGE:

```
model          gpt-image-2
quality        high
aspectRatio    the surface's ratio — 4:5 feed, 9:16 story, 1:1
characterId    JS227GYlnIf3rLkgvPFz
characterUse   face
referenceImages [ style reference , a photo from Romans Face/ ]
```

Roughly 22 credits and 60–90 seconds each. It is asynchronous — poll `antix_check_task` with the returned id.

**Verify `referenceUsed: character+explicit` in the result.** Anything else means the references did not land and the image is rejected, regardless of how it looks. This is the single check that keeps the likeness stable.

**Default to two images per request** unless he asks for more. He has said this explicitly.

## The likeness rules

The prompt overrides the character reference, so every item gets stated explicitly, every time. He restated these on 2026-08-17.

**Face.** Full head of thick dark brown hair, medium length, textured, soft fringe over the forehead. Round thin silver-framed glasses. Dark moustache and a small goatee. Fair skin. **Never bald, never shaved** — an early batch said "shaved head" and came out bald, and he corrected it.

**Body.** Fit, athletic, sport build. Lean and trained, broad shoulders, no bulk, no belly. **Height 184 cm** — frame him tall, long legs, the proportions of a 184 cm man, with the camera angle and any props or environment scaled to that height.

**References.** Both, always: the style example he supplies (or the current house reference) *and* a face photo from `Romans Face/`, on top of `characterId` and `characterUse: face`.

## House style

Surreal conceptual editorial photography. Saturated colour. One absurd prop or staging — a pool table in a desert, a living room in Times Square, a burning sofa. Clean composition, photoreal.

Two rules that come from the design system rather than taste:

- **Subject in the upper two-thirds. The lower third stays clean** — the headline is typed there by the renderer.
- **No text, letters, logos or watermarks in the image.** Typography is never baked in.

Live examples: Nº 006, Roman alone in a desert holding a giant paintbrush loaded with acid-lime paint. Nº 007, Roman in a director's chair with a studio lamp, clapperboard and cash stacks parked mid-street in a neon city.

## Style references

The house aesthetic comes from his Pinterest board **"Graphic design"** (`pinterest.com/cyganovroman/`, 58 pins, public). Buffer exposes Pinterest posts but not board membership, and Pinterest's robots.txt blocks WebFetch — so the working route is claude-in-chrome: open the board, scroll with waits, read `img` srcs, and swap `/236x/` for a larger variant.

If AIGE rejects a reference with `INVALID_AVATAR`, the `/originals/` URL 403'd for its fetcher. Use the `/736x/` variant instead.

## Getting the result onto a slide

AIGE returns a Firebase storage URL. That URL goes straight into the slide's `PHOTO:` line — no download step, and it renders everywhere the viewer runs.

One hard constraint to plan around: **the cloud container cannot fetch Firebase.** So a slide carrying a remote `PHOTO:` renders with an empty photo area when exported from the container, silently. Exports of hook slides have to happen in a browser on his Mac, where the fetch succeeds and the canvas is untainted. `slide-exports.md` in project memory has the full route.

## After generating

Every generated likeness is synthetic media of a real person, which means the disclosure rule in **cyganov-fact-check** applies to any post carrying it: the platform toggle, a line in the alt text, and one human sentence in the caption or first comment. It also means the hard kill in that skill applies here — **no generated likeness of any real person other than Roman**, without documented consent. Labelling does not fix that one.

Where the image is a hook slide, cyganov-carousel owns the slide structure and cyganov-publish owns whether slide 2 works as a second cover.

## Prompt shape

```
Surreal editorial photograph. <the slide's concept as a physical scene>.

Subject: Roman — a man with a full head of thick dark brown hair, medium length,
textured, soft fringe over the forehead; round thin silver-framed glasses; dark
moustache and a small goatee; fair skin. Fit athletic build, lean and trained,
broad shoulders, no bulk. 184 cm tall, long legs, proportions and camera angle
scaled to that height.

Composition: subject in the upper two-thirds, lower third clean and uncluttered.
Saturated colour, photoreal, one absurd prop.

No text, no letters, no logos, no watermarks.
```

Write the scene first and the likeness block second — the scene is what varies, the likeness block never does.
