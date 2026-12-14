# codermery.github.io

Personal portfolio of Meryem Koç: robotics software and research engineer.

A single static page served by GitHub Pages. No build step and no external requests: fonts are self-hosted.

## Structure

```
index.html          the whole site (HTML, CSS and JS in one file)
.nojekyll           tells GitHub Pages to serve files as they are
assets/
  fonts/            Archivo and JetBrains Mono (woff2, with licences)
  img/l/            large photos (lightbox and main figures)
  img/s/            small photos (cards, strips, thumbnails)
  img/t/            cropped thumbnails for the "Also built" list
  img/j/            cropped image for the journey
  img/og.jpg        link preview image
  video/            short muted clips (mp4) with their poster frames (jpg)
```

## Features

- Turkish / English toggle (remembered; `?lang=tr` or `?lang=en` in the URL also works)
- Light / dark theme (follows the system on first visit, then remembered)
- Responsive from 360 px phones to wide desktops
- Videos play only while visible; `prefers-reduced-motion` turns animations off

## Publishing

Put these files at the root of the `codermery.github.io` repository (replacing the old site) and push to the default branch.
