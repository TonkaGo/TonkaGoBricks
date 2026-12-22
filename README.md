# TonkaGoBricks

Eleven ready-made content blocks for [TonkaGo](https://github.com/TonkaGo/TonkaGoCore).
Each brick is a folder with a manifest and a template, without any Go code.

| Brick | Category | Content | Settings |
|---|---|---|---|
| `headline` | Text | heading | level h2, h3, h4 |
| `text` | Text | unformatted paragraph | – |
| `wysiwyg` | Text | formatted text | – |
| `button` | Navigation | link styled as a button | style: primary, secondary, ghost |
| `link` | Navigation | plain text link | – |
| `image` | Media | image with caption | thumbnail, upload folder |
| `video` | Media | video with poster image | – |
| `gallery` | Media | images side by side | selection or folder, thumbnail, 2 to 4 columns |
| `slider` | Media | images to scroll through | selection or folder, thumbnail |
| `grid` | Layout | two or three text columns, order can be reversed on phones | column layout |
| `richtext` | Text | deprecated, for existing content; use `wysiwyg` for new content | – |

## Add them to a project

As a copy, if you want to adapt the bricks:

```bash
git clone https://github.com/TonkaGo/TonkaGoBricks.git /tmp/bricks
cp -r /tmp/bricks/{headline,text,wysiwyg,button,image,gallery} bricks/
```

As a submodule, if you want to take over updates:

```bash
git submodule add https://github.com/TonkaGo/TonkaGoBricks.git bricks
```

`TONKAGO_BRICKS_DIR` must point to the folder. Then choose **Administration →
Maintenance → Clear cache** in the studio or restart the server. The core never
overwrites existing brick folders.

`tonkago extensions reload` checks the manifests from the command line, for
example in a deployment. It does not change a running server.

The template needs an area where editors insert the bricks:

```html
{{ .Doc.Editable.Area "content" }}
```

## Styling

The CSS that comes with the bricks is in the cascade layer `tonkago-bricks`.
Rules of your theme therefore always win, without `!important`:

```css
.tonkago-button-link { border-radius: 999px; }
```

For colors and spacing, the CSS variables of the bricks are often enough. The CSS
file of each brick shows which ones exist:

```css
:root {
  --tonkago-button-primary-bg: #0a5;
  --tonkago-button-radius: 0;
}
```

If you style everything yourself, leave out the styles in the layout:

```html
{{ .Doc.LayoutStyles "main" "no-brick-css" }}
{{ .Doc.LayoutStyles "main" "no-brick-css:slider,grid" }}
```

The first line leaves out the styles of all bricks, the second only those of the
bricks listed. For a different markup structure, change `render.html` in your
copy.

## Your own bricks

The [brick documentation](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/bricks.md)
contains a guide with a complete example.

Rules for contributions to this repository:

- Write the texts in `brick.json` in English, other languages under
  `translations`.
- Set `icon` and `category`.
- Put styles into a CSS file, no inline styles.
- Output fields through `.Doc.Editable.…`, so that they can be edited in the
  preview.

## License

**Apache License 2.0**, see [LICENSE](LICENSE). The name "TonkaGo" and the logos are trademarks, see [TRADEMARK.md](TRADEMARK.md).

## Browser checks

Run `python3 -m http.server 8099 --bind 127.0.0.1` in this checkout and
open `http://127.0.0.1:8099/tests/slider.html`. Expect PASS for focus,
list semantics, scroll snapping and horizontal movement at 320 and 960 pixels.
The fixture reads the shipped tags and stylesheet. Test actual image data
and edit mode with `TONKAGO_TEST_BRICKS=/path/to/TonkaGoBricks go test ./internal/render -run StarterBrickCompatibility -count=1` in Core.
The link brick stores a flat target and label. The button keeps a nested
link so existing documents retain their fields. Both use the same Link editable.
