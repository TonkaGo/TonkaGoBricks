# TonkaGoBricks

Starter set of TonkaGo bricks (area extensions). A brick is a folder with
a `brick.json` manifest and a `render.html` view template — no code
needed. See [BRICKS.md](BRICKS.md) for the manifest contract
and brick templates. The core repository documents
[editables](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/editables.md).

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

Point `TONKAGO_BRICKS_DIR` at the folder and reload extensions in the
studio (Verwaltung → Erweiterungen neu laden) after changes — no
restart needed. The core never overwrites existing brick folders.

This repository ships only the starter set (`image`, `headline`,
`richtext`, `link`, `gallery`, `wysiwyg`). Bundle-specific bricks
(shop, newsletter signup) ship inside their bundles' binaries; a
project folder with the same key overrides the bundle brick — see
`BRICKS.md` §Bundle-Bricks.

The `wysiwyg` brick is a minimal example of a brick field using the same
inline WYSIWYG editor as `.Doc.Editable.Wysiwyg`; `richtext` remains available as
the existing equivalent example.
