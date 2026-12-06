# X Layout Modifier

A Chrome extension that hides the right sidebar on X (x.com / twitter.com) and widens the main timeline, so posts, images and videos show larger.

## What it does

- Hides the right sidebar (trends, who to follow, search box).
- Widens the page to 1700px, so the main column grows from 600px to about 1444px on a wide screen.
- Lets single videos grow up to the screen height (minus 150px) instead of X's 510px cap. Media keeps its aspect ratio and is never cropped.

Pages without a sidebar, such as Messages, are left unchanged.

## Install

1. Open `chrome://extensions`.
2. Turn on **Developer mode** (top right).
3. Click **Load unpacked** and pick this folder.

There is no build step: the extension is a single CSS file, `content.css`, listed in `manifest.json`.

## After editing

1. Click the reload button on the extension card in `chrome://extensions`.
2. Refresh the X tab.

## When X changes its layout

All rules live in `content.css`, and each rule has a comment explaining which element it targets and why. X's class names are long Tailwind utilities that change often, so the rules select by HTML structure instead:

| Target | Selector |
|---|---|
| Right sidebar | `main ~ aside` |
| Page wrapper (width cap) | `div[class*="max-w-"]:has(main ~ aside)` |
| Grid holding main + sidebar | `div:has(> main ~ aside)` |
| Single video size cap | `main article div[style*="max-width"]` and its `[style*="aspect-ratio"]` child |

If the extension stops working, open an X page, inspect `<main>` and its parents in DevTools, and check which of these selectors no longer match.
