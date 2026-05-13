Ein Fragment ist ein wiederverwendbares View-Teilstück. Es ist wie eine normale XML-View, aber ohne eigenen Controller und ohne `<mvc:View>` als Wurzelelement. Man kann es in mehreren Views einbinden oder dynamisch aus dem Controller laden.

Der häufigste Anwendungsfall ist der **Dialog** – statt einen Dialog direkt in die View zu schreiben und sie damit unübersichtlich zu machen, lagert man ihn in ein eigenes Fragment aus.

---

## Aufbau einer Fragment-Datei

Eine Fragment-Datei hat die Endung `.fragment.xml` und verwendet `<core:FragmentDefinition>` als Wurzelelement:

`HelpDialog.fragment.xml`:
```xml
<core:FragmentDefinition
  xmlns="sap.m"
  xmlns:core="sap.ui.core">
  <Dialog title="Hilfe">
    <content>
      <Text text="Hier steht der Hilfetext." />
    </content>
    <buttons>
      <Button text="Schließen" press=".onCloseDialog" />
    </buttons>
  </Dialog>
</core:FragmentDefinition>
```

Der Fragment-Dateiname und der Ordnerpfad bestimmen den Namen unter dem es im Controller geladen wird – analog zur View-Struktur im Projekt.

---

## Fragment im Controller laden und öffnen

Das Fragment wird im Controller dynamisch geladen und geöffnet. Wichtig dabei ist dass es nur **einmal geladen** und danach wiederverwendet wird.

Die Eigenschaft für den Dialog muss am Anfang der Klasse deklariert werden, da `Fragment.load` einen generischen Typ zurückgibt ist außerdem ein Cast auf den konkreten Typ notwendig:


```typescript
import Controller from "sap/ui/core/mvc/Controller";
import Fragment from "sap/ui/core/Fragment";
import Dialog from "sap/m/Dialog";

export default class HelpController extends Controller {

  private helpDialog?: Dialog;

  async onOpenDialog(): Promise {
    if (!this.helpDialog) {
      this.helpDialog = await Fragment.load({
        id: this.getView()?.getId(),
        name: "influenceportal.view.HelpDialog",
        controller: this
      }) as Dialog;
      this.getView().addDependent(this.helpDialog);
    }
    this.helpDialog.open();
  }
}
```

**Was hier passiert:**
- **`if (!this.helpDialog)`** – der Dialog wird nur beim ersten Aufruf geladen, danach wird die bereits erstellte Instanz wiederverwendet
- **`Fragment.load`** – lädt die Fragment-Datei. `name` ist der vollständige Pfad analog zur Projektstruktur, `controller: this` gibt dem Fragment Zugriff auf den Controller damit Events wie `.onCloseDialog` funktionieren
- **`id: this.getView()?.getId()`** – verwendet die View-ID als Präfix für alle Control-IDs im Fragment. Dadurch können Controls per `this.byId(...)` gefunden werden und es gibt keine ID-Konflikte wenn das Fragment in mehreren Views genutzt wird
- **`as Dialog`** – `Fragment.load` gibt `UI5Element | UI5Element[]` zurück, der Cast ist nötig damit TypeScript `.open()` und `.close()` kennt
- **`addDependent`** – verknüpft den Dialog mit der View. Dadurch wird er automatisch mitbereinigt wenn die View zerstört wird, und er übernimmt z.B. auch das Model der View

---


## Fragment schließen

Der Schließen-Button im Fragment ruft `.onCloseDialog` auf – diese Funktion muss im Controller der View definiert sein:

```typescript
onCloseDialog(): void {
  this.helpDialog.close();
}
```

---

## Wann Fragments verwenden

- **Dialogs** – der klassische Anwendungsfall. Hält die View übersichtlich.
- **Wiederverwendbare UI-Teile** – wenn derselbe UI-Block in mehreren Views vorkommt, kann er als Fragment ausgelagert und mehrfach eingebunden werden.