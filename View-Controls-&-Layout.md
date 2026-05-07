Innerhalb einer View – typischerweise im `<content>`-Bereich einer `<Page>` – kommen die eigentlichen UI-Elemente. Diese unterteilen sich in **Layout-Container** (die die Struktur vorgeben) und **Controls** (die eigentlichen UI-Elemente wie Inputs, Buttons, etc.).
 
---
 
## Layout-Container
 
Layout-Container bestimmen wie ihre Kind-Elemente angeordnet werden. Sie haben selbst keine sichtbare Darstellung, sondern geben nur die Struktur vor.
 
### `<VBox>` – Vertical Box
 
Stapelt Elemente **untereinander**. Der am häufigsten verwendete Layout-Container, z.B. für Formulare wo Labels und Inputs untereinander stehen.
 
```xml
<VBox width="100%" height="100%" alignItems="Center" justifyContent="Center">
  <!-- Inhalt -->
</VBox>
```
 
**Wichtige Attribute:**
- **`width`** / **`height`** – Breite und Höhe, z.B. `"100%"` oder `"380px"`
- **`alignItems`** – Ausrichtung quer zur Hauptachse, also horizontal. Z.B. `"Center"` zentriert alle Kinder in der Mitte.
- **`justifyContent`** – Ausrichtung entlang der Hauptachse, also vertikal. Z.B. `"Center"` schiebt alle Kinder in die Mitte.
- **`backgroundDesign`** – Hintergrund des Containers, z.B. `"Solid"`, `"Transparent"`
VBoxen können auch verschachtelt werden – das ist sehr typisch um komplexere Layouts zu bauen.
 
---
 
### `<HBox>` – Horizontal Box
 
Reiht Elemente **nebeneinander** auf. Z.B. für einen Input mit einem Button daneben.
 
```xml
<HBox alignItems="Center">
  <Input width="100%" />
  <Button type="Transparent" icon="sap-icon://show" />
</HBox>
```
 
Die Attribute sind dieselben wie bei `VBox` (`width`, `height`, `alignItems`, `justifyContent`, `backgroundDesign`).
 
#### `layoutData` und `FlexItemData`
 
Innerhalb einer HBox oder VBox kann man auf einem Kind-Element mit `layoutData` steuern wie es sich verhält:
 
```xml
<HBox>
  <Input width="100%">
    <layoutData>
      <FlexItemData growFactor="1"/>
    </layoutData>
  </Input>
  <Button type="Transparent" icon="sap-icon://show" />
</HBox>
```
 
`growFactor="1"` bedeutet: dieses Element soll den gesamten verbleibenden Platz ausfüllen. So nimmt der Input die volle Breite ein während der Button daneben nur so groß ist wie er muss.
 
---
 
### `<FlexBox>`
 
`FlexBox` ist die flexible Variante von `HBox` und `VBox`. Tatsächlich sind `HBox` und `VBox` intern nur Shortcuts für eine `FlexBox` mit fixer Richtung.
 
**Zusätzliches Attribut gegenüber HBox/VBox:**
- **`direction`** – `"Row"` (wie HBox) oder `"Column"` (wie VBox)
- **`wrap`** – mit `"Wrap"` brechen Elemente automatisch in die nächste Zeile um wenn kein Platz mehr ist
In der Praxis: Wenn die Richtung fix ist, lieber `VBox` oder `HBox` verwenden – das ist lesbarer. `FlexBox` macht Sinn wenn `wrap` benötigt wird oder die Richtung dynamisch gesteuert werden soll.
 
---
 
### `<SimpleForm>`
 
`SimpleForm` ist speziell für **Label + Input Paare** gedacht. Man wirft Labels und Inputs einfach abwechselnd rein und er ordnet das automatisch als sauberes Formular an – inklusive responsivem Verhalten.
 
Benötigt einen eigenen Namespace: `xmlns:form="sap.ui.layout.form"`
 
```xml
<form:SimpleForm editable="true" title="Zugangsdaten">
  <Label text="Email" />
  <Input placeholder="Enter email" />
  <Label text="Password" />
  <Input type="Password" />
</form:SimpleForm>
```
 
