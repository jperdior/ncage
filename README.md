# Ncage

A joke Chrome extension that replaces **every image** on **every webpage** with a picture of Nicolas Cage.

> Troll your coworkers by making their navigation well caged.

## What it does

Once installed, Ncage injects a content script into every page you visit. Every couple hundred milliseconds it scans the DOM for `<img>` elements and swaps each one's source for a random Nicolas Cage image (from a bundled set of 14 stills and GIFs), while preserving the original element's width and height so layouts stay roughly intact. Newly loaded images are caught too, so infinite-scroll and dynamic pages stay fully caged.

## How it works

The extension is a Manifest V2 Chrome extension with a single content script:

- **`2.0_0/manifest.json`** — declares the content script, injecting `jQuery` and `js/ncage.js` into all frames on all `http`/`https` pages.
- **`2.0_0/js/ncage.js`** — every 200 ms, iterates over all `<img>` tags. Any image not yet tagged with the `caged` class gets:
  - a random image picked from `img/1.jpg`–`img/10.jpg` (numbers < 11) or `img/11.gif`–`img/14.gif` (GIFs),
  - its original dimensions reapplied,
  - the `caged` class added so it isn't processed again.
- **`2.0_0/img/`** — the 14 Nicolas Cage images (10 JPGs + 4 GIFs).
- **`2.0_0/icons/`** — extension icons (16/48/128 px).

## Installation (developer mode)

1. Open Chrome and go to `chrome://extensions`.
2. Enable **Developer mode** (top right).
3. Click **Load unpacked** and select the `2.0_0/` directory.
4. Browse any page — enjoy the Cage.

To stop, disable or remove the extension from `chrome://extensions`.

## Notes

- This is a **Manifest V2** extension. Manifest V2 is deprecated in modern Chrome, so loading it may require an older Chromium-based browser or additional flags.
- The extension requests broad host access (`http://*/*`, `https://*/*`) because it runs on every page by design.
- For entertainment purposes only. 🎭

## Project layout

```
ncage/
└── 2.0_0/
    ├── manifest.json      # extension manifest (v2)
    ├── js/
    │   ├── ncage.js       # the image-swapping content script
    │   └── jquery-1.10.2.js
    ├── img/               # Nicolas Cage images (1-14)
    ├── icons/             # extension icons
    └── nbproject/         # NetBeans project files
```
