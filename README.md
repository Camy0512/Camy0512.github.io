# Camy Fashion Portfolio — GitHub Pages Static Site

A clean static portfolio website inspired by the provided fashion portfolio PDF.

## How to use

1. Open `assets/images/`.
2. Replace the placeholder `.jpg` files with her real portfolio photos.
3. Keep the same file names, or edit the image paths in `index.html`.
4. Open `index.html` in a browser to preview.
5. Push the folder to GitHub.
6. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main → Folder: /root → Save**.

## Most important files

```txt
index.html              Main website content
assets/css/styles.css   Website design/layout
assets/js/main.js       Mobile menu + footer year
assets/images/          Replace placeholders with real images
.nojekyll               Prevents GitHub Pages/Jekyll from touching files
```

## Image replacement rule

The easiest method is to keep the exact file names below and replace the placeholder images:

- `hero-cover.jpg`
- `opening-studio-01.jpg`
- `opening-studio-02.jpg`
- `about-portrait.jpg`
- `red-studio-left.jpg`
- `red-studio-right.jpg`
- `project1-lineup.jpg`
- `project1-look-01.jpg`
- `project1-look-02.jpg`
- `project1-look-03.jpg`
- `project1-dark-look-01.jpg`
- `project1-dark-look-02.jpg`
- `project1-dark-look-03.jpg`
- `project1-material-fabric.jpg`
- `project1-material-zipper.jpg`
- `project1-photo-01.jpg`
- `project1-photo-02.jpg`
- `project1-photo-03.jpg`
- `project2-sketch-front.jpg`
- `project2-sketch-back.jpg`
- `project2-reference.jpg`
- `project2-detail-zoom.jpg`
- `project2-pocket-collar.jpg`
- `project2-spec-table.jpg`
- `project2-measurements.jpg`
- `project3-lineup.jpg`
- `project3-mood-01.jpg`
- `project3-mood-02.jpg`
- `project3-mood-03.jpg`
- `project3-process-01.jpg`
- `project3-process-02.jpg`
- `project3-label-logo.jpg`
- `project3-fabric-stack.jpg`
- `project3-hangtag-01.jpg`
- `project3-hangtag-02.jpg`
- `project3-photo-01.jpg`
- `project3-photo-02.jpg`
- `project3-photo-03.jpg`

## Quick local preview

No build step is needed. Just double-click `index.html`.

For a better preview, use VS Code Live Server.

## Notes

- This is plain HTML/CSS/JS. No React, no Node, no build step.
- The page is responsive, but the design is strongest on desktop/tablet because the original portfolio is print-layout based.
- Replace the placeholder LinkedIn `href="#"` with her real LinkedIn URL.