**Wichtige Attribute:**
- **`editable`** – `true` zeigt die Felder als Eingabefelder, `false` zeigt sie als reinen Text (Anzeigemodus). Praktisch wenn dieselbe Form für Anzeigen und Bearbeiten verwendet wird.
- **`title`** – direkt ein Titel am Formular, ohne extra einen Text-Control darüber setzen zu müssen.
#### `<form:FormContainer>`
 
Für große Formulare kann man mit `FormContainer` Bereiche gruppieren:
 
```xml
<form:SimpleForm editable="true">
  <form:FormContainer title="Zugangsdaten">
    <Label text="Email" />
    <Input placeholder="Enter email" />
  </form:FormContainer>
  <form:FormContainer title="Persönliche Daten">
    <Label text="Vorname" />
    <Input placeholder="Enter name" />
  </form:FormContainer>
</form:SimpleForm>
```
 
---
 
## Controls
 
Controls sind die eigentlichen UI-Elemente – Eingabefelder, Buttons, Texte, etc.
 
### `<Input>`
 
Das am häufigsten verwendete Eingabefeld.
 
```xml
<Input
  id="inpEmail"
  type="Text"
  value="{userModel>/email}"
  placeholder="E-Mail eingeben"
  width="100%"
  valueLiveUpdate="true"
  submit=".onSubmit" />
```
 
**Wichtige Attribute:**
- **`type`** – bestimmt was eingegeben werden kann:
  - `"Text"` – normaler Text (Standard)
  - `"Password"` – versteckt die Eingabe mit Punkten
  - `"Number"` – nur Zahlen
  - `"Email"`, `"Tel"`, `"Url"` – gibt dem Browser einen Hint für die Tastatur, besonders relevant auf Mobile
- **`value`** – der aktuelle Wert des Feldes
- **`placeholder`** – grauer Hinweistext wenn das Feld leer ist
- **`width`** – Breite, z.B. `"100%"` oder `"300px"`
- **`valueLiveUpdate`** – normalerweise aktualisiert sich der Wert erst wenn der User das Feld verlässt. Mit `valueLiveUpdate="true"` passiert das bei jedem Tastendruck sofort.
- **`submit`** – Event das ausgelöst wird wenn der User Enter drückt. Praktisch bei Login-Formularen damit nicht extra der Button geklickt werden muss.
- **`editable`** – `false` macht das Feld nicht bearbeitbar, sieht aber normal aus
- **`enabled`** – `false` deaktiviert das Feld komplett und zeigt es ausgegraut an
---
 
### `<Button>`
 
```xml
<Button
  text="Anmelden"
  type="Emphasized"
  icon="sap-icon://log"
  width="100%"
  press=".onLogin"
  busy="{busyModel>/busy}"
  busyIndicatorDelay="0" />
```
 
**Wichtige Attribute:**
- **`text`** – Beschriftung des Buttons
- **`type`** – visuelles Styling:
  - `"Default"` – normaler Button (Standard)
  - `"Emphasized"` – blauer Button, für die primäre Aktion auf einer Seite
  - `"Transparent"` – kein Hintergrund, nur Text oder Icon
  - `"Ghost"` – durchsichtiger Button mit Rahmen
  - `"Reject"` – roter Button, für destruktive Aktionen (z.B. Löschen)
  - `"Accept"` – grüner Button, für bestätigende Aktionen
- **`press`** – Event beim Klick, zeigt auf eine Funktion im Controller
- **`icon`** – ein Icon das im Button angezeigt wird, z.B. `"sap-icon://show"`. Kann auch ohne `text` verwendet werden.
- **`tooltip`** – Hover-Text, besonders wichtig wenn der Button nur ein Icon hat
- **`width`** – Breite des Buttons
- **`busy`** – wenn `true` zeigt der Button einen Ladeindikator und ist nicht mehr klickbar
- **`busyIndicatorDelay`** – Verzögerung in ms bevor der Ladeindikator erscheint. Mit `"0"` erscheint er sofort.
---
 
### `<Label>`
 
```xml
<Label text="E-Mail" labelFor="inpEmail" required="true" />
```
 
