# TonkaGoBricks

Elf fertige Inhaltsblöcke für [TonkaGo](https://github.com/TonkaGo/TonkaGoCore).
Jeder Brick ist ein Ordner mit Beschreibung und Template, ganz ohne Go-Code.

| Brick | Kategorie | Inhalt | Einstellungen |
|---|---|---|---|
| `headline` | Text | Überschrift | Ebene h2, h3, h4 |
| `text` | Text | unformatierter Absatz | – |
| `wysiwyg` | Text | formatierter Text | – |
| `button` | Navigation | Link als Schaltfläche | Stil: primary, secondary, ghost |
| `link` | Navigation | einfacher Textlink | – |
| `image` | Medien | Bild mit Unterschrift | Vorschaubild, Upload-Ordner |
| `video` | Medien | Video mit Standbild | – |
| `gallery` | Medien | Bilder nebeneinander | Auswahl oder Ordner, Vorschaubild, 2 bis 4 Spalten |
| `slider` | Medien | Bilder zum Durchblättern | Auswahl oder Ordner, Vorschaubild |
| `grid` | Layout | zwei oder drei Textspalten, auf dem Handy umkehrbar | Aufteilung |
| `richtext` | Text | veraltet, für bestehende Inhalte; neu `wysiwyg` verwenden | – |

## Einbauen

Als Kopie, wenn du die Bricks anpassen willst:

```bash
git clone https://github.com/TonkaGo/TonkaGoBricks.git /tmp/bricks
cp -r /tmp/bricks/{headline,text,wysiwyg,button,image,gallery} bricks/
```

Als Submodul, wenn du Aktualisierungen übernehmen willst:

```bash
git submodule add https://github.com/TonkaGo/TonkaGoBricks.git bricks
```

`TONKAGO_BRICKS_DIR` muss auf den Ordner zeigen. Danach im Studio den **Cache
leeren** oder `tonkago extensions reload` ausführen. Der Core überschreibt
vorhandene Brick-Ordner nie.

Im Template braucht es einen Bereich, in den Redakteure die Bricks einfügen:

```html
{{ .Doc.Editable.Area "content" }}
```

## Gestalten

Das mitgelieferte CSS liegt in der Kaskadenebene `tonkago-bricks`. Regeln deines
Themes gewinnen darum immer, ohne `!important`:

```css
.tonkago-button-link { border-radius: 999px; }
```

Für Farben und Abstände reichen oft die CSS-Variablen der Bricks. Welche es gibt,
steht in der CSS-Datei des jeweiligen Bricks:

```css
:root {
  --tonkago-button-primary-bg: #0a5;
  --tonkago-button-radius: 0;
}
```

Wer alles selbst gestaltet, lässt die Styles im Layout weg:

```html
{{ .Doc.LayoutStyles "main" "no-brick-css" }}
{{ .Doc.LayoutStyles "main" "no-brick-css:slider,grid" }}
```

Für andere Markup-Strukturen die `render.html` in deiner Kopie ändern.

## Eigene Bricks

Eine Anleitung mit vollständigem Beispiel steht in der
[Brick-Dokumentation](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/bricks.md).

Regeln für Beiträge in diesem Repo:

- Texte in `brick.json` auf Englisch, andere Sprachen unter `translations`.
- `icon` und `category` angeben.
- Styles in eine CSS-Datei, keine Inline-Styles.
- Felder über `.Doc.Editable.…` ausgeben, damit sie in der Vorschau bearbeitbar
  sind.

## Lizenz

**Apache License 2.0** – siehe [LICENSE](LICENSE). Der Name "TonkaGo" und die Logos sind Marken, siehe [TRADEMARK.md](TRADEMARK.md).
