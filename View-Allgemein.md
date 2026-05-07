# SAP UI5 View – Aufbau & Grundlagen

Eine **View** in SAP UI5 ist die Darstellungsschicht einer Anwendung. Sie definiert, was der User sieht – also die gesamte UI-Struktur einer Seite oder eines Bereichs. Views arbeiten im MVC-Pattern (Model–View–Controller) zusammen: Die View kümmert sich nur ums Layout, der Controller um die Logik, und das Model um die Daten.

Views in UI5 können in verschiedenen Formaten erstellt werden (XML, JSON, HTML, JS), aber **XML-Views** sind der Standard und werden von SAP empfohlen – sie sind übersichtlich, deklarativ und gut lesbar.

---


## `<mvc:View>` – Das Wurzelelement

Jede XML-View beginnt mit dem `<mvc:View>`-Tag. Es ist das **Wurzelelement** der gesamten View-Datei und hat zwei Hauptaufgaben:

1. Es verknüpft die View mit ihrem Controller.
2. Es definiert, welche UI5-Bibliotheken (Namespaces) in dieser View verwendet werden dürfen.

### Grundstruktur

```xml
<mvc:View
  controllerName="influenceportal.controller.Login"
  xmlns:mvc="sap.ui.core.mvc"
  xmlns="sap.m"
  xmlns:core="sap.ui.core">

</mvc:View>
```


### `controllerName`
Gibt den vollständigen Pfad zum zugehörigen Controller an. UI5 lädt diesen Controller automatisch und stellt ihn der View zur Verfügung – Events, Lifecycle-Hooks und Logik laufen dann dort ab.

> Der Pfad entspricht der Ordnerstruktur im Projekt: `influenceportal/controller/Login.controller.ts`

---

### `xmlns:mvc`
Bindet den Namespace für das MVC-Framework selbst ein. Ohne diesen Namespace wäre der `mvc:View`-Tag nicht bekannt.
Das Präfix `mvc` ist dabei frei wählbar, aber `mvc` ist die übliche Konvention.

---

### `xmlns` (Default-Namespace)
Der Namespace ohne Präfix ist der **Standard-Namespace** – alle Tags ohne Präfix werden automatisch dieser Bibliothek zugeordnet. In den meisten UI5-Apps ist das `sap.m`, die Haupt-UI-Bibliothek mit Buttons, Lists, Pages usw.
So kann man einfach `<Button .../>` statt `<m:Button .../>` schreiben.

---

### `xmlns:core`
Bindet die `sap.ui.core`-Bibliothek unter dem Präfix `core` ein. Diese Bibliothek enthält grundlegende Controls und Typen, die nicht zu `sap.m` gehören – z. B. `<core:Icon>` oder `<core:Fragment>`.

---

### Weitere Namespaces

Je nach Bedarf kommen noch weitere `xmlns`-Attribute dazu. Beispiele:

```xml
xmlns:f="sap.f"              
xmlns:form="sap.ui.layout.form"  
xmlns:l="sap.ui.layout"      
```

Das Prinzip ist immer gleich: `xmlns:PRÄFIX="BIBLIOTHEK"` – und dann im XML `<PRÄFIX:Control />`.


---


 
## `<Page>` – Der Seitenrahmen
 
Direkt innerhalb von `<mvc:View>` kommt typischerweise eine `<Page>`. Sie ist der äußere Rahmen der Seite und liefert automatisch eine Titelleiste (Header) oben sowie einen scrollbaren Inhaltsbereich.
 
```xml
<mvc:View ...>
  <Page title="Login">
 
    <headerContent>
      <!-- z.B. Buttons oben rechts im Header -->
    </headerContent>
 
    <content>
      <!-- Hauptinhalt, scrollbar -->
    </content>
 
    <footer>
      <!-- z.B. eine Toolbar mit Buttons unten -->
    </footer>
 
  </Page>
</mvc:View>
```
 
### Aggregations der Page
 
`<headerContent>`, `<content>` und `<footer>` sind sogenannte **Aggregation-Slots** – benannte Bereiche der Page, in die du gezielt Controls platzieren kannst.
 
#### `title` (Attribut)
Der Titel der Seite, der automatisch in der Titelleiste oben angezeigt wird. Der Header selbst muss nicht manuell definiert werden – er entsteht automatisch durch dieses Attribut.
 
```xml
<Page title="Login">
```
 
---
 
#### `headerContent` (Aggregation)
Optionaler Bereich für zusätzliche Elemente im Header, z.B. ein Settings- oder Logout-Button oben rechts. Wird weggelassen wenn nicht benötigt.
 
---
 
#### `content` (Aggregation)
Der Hauptbereich der Seite – scrollbar und für den eigentlichen Inhalt gedacht. Hier kommen die meisten Controls rein (`<Input>`, `<Button>`, `<List>`, etc.). Dieser Slot ist praktisch immer vorhanden.
 
---
 
#### `footer` (Aggregation)
Optionaler Bereich am unteren Rand der Seite. Wird typischerweise für eine `<Toolbar>` mit Aktions-Buttons verwendet (z.B. "Speichern", "Abbrechen"). Wird weggelassen wenn nicht benötigt.



