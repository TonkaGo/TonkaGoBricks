# TonkaGoBricks

Starter set of TonkaGo bricks (area extensions). A brick is a folder with
a `brick.json` manifest and a `render.html` view template — no code
needed. See `docs/bricks.md` in the core repository for the manifest
contract and template functions.

## Usage in a client project

Reference this repository from your project, either as a git submodule
under `templates/areas/` (shared updates) or as a plain copy
(customer-owned, free to change):

```bash
# as submodule
git submodule add https://github.com/TonkaGo/TonkaGoBricks.git templates/areas
# or as copy
cp -r TonkaGoBricks/* templates/areas/
```

Point `TONKAGO_BRICKS_DIR` at the folder (default in the skeleton:
`./templates/areas`) and reload extensions in the studio
(Verwaltung → Erweiterungen neu laden) after changes — no restart
needed. The core never overwrites existing brick folders.

## Manifest conventions

- English base texts in `brick.json`; other languages under
  `translations` (`label`, `description`, `fields.<name>.label`,
  `settings.<name>.label`, `…options.<value>.label`).
- `icon` (Material Symbols name) and `category` (`text`, `media`,
  `layout`, `navigation`, …) for the studio palette.
- Styles go into a CSS file declared in `css` (no inline styles); the
  core includes it on every page that uses the brick.
- `richtext` is deprecated (duplicate of `wysiwyg`) and only kept so
  existing content still renders.

| Brick | Category | Notes |
|---|---|---|
| headline | text | `level` setting h2/h3/h4 |
| text | text | plain textarea |
| wysiwyg | text | rich text |
| button | navigation | link editable, `style` setting (primary/secondary/ghost) |
| link | navigation | plain text link |
| image | media | asset + caption, thumbnail setting |
| video | media | video asset with poster |
| gallery | media | images or folder (settings), 2–4 columns |
| slider | media | images or folder (settings), scroll-snap |
| grid | layout | 2 or 3 rich-text columns, optional mobile reverse |

## Lizenz

**Apache License 2.0** – siehe [LICENSE](LICENSE). Der Name "TonkaGo" und die Logos sind Marken, siehe [TRADEMARK.md](TRADEMARK.md).
