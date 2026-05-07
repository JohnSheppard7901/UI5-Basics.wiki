Model Binding ist der Mechanismus der Daten und UI-Controls miteinander verbindet. Statt Controls manuell im Controller zu suchen und deren Werte zu setzen, legt man Daten in ein zentrales **Model** – und Controls "abonnieren" direkt Werte daraus. Wenn sich die Daten im Model ändern, aktualisiert sich der Control automatisch, und umgekehrt.
 
Es gibt drei Grundkonzepte:
1. **Das Model** – wo die Daten leben
2. **Das Binding** – die Verbindung zwischen Model und Control
3. **Die Richtung** – fließen Daten nur vom Model zum Control, oder auch zurück?
---
 
## Das JSON Model
 
Das einfachste und häufigste Model in UI5 ist das **JSON Model**. Es ist im Grunde ein normales JavaScript Object das als zentraler Datenspeicher dient.
 
```typescript
private readonly userModel = new JSONModel({
  email: "",
  password: "",
  isLoggedIn: false
});
```
 
Das Model wird mit einer initialen Struktur erstellt. Die Felder können leer sein – wichtig ist dass die Struktur von Anfang an definiert ist damit das Binding in der View weiß was es erwarten kann.
 
---
 
## Model registrieren
 
Damit die View auf das Model zugreifen kann, muss es registriert werden. Das passiert im Controller im `onInit`:
 
```typescript
onInit(): void {
  this.getView()?
    .setModel(this.userModel, "userModel")
    .setModel(this.ideasModel, "ideasModel");
}
```
 
Der zweite Parameter `"userModel"` ist der **Name** unter dem das Model in der View ansprechbar ist. Dieser Name wird später im Binding-Syntax verwendet. Man kann mehrere Models hintereinander registrieren.
 
---
 
## Binding in der View
 
Der Binding-Syntax in UI5 ist immer in geschweiften Klammern:
 
```
{modelName>/pfad/zum/wert}
```
 
Ein gebundener Input sieht dann so aus:
 
```xml
<Input value="{userModel>/email}" placeholder="E-Mail eingeben" />
```
 
Sobald der User etwas in dieses Feld tippt, aktualisiert sich `/email` im Model automatisch. Und wenn sich `/email` im Model ändert, aktualisiert sich der Input automatisch – ohne dass man manuell eingreifen muss.
 
### Verschachtelte Pfade
 
Wenn das Model verschachtelte Daten enthält, wird der Pfad entsprechend tiefer:
 
```typescript
private readonly userModel = new JSONModel({
  user: {
    email: "",
    address: {
      city: ""
    }
  }
});
```
 
```xml
<Input value="{userModel>/user/email}" />
<Input value="{userModel>/user/address/city}" />
```
 
Das `/` trennt dabei immer die einzelnen Ebenen des Objects.
 
---


## Binding-Richtung
 
Binding kann in zwei Richtungen funktionieren:
 
- **TwoWay** – Model → Control und Control → Model. Standard bei editierbaren Controls wie `<Input>` oder `<CheckBox>`. Der User kann den Wert ändern und das Model wird automatisch aktualisiert.
- **OneWay** – nur Model → Control. Standard bei nicht-editierbaren Controls wie `<Text>`. Das Model kann sich ändern und der Control aktualisiert sich, aber der User kann nichts zurückschreiben.
In den meisten Fällen passiert das automatisch und muss nicht manuell konfiguriert werden.
 
---
 
## Model im Controller lesen und schreiben
 
Da alle Controls ans Model gebunden sind, arbeitet man im Controller nur noch mit dem Model – nicht mit den Controls selbst.
 
### Einzelnen Wert lesen
 
```typescript
const email = this.userModel.getProperty("/email");
```
 
### Einzelnen Wert schreiben
 
```typescript
this.userModel.setProperty("/email", "test@example.com");
```
 
Sobald `setProperty` aufgerufen wird, aktualisiert sich der gebundene Control in der View automatisch.
 
### Gesamtes Model aktualisieren
 
Wenn z.B. Daten von einer API zurückkommen und man das gesamte Model auf einmal aktualisieren will:
 
```typescript
this.userModel.setData({
  email: "test@example.com",
  password: "",
  isLoggedIn: true
});
```
