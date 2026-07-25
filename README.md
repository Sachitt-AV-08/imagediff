# imagediff

![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue)
![License MIT](https://img.shields.io/badge/License-MIT-green)
![COSMIC Ecosystem](https://img.shields.io/badge/COSMIC-Ecosystem-purple)

Visual before/after image comparison with an interactive slider overlay. Zero dependencies, single-file, works offline.

## Features

- **Slider overlay** — drag a vertical divider to reveal before/after in place
- **Drag & drop** — drop two images directly onto the viewer
- **File picker fallback** — labeled buttons for explicit before/after selection
- **Touch support** — works on mobile with touch-drag
- **Labels** — persistent "Before" / "After" badges on each side
- **Pure HTML/JS** — no frameworks, no build step, no network requests

## Quick Start

```bash
git clone https://github.com/Sachitt-AV-08/imagediff.git
cd imagediff
python -m http.server 8000
# Open http://localhost:8000
```

## Install

No installation required. Open `index.html` directly in any modern browser, or serve it locally:

```bash
python -m http.server 8000
```

## Usage

1. Open the page in a browser.
2. Drag two images onto the drop zone, or use the **Before** / **After** file buttons.
3. Drag the blue slider left/right to compare.
4. On mobile, touch and slide to compare.

## Architecture

```
imagediff/
└── index.html          # Single-file app (HTML + CSS + JS)
```

- **CSS** — dark theme (`#0a0a0f` background), `clip-path: inset()` for the after-mask, absolute-positioned slider with circular handle.
- **JS** — `URL.createObjectURL()` for local images, `mousedown`/`touchstart` listeners for drag, percentage-based clip-path update on pointer move.

No external assets, no CDN calls, fully offline.

## Requirements

| Component | Required | Notes |
|---|---|---|
| Modern browser | Yes | Chrome, Firefox, Safari, Edge |
| Python 3.x | Optional | Only for local `http.server` hosting |
| Internet | No | Fully offline after page load |

## Browser Compatibility

| Browser | Status |
|---|---|
| Chrome 90+ | Supported |
| Firefox 90+ | Supported |
| Safari 14+ | Supported |
| Edge 90+ | Supported |

Tested on desktop and mobile. Touch events use `touchstart`/`touchmove`/`touchend` for iOS and Android.

## Use Cases

| Scenario | How |
|---|---|
| Model output comparison | Diff original vs. generated image |
| Style transfer preview | Before/after artistic filters |
| Retouching review | Compare edits on photos |
| A/B design testing | Slider between two mockups |

## License

MIT — see [LICENSE](LICENSE) for details.

## Author

A.V. Sachitt — [GitHub](https://github.com/Sachitt-AV-08)
