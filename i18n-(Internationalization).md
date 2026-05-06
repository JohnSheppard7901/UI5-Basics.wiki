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




