`customData` ist ein Weg um einem Control eigene Metadaten mitzugeben die UI5 selbst nicht kennt. Man hängt beliebige Key-Value Paare an einen Control – unabhängig davon was UI5 für diesen Control normalerweise an Attributen kennt.
 
```xml
<Input id="inpEmail">
  <customData>
    <core:CustomData key="testid" value="login-email" writeToDom="true" />
  </customData>
</Input>
```
 
Benötigt den `core`-Namespace: `xmlns:core="sap.ui.core"`
 
---
 
## Attribute
 
- **`key`** – der Name des Datenpunkts, z.B. `"testid"` oder `"projectId"`
- **`value`** – der Wert, kann auch ein Binding sein (z.B. `"{projectModel>id}"`)
- **`writeToDom`** – wenn `true` wird das Key-Value Paar als HTML `data-`Attribut in den DOM geschrieben, z.B. `data-testid="login-email"`. Ohne das bleibt es nur intern in UI5 und ist im HTML nicht sichtbar.
---
 
## Anwendungsfälle
 
### 1. Test-IDs
 
Der häufigste Anwendungsfall. Automatisierte Tests müssen Controls auf der Seite zuverlässig finden. Generierte UI5-IDs können sich ändern – eine eigene stabile `testid` nicht.
 
```xml
<Button text="Anmelden" press=".onLogin">
  <customData>
    <core:CustomData key="testid" value="login-submit" writeToDom="true" />
  </customData>
</Button>
```
 
Im DOM ist das dann als `data-testid="login-submit"` sichtbar und kann vom Test-Framework direkt angesprochen werden.
 
---
 
### 2. Dynamisch generierte Controls
 
Ein weiterer typischer Fall: Controls die per Schleife aus einer Liste generiert werden. Jedes generierte Element bekommt eine `customData` mit der ID des zugehörigen Datensatzes – so weiß man im Controller welches Element geklickt wurde.
 
```xml
<List items="{projectModel>/projects}">
  <StandardListItem title="{projectModel>name}" press=".onProjectPress">
    <customData>
      <core:CustomData key="projectId" value="{projectModel>id}" />
    </customData>
  </StandardListItem>
</List>
```
 
Im Controller kann man die `customData` dann über `.data("key")` auf dem Event-Source auslesen:
 
```typescript
onProjectPress(event: Event): void {
  const source = event.getSource<Control>();
  const projectId = source.data("projectId");
  // projectId enthält jetzt die ID des geklickten Projekts
}
```
 
`event.getSource()` gibt den Control zurück der das Event ausgelöst hat – also das konkrete List-Item das geklickt wurde. Darüber kann man dann direkt mit `.data("key")` auf die mitgegebenen Daten zugreifen.
