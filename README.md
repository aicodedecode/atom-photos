# ATom Photos

Free, no-upload photo toolkit: resize, compress and convert images right in your browser. EXIF and all other metadata are stripped on every export. Nothing is ever uploaded — 100% private, free forever.

Part of [ATom Tools](https://aicodedecode.github.io/portfolio/) · powered by [profitai.in](https://profitai.in)

## Features

- Batch resize: presets (1920 / 1280 / 1080 / 800 / 640 px) plus custom width, never upscales
- Compress with a quality slider (JPEG / WebP)
- Convert between JPEG, PNG and WebP
- EXIF and metadata stripped automatically on export
- Before/after size readout per image, plus total savings across the batch
- Download each image or all at once
- Paste images straight from the clipboard
- Settings remembered between visits (localStorage)

## Privacy

All processing happens locally in your browser with the Canvas API. No uploads, no accounts, no tracking, no analytics. Animated GIFs are exported as static images.

## Use

Live at https://aicodedecode.github.io/atom-photos/ — or open `index.html` locally.

## Deploy

GitHub Actions workflow deploys to GitHub Pages on every push to `main` (Source: GitHub Actions).
