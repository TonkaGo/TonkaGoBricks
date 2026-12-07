# TonkaGoBricks

Starter set of TonkaGo bricks (area extensions). A brick is a folder with
a `brick.json` manifest and a `render.html` view template — no code
needed. See `docs/bricks.md` in the core repository for the manifest
contract and template functions.

The gallery supports an optional asset-folder setting and a background
select. A selected folder supplies its direct image children; without a
folder, the existing manual image list remains in use.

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
