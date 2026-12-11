# Elena Paspel e-portfolio: Deco dusk redesign

Everything in this folder goes in the root of your GitHub Pages repository, replacing the old `index.html`.

## What's here

| File | What it is |
|---|---|
| `index.html` | The whole site: styles, the drawings and a small script are all inside this one file. |
| `DESIGN.md` | The design rules: colours, type, layout, components and motion. Keep it in the repository so future changes stay consistent. |
| `assets/profile-photo.webp` | The round photo in About (your studio portrait). |
| `assets/profile-headshot.webp` | The other photo, ready if you want to switch later. |
| `assets/social-card.jpg` | The preview image shown when the site is shared on LinkedIn or Bluesky. |
| `favicon.ico`, `icon.svg`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `site.webmanifest` | The site icon set (option C, Lavender). |

## Keep from your current repository

- `assets/workshop-feedback.mp4` and `assets/workshop-feedback-poster.jpg` (the Teaching video). They aren't in this folder because you already have them.

## You can delete from your current repository

These are no longer used: `assets/ep-logo.webp`, `assets/ep-logo-still.png` and `assets/elena-paspel.webp`.

## One change after the site is live

Social sites need the full address of the preview image. In `index.html`, find:

```html
<meta property="og:image" content="assets/social-card.jpg">
```

and replace the content with the full address, for example:

```html
<meta property="og:image" content="https://elena-paspel.github.io/REPOSITORY-NAME/assets/social-card.jpg">
```

## Switching the About photo

In `index.html`, find this line:

```html
<img class="photo" src="assets/profile-photo.webp" alt="Elena Paspel" width="560" height="560" loading="lazy" decoding="async">
```

and replace it with:

```html
<img class="photo" src="assets/profile-headshot.webp" alt="Elena Paspel" width="560" height="560" loading="lazy" decoding="async">
```

Both photos are cut out and framed the same way, so nothing else needs to change. To use a new photo in future, save it as a square WebP with a transparent background, 560 × 560 px, with the head in the upper middle, and point `src` at it.
