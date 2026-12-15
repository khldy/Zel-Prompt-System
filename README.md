# ظل · نظام البرومبت — Zill Prompt System

A static, single-page tool for building on-style image prompts for the ظل (Zill) platform: pick a colour family, light or dark mode, format and ratio, fill in the concept fields, and copy a ready prompt plus family reference images.

## Run locally
Open `index.html` in any modern browser — no build step, no server, no dependencies.
(Click-to-copy images works best when the page is served, e.g. `python3 -m http.server` then open http://localhost:8000.)

## Publish on GitHub Pages
1. Create a repository and upload the contents of this folder (keep the structure as is).
2. Repository → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `/ (root)` → Save.
3. After a minute the site is live at `https://<user>.github.io/<repo>/`.

## Structure
```
index.html            the whole app (HTML, CSS, JS)
refs/                 general style references
refs/fam/             4 light + 4 dark references per family (damir, shams, tayaran, akhila, khafif)
.nojekyll             tells GitHub Pages to serve files as-is
```

## Colour families
| Family | Light | Shade | Main | Dark |
|---|---|---|---|---|
| ضمير مستتر Damir | #EAEDCB | #B2C680 | #7A9E35 | #2B3D1B |
| تحت الشمس Shams | #F5E6C2 | #DCB476 | #C4822A | #4A3213 |
| وضع الطيران Tayaran | #E0E3D8 | #95B1A8 | #4A7F78 | #1A2841 |
| أخيلة Akhila | #E9E1EB | #B6A4CC | #8366AE | #2E2248 |
| خفيف الظل Khafif | #D4E8F4 | #85B7D4 | #2587B5 | #123B5C |

Shared accent «ضوء»: #E5A34B

## Typeface
The page uses IBM Plex Sans Arabic from Google Fonts (open licence). The proprietary Al Jazeera typeface is not included in this repository.
