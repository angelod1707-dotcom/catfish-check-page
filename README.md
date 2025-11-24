# Catfish Check: static HTML page

![stack](https://img.shields.io/badge/stack-static%20HTML%20page-blue) ![license](https://img.shields.io/badge/license-MIT-green)

Someone new keeps dodging video calls. Before you get attached, see where their photos show up. This repo is a static HTML page for people who suspect a dating profile is fake, with the face search widget on the page.

> Written for a real page, kept deliberately small.

## Setup

1. Open `index.html` in a browser, or serve the folder with `python -m http.server`.
2. Set your code: `node tools/set-ref.mjs YOURREFCODE`.

```bash
python -m http.server 8080
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

One `index.html` and a stylesheet. The widget snippets are pasted as-is. `tools/set-ref.mjs` swaps your referral code into every file in one go.

## Good to know

- The widget scripts load from faceseek.online, so the page needs internet access.
- A strict Content-Security-Policy has to allow `script-src https://www.faceseek.online`.

A profile photo turning up under another name is a warning sign, not a verdict.

A similar-looking face is not proof of identity. Notes on responsible use: [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- Dark theme
- Cookie-free analytics snippet
- A second page with usage tips

## See also

Hosted option: FaceSeek has a developer API, documented at https://www.faceseek.online/resources#api.

## License

MIT
