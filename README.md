# Button Library
100 plain HTML/CSS buttons, no framework and no JavaScript needed. 50 color themes and 50 button types (variants, sizes, shapes, icons, status, app actions).

## Preview
![Button Library gallery](screenshots/gallery.png)

![Button examples](screenshots/buttons-preview.png)

## Quick start
1. Copy `style.css` into your project and link it.
2. Combine classes: `<button class="btn btn--royal-blue fx-lift">Save</button>`

## Class system
| Layer | Classes |
| --- | --- |
| Color (required) | `btn--royal-blue`, `btn--emerald`, `btn--pure-black`... |
| Effect | `fx-lift`, `fx-shadow`, `fx-scale` |
| Variant | `btn--outline`, `btn--soft`, `btn--ghost`, `btn--link`, `btn--elevated`, `btn--gradient`, `btn--press`, `btn--sweep`, `btn--glow` |
| Size | `btn--xs`, `btn--sm`, `btn--lg`, `btn--xl` |
| Shape | `btn--pill`, `btn--sharp`, `btn--round`, `btn--block`, `btn--icon`, `btn--circle`, `btn--fab` |
| State preview | `is-hover`, `is-active`, `is-focus` |

Every color class only sets CSS variables (`--bg`, `--tx`, `--bd`, `--hbg`, `--htx`, `--abg`, `--dbg`), so you can add your own brand color in one line.

## Structure
```
index.html        gallery with search, side menu, live states and ZIP downloads
style.css         the full library
gallery.css       styles of the gallery page only
fonts/            self-hosted Bricolage Grotesque and Instrument Sans (SIL OFL)
screenshots/      preview images used in this README
downloads/        one ZIP per button (index.html + style.css) and all-buttons.zip
<category>/<nn-name>/   standalone page for each button
```

## Categories
| Category | Buttons | Folder |
| --- | --- | --- |
| Neutral Colors | 5 | `01-neutral/` |
| Blue Colors | 5 | `02-blue/` |
| Purple Colors | 5 | `03-purple/` |
| Green Colors | 5 | `04-green/` |
| Red Colors | 5 | `05-red/` |
| Orange Colors | 5 | `06-orange/` |
| Yellow Colors | 5 | `07-yellow/` |
| Pink Colors | 5 | `08-pink/` |
| Earthy Colors | 5 | `09-earthy/` |
| Modern Special Colors | 5 | `10-modern-special/` |
| Style Variants | 10 | `11-style-variants/` |
| Sizes & Shapes | 10 | `12-sizes-shapes/` |
| Icon Buttons | 10 | `13-icon-buttons/` |
| Status & Feedback | 10 | `14-status-feedback/` |
| App & Website Actions | 10 | `15-app-actions/` |