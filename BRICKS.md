# Bricks als Erweiterungen

Bricks sind **Ordner-Erweiterungen**: Der Server lädt beim Start die
Brick-Ordner ohne Code-Änderung oder Neubau. Ein kaputter Ordner wird mit
Log-Warnung übersprungen.

## Ordnerlayout

Das Brick-Set liegt im Kundenprojekt unter `templates/areas/` (Starter-Set:
github.com/TonkaGo/TonkaGoBricks). Die Ordner sind konfigurierbar:

```
templates/
├── areas/                     # Bricks (TONKAGO_BRICKS_DIR)
│   └── <key>/
│       ├── brick.json         # Manifest: key, label, description, fields
│       └── render.html        # View-Template (html/template)
└── ...                        # Site-Theme (TONKAGO_THEMES_DIR)
```

Das Brick-Starterset wird separat bereitgestellt; der Core schreibt keine
Bricks in `TONKAGO_BRICKS_DIR`. Betreiber können die Erweiterungen frei
ändern, löschen und ergänzen.

## Bundle-Bricks und Projekt-Override

Einige Bricks gehören zu einem Bundle und werden **im Binary**
mitgeliefert statt auf Disk (Shop: `shop-product-list`, `shop-cart`,
`shop-add-to-cart`; Newsletter: `newsletter-signup`). Die
Lade-Reihenfolge ist: Bundle-Bricks zuerst, dann die Disk-Ordner aus
`TONKAGO_BRICKS_DIR` — ein Ordner mit demselben Schlüssel
**überschreibt** den Bundle-Brick vollständig (Manifest, Template,
CSS/JS); löscht man den Ordner, greift wieder der Bundle-Brick.
Deklarierte CSS/JS-Dateien werden über `/brick-assets/<key>/<file>`
zuerst von Disk, dann aus der Bundle-Herkunft ausgeliefert.

Dieses Repository enthält nur das **Starter-Set** (`image`, `headline`,
`richtext`, `link`, `gallery`, `wysiwyg`) als reine Disk-Erweiterungen;
es ist kein Bundle und wird vom Projekt als `TONKAGO_BRICKS_DIR`
eingebunden.

Die eigenständige Editable-Referenz befindet sich im
[Core-Repository](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/editables.md).
Auch Brick-Templates können `.Doc.Translation.Translate "Text"` beziehungsweise
`.Doc.Translation.Translate "Text" "bereich"` aufrufen. Die Galerie verwendet dies für
ihren Leerzustand; Bereiche und automatische Erfassung sind in der
[Übersetzungsreferenz](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/translations.md)
beschrieben.

Manifesttexte sind Englisch und werden über stabile Schlüssel
übersetzt: `brick.<key>.label`, `brick.<key>.description`,
`brick.<key>.fields.<feld>.label` und
`brick.<key>.settings.<feld>.options.<wert>.label` (Optionwert
URL-codiert). Ohne Übersetzung zeigt das Studio den Manifesttext; die
Kataloge werden beim Start automatisch ergänzt (siehe
[Übersetzungsreferenz](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/translations.md)).

## Manifest (`brick.json`)

```json
{
  "key": "teaser",
  "label": "Teaser",
  "description": "Kurzer Teaser mit Link",
  "fields": [
    { "name": "text", "type": "input", "label": "Text" },
    { "name": "target", "type": "input", "label": "Ziel-URL" }
  ]
}
```

- `key`: Kleinbuchstaben/Ziffern/`-`/`_`, einmalig (Ordnername ist
  Fallback)
- `fields[].type`: `input` (Studio-Input), `textarea` (Studio-Textarea),
  `wysiwyg` (gemeinsamer Inline-Editor), `asset`
  (Drop-Ziel für Asset-Drag&Drop), `assetlist`, `link`

Die Starter-Bricks `richtext` und `wysiwyg` rufen `.Doc.Editable.Wysiwyg` im
Template auf; `headline` verwendet `.Doc.Editable.Input`. Damit erzeugt derselbe
Renderer wie für Seiten die Editmode-Marker und die öffentliche Ausgabe.
Auch `.Doc.Editable.Textarea` steht für Brick-Textfelder bereit. Die Feldwerte bleiben
in den bestehenden Brick-Daten gespeichert.

### WYSIWYG-Werkzeugleiste

Die angezeigten Funktionen können im WYSIWYG-Feld des Manifests definiert
oder ausdrücklich im Template übergeben werden:

```json
{ "name": "text", "type": "wysiwyg", "toolbar": ["bold", "italic", "link", "internalLink"] }
```

```html
{{ .Doc.Editable.Wysiwyg "text" (dict "toolbar" (slice "bold" "italic")) }}
```

Eine Template-Option hat Vorrang vor dem Manifest.
Ohne `toolbar` erscheint die vollständige Leiste; `[]` blendet sie aus,
der Text bleibt bearbeitbar. Die Reihenfolge der Funktionen bleibt die
Standardreihenfolge. Ungültige Namen oder Werte zeigen im Editmode einen
Fehler und das betreffende Feld wird nicht als Editor initialisiert.
Die unterstützten Namen stehen in der Editable-Referenz des Core-Repos.

Die Auswahl steuert nur die sichtbaren Bedienelemente, nicht Tastatur,
Einfügen oder erlaubtes HTML. Die serverseitige HTML-Allowlist bleibt
unabhängig davon maßgeblich.

### Brick-Einstellungen

Optional deklariert `settings` Felder für den Einstellungsdialog des
jeweiligen Blocks. Die Werte werden zusammen mit den anderen Brick-Daten
gespeichert und sind im Template unter ihrem Namen verfügbar:

```json
{
  "key": "gallery",
  "label": "Galerie",
  "fields": [{ "name": "asset_ids", "type": "assetlist" }],
  "settings": [
    { "name": "folder_id", "label": "Bilderordner", "type": "asset_folder", "recursive": true },
    { "name": "color", "label": "Hintergrund", "type": "select", "options": [
      { "value": "light", "label": "Hell" },
      { "value": "dark", "label": "Dunkel" }
    ] },
    { "name": "thumbnail", "label": "Thumbnail", "type": "thumbnail" }
  ]
}
```

`select` speichert den gewählten Optionswert als String; `asset_folder`
speichert die Asset-Ordner-ID als String. Das Template übergibt den Ordner
ausdrücklich an `.Doc.Asset.Descendants`, um Bilder einschließlich
Unterordner auszugeben. `recursive: true` verlangt beim Speichern Lese-
und Listenrechte für alle Unterordner und Leserechte für deren Bilder.
Ordner, seine Bildinhalte und die Auswahlwerte
werden beim Speichern, Veröffentlichen und Wiederherstellen geprüft.
Beim Speichern sind Listen- und Leserechte auf den Ordner sowie Leserechte
auf seine Bilder erforderlich. Veröffentlichte Galerien zeigen
die aktuellen Bilder auch aus Unterordnern; spätere Änderungen wirken
sich somit auf die öffentliche Seite aus. Die Vorschau zeigt nur Bilder,
die der angemeldete Benutzer lesen darf. Ein fehlender Ordner führt zu
einem Renderfehler statt zu einer stillschweigend leeren Galerie.
Ordnerreferenzen registrierter Brick-Typen erscheinen in der
Abhängigkeitsanzeige; der Löschschutz berücksichtigt veröffentlichte
Inhalte und Entwürfe. Erzwungenes Löschen kann trotzdem zu einem
Renderfehler führen. Wird eine Brick-Erweiterung entfernt, können ihre
Einstellungen nicht mehr als Ordnerreferenzen erkannt werden.
Nicht mehr verfügbare Select-Werte müssen vor dem Speichern korrigiert
werden. Ohne gewählten Ordner bleibt die bestehende manuelle Bilderliste
der Beispielgalerie erhalten. Die Vorschau aktualisiert sich nach dem
manuellen Speichern des Dokuments.
Eine `thumbnail`-Einstellung wählt eine benannte Thumbnail-Konfiguration;
leer verwendet `thumb`. Pro Brick ist eine solche Einstellung möglich.
Die Auswahl wird beim Speichern serverseitig geprüft. Ein ausdrücklich an
`.Doc.Asset.Descendants` übergebener Ordner ersetzt die manuelle Liste auch dann,
wenn er leer ist.

Für frei kombinierbare Elementarten und Untertypen gibt es den
Einstellungstyp `element`:

```json
{
  "name": "target",
  "type": "element",
  "label": "Ziel",
  "allowed": ["asset", "document", "object"],
  "allowed_asset_types": ["folder", "image"],
  "allowed_document_types": ["page", "snippet"],
  "allowed_object_types": ["folder", "object"],
  "allowed_classes": ["product"]
}
```

Jede Liste kann mehrere Werte enthalten; eine fehlende oder leere Liste
schränkt die jeweilige Auswahl nicht ein. `allowed_classes` begrenzt
Objekte anhand des Klassenschlüssels oder -namens, nicht Objektordner.
Nicht auswählbare Ordner bleiben zur Navigation sichtbar. Gespeichert wird
`{"type":"asset","id":123}`, beim Leeren `null`. Die Auswahl und die
Zugriffsrechte werden serverseitig bei Speichern, Veröffentlichen und
Wiederherstellen geprüft; Referenzen werden im Löschschutz berücksichtigt.
Für die reine Asset-Ordnerauswahl bleibt `asset_folder` verfügbar.

## View-Template (`render.html`)

`html/template` mit `{{ . }}` = Brick-Daten:

- `{{ .text }}` — Feldwert, automatisch HTML-escaped
- `{{ html .text }}` — Feldwert als rohes HTML (für wysiwyg) — nur für wysiwyg-Feldwerte; der Renderer sanitisiert diese Werte zusätzlich bei der Ausgabe. Eingabefelder niemals durch `html` schleusen (XSS).
- Bild- und Link-Ausgabe werden ausdrücklich über `.Doc` aufgerufen; aus
  Feldnamen wie `asset_id` werden keine Ausgabevariablen mehr abgeleitet.

Ein Bild-Editable kann ausdrücklich mit dem gemeinsamen Renderer platziert
werden. Der Beispiel-Brick übergibt den Wert seiner Einstellung
`upload_folder_id` als Option `uploadFolderID`:

```html
{{ $thumbnail := "thumb" }}
{{ if .thumbnail }}{{ $thumbnail = .thumbnail }}{{ end }}
{{ .Doc.Editable.Image "asset_id" (dict "thumbnail" $thumbnail "uploadFolderID" .upload_folder_id "flat" true) }}
```

Entwickler können die Option im Template ändern oder weglassen; ein
gleichnamiges Datenfeld allein setzt kein Upload-Ziel. Ohne Option wird
der Asset-Ordner `uploads` verwendet. Nach Änderung einer Brick-Einstellung
die Seite speichern, damit die Vorschau das Template erneut rendert.
Wie beim Seiten-Editable werden Bilddaten, Alt-Text und Bildbearbeitung
über denselben Renderer und Studio-Handler verarbeitet. `flat` erhält die
vorhandene flache Speicherung des Beispiel-Bricks; ohne diese Option liegt
der vollständige Bild-Payload unter dem angegebenen Feldnamen.

```html
{{ $asset := .Doc.Asset }}
{{ $images := slice }}
{{ if .folder_id }}{{ $images = $asset.Descendants .folder_id "image" }}{{ else }}{{ $images = $asset.List .asset_ids }}{{ end }}
{{ range $images }}
  {{ if .IsImage }}
    {{ $thumb := $asset.Thumbnail .ID "thumb" }}
    {{ $thumb.HTML (dict "alt" .Alt) }}
  {{ end }}
{{ end }}
```

`.Doc.Asset.Children` listet direkte Kinder, `.Doc.Asset.Descendants` auch
Nachfahren; der optionale Typfilter erlaubt `folder`, `image`, `document`,
`video`, `audio` und `other`. Die Vorschau berücksichtigt Lese- und
Listenrechte. `.Doc.Asset.List` löst manuell gespeicherte IDs auf.

`allowed_asset_types` an `asset`- und `assetlist`-Feldern begrenzt die beim
Speichern, Veröffentlichen und Wiederherstellen erlaubten Asset-Untertypen.
Die Felddefinitionen werden auch für den Asset-Löschschutz verwendet.
Ein Link mit eigenen Daten pro Feld wird mit `.Doc.Editable.Link "name"` platziert;
`(dict "flat" true)` erhält bei älteren Bricks die flachen Linkdaten.
`.Doc.Editable.Select` und `.Doc.Editable.Value` stehen ebenfalls zur Verfügung; registrierte
eigene Editables lassen sich mit `.Doc.Editable.Custom "typ" "name"` platzieren und
speichern ihr Datenobjekt unter diesem Namen. Die Namensräume
(`.Doc.Editable`, `.Doc.Asset`, `.Doc.Object`) sind in `docs/editables.md`
beschrieben.

## Area im Seitentemplate

`{{ .Doc.Editable.Area "content" }}` platziert eine Brick-Area im Seitentemplate.
Studio zeigt die enthaltenen Bricks dort zur Bearbeitung an; öffentlich
wird ihr Inhalt direkt in die Seite gerendert.

## Laden und Neuladen

- **Start:** `LoadAreaBricks($TONKAGO_BRICKS_DIR)`
- **Ohne Neustart:** Studio → Verwaltung → Erweiterungen neu laden
  (`POST /admin/api/v1/extensions/reload`, Recht `settings.manage`)
- **API:** `GET /admin/api/v1/bricks`