**Wichtige Attribute:**
- **`text`** – der angezeigte Text
- **`labelFor`** – verknüpft das Label mit einem Input per ID. Klick auf das Label setzt den Fokus ins zugehörige Feld. Auch wichtig für Accessibility.
- **`required`** – zeigt ein rotes Sternchen an um Pflichtfelder zu kennzeichnen (`true`/`false`)
---
 
### `<Text>`
 
Reiner Anzeigetext, nicht editierbar.
 
```xml
<Text text="Willkommen zurück" wrapping="true" />
```
 
**Wichtige Attribute:**
- **`text`** – der angezeigte Text
- **`wrapping`** – ob der Text umbricht wenn er zu lang ist (`true`/`false`)
UI5 Styling-Klassen können über `class` gesetzt werden – siehe Abschnitt [UI5 Styling-Klassen](#ui5-styling-klassen).
 
---
 
### `<CheckBox>`
 
```xml
<CheckBox text="Angemeldet bleiben" selected="false" />
```
 
**Wichtige Attribute:**
- **`text`** – Beschriftung neben der Checkbox
- **`selected`** – ob die Checkbox angehakt ist (`true`/`false`)
- **`editable`** – `false` macht die Checkbox nicht veränderbar, sieht aber normal aus
- **`enabled`** – `false` deaktiviert die Checkbox komplett und zeigt sie ausgegraut an
---
 
### `<Link>`
 
Sieht aus wie ein Hyperlink, verhält sich aber wie ein Button innerhalb der App.
 
```xml
<Link text="Jetzt registrieren" press=".onNavToRegister" />
```
 
**Wichtige Attribute:**
- **`text`** – der angezeigte Linktext
- **`press`** – Event beim Klick, zeigt auf eine Funktion im Controller
- **`href`** – für echte URL-Navigation zu externen Seiten. Für Navigation innerhalb der App wird stattdessen `press` verwendet.
---
 
## UI5 Styling-Klassen
 
UI5 bringt eine Reihe eingebauter CSS-Klassen mit die direkt über das `class`-Attribut verwendet werden können. Sie folgen einem konsistenten Benennungsmuster und passen sich automatisch ans aktive UI5-Theme an.
 
### Margin-Klassen
 
Fügen Außenabstand rund um ein Element hinzu:
 
| Klasse | Beschreibung |
|--------|-------------|
| `sapUiTinyMargin` | Sehr kleiner Abstand rundum |
| `sapUiSmallMargin` | Kleiner Abstand rundum |
| `sapUiMediumMargin` | Mittlerer Abstand rundum |
| `sapUiLargeMargin` | Großer Abstand rundum |
 
Mit Richtungsangabe:
- `sapUiSmallMarginTop` – nur oben
- `sapUiSmallMarginBottom` – nur unten
- `sapUiSmallMarginBegin` – nur links (bzw. Start in RTL-Sprachen)
- `sapUiSmallMarginEnd` – nur rechts (bzw. End in RTL-Sprachen)
Das Größen-Präfix (`Tiny`, `Small`, `Medium`, `Large`) funktioniert bei allen Richtungsklassen gleich.
 
### Padding-Klassen
 
Gleiche Logik wie Margin, aber für Innenabstand:
 
| Klasse | Beschreibung |
|--------|-------------|
| `sapUiTinyPadding` | Sehr kleiner Innenabstand rundum |
| `sapUiSmallPadding` | Kleiner Innenabstand rundum |
| `sapUiMediumPadding` | Mittlerer Innenabstand rundum |
| `sapUiLargePadding` | Großer Innenabstand rundum |
 
### Text-Klassen
 
| Klasse | Beschreibung |
|--------|-------------|
| `sapUiSmallText` | Kleinerer Text |
| `sapThemeDarkText` | Dunkle Textfarbe passend zum Theme |
| `sapThemeLightText` | Helle Textfarbe passend zum Theme |
 
### Muster
 
Das Grundmuster ist immer: `sapUi` + Größe + Eigenschaft + (optional) Richtung. Wenn man das einmal kennt, lassen sich die meisten Klassen einfach herleiten.
