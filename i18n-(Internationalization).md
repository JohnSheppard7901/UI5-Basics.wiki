## 1. Überblick

i18n („internationalization“) in SAP UI5 beschreibt die Trennung von **UI-Texten und Code**, sodass Anwendungen problemlos in mehrere Sprachen übersetzt werden können, ohne den Code zu verändern.

UI5 verwendet dafür sogenannte **Resource Bundles**, die in `.properties` Dateien gespeichert werden.

i18n wird nicht im `<mvc:View>`-Tag aktiviert, sondern in `manifest.json` konfiguriert.

---

## 2. Grundprinzip

Statt Texte direkt im Code zu definieren:

```xml
<Text text="Email" />
```
wird ein Key verwendet:
```xml
<Text text="{i18n>user.login.email}" />
```

Der eigentliche Text kommt aus einer i18n-Datei:

`i18n.properties`
```properties
user.login.email=Email

error.validation.required=Field is required
error.validation.email=Invalid email
```
`i18n_de.properties`
```properties
user.login.email=Email

error.validation.required=Feld ist erforderlich
error.validation.email=Ungültige E-Mail
```

**Die Verwendung von Punkten ist eine bewährte Konvention, um Keys logisch zu strukturieren.**

---

## 3. i18n mit Parametern
## 4. Verwendung im Controller




# SAP UI5 i18n – Internationalisierung

## 1. Überblick
i18n („internationalization") in SAP UI5 beschreibt die Trennung von **UI-Texten und Code**, sodass Anwendungen problemlos in mehrere Sprachen übersetzt werden können, ohne den Code zu verändern.
UI5 verwendet dafür sogenannte **Resource Bundles**, die in `.properties` Dateien gespeichert werden.
i18n wird nicht im `<mvc:View>`-Tag aktiviert, sondern in `manifest.json` konfiguriert.

---

## 2. Grundprinzip
Statt Texte direkt im Code zu definieren:
```xml
<Text text="Email" />
```
wird ein Key verwendet:
```xml
<Text text="{i18n>user.login.email}" />
```
Der eigentliche Text kommt aus einer i18n-Datei:

`i18n.properties`
```properties
user.login.email=Email
error.validation.required=Field is required
error.validation.email=Invalid email
```

`i18n_de.properties`
```properties
user.login.email=Email
error.validation.required=Feld ist erforderlich
error.validation.email=Ungültige E-Mail
```

**Die Verwendung von Punkten ist eine bewährte Konvention, um Keys logisch zu strukturieren.**

---

## 3. Konfiguration in der `manifest.json`

i18n wird in der `manifest.json` als globales Model registriert – unter `sap.ui5 > models`:

```json
"models": {
  "i18n": {
    "type": "sap.ui.model.resource.ResourceModel",
    "settings": {
      "bundleName": "influenceportal.i18n.i18n"
    }
  }
}
```

- **`type`** – `ResourceModel` ist der spezielle UI5 Model-Typ für i18n, nicht JSONModel
- **`bundleName`** – der Pfad zur i18n Datei. Das Muster ist immer `projektname.i18n.i18n` – also Projektname + Ordner + Dateiname ohne `.properties`

Da es global in der `manifest.json` registriert ist, steht das i18n Model automatisch in jeder View zur Verfügung – ohne dass man es im Controller manuell setzen muss.

UI5 wählt automatisch die richtige Sprachdatei basierend auf der Browser-Sprache:
- Browser auf Deutsch → `i18n_de.properties`
- Browser auf Englisch → `i18n_en.properties`
- Keine passende Datei gefunden → `i18n.properties` als Fallback

---

## 4. i18n mit Parametern

Manchmal will man in einem Text einen dynamischen Wert einbauen. In der `.properties` Datei verwendet man dafür nummerierte Platzhalter:

```properties
welcome.message=Willkommen, {0}!
error.maxLength=Das Feld darf maximal {0} Zeichen lang sein.
```

Diese Platzhalter funktionieren nicht direkt in der View mit Binding – sie müssen im Controller aufgelöst werden.

---

## 5. Verwendung im Controller

Man holt sich das Resource Bundle aus dem i18n Model und ruft `getText()` auf:

### Ohne Parameter

```typescript
const bundle = this.getView()?.getModel("i18n")?.getResourceBundle();
const message = bundle.getText("error.validation.required");
```

### Mit Parametern

Das zweite Argument von `getText()` ist ein Array mit den Werten die in die Platzhalter eingesetzt werden – `{0}` wird durch den ersten Wert ersetzt, `{1}` durch den zweiten, etc.:

```typescript
const bundle = this.getView()?.getModel("i18n")?.getResourceBundle();
const message = bundle.getText("welcome.message", ["Max"]);
// → "Willkommen, Max!"
```

### Typischer Anwendungsfall

Ein häufiger Einsatz im Controller ist eine Fehlermeldung in einem Dialog:

```typescript
const bundle = this.getView()?.getModel("i18n")?.getResourceBundle();
const message = bundle.getText("error.validation.required");
MessageBox.error(message);
```


