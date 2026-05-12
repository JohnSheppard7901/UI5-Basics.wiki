Der Controller ist die Logikschicht einer View im MVC-Pattern. Er enthält Event-Handler, Lifecycle Hooks, Model-Manipulation, und Navigation. Für jede View gibt es einen eigenen Controller – die Namenskonvention ist immer gleich: `Main.view.xml` hat einen `Main.controller.ts`.

---

## Grundaufbau

In den meisten Projekten gibt es einen `BaseController` der gemeinsame Funktionen für alle Controller enthält – z.B. den Router-Zugriff. Alle anderen Controller erben davon.

**`BaseController.ts`:**
```typescript
import Controller from "sap/ui/core/mvc/Controller";

export default abstract class BaseController extends Controller {
  getRouter() {
    return this.getOwnerComponent().getRouter();
  }
}
```

**`Main.controller.ts`:**
```typescript
import BaseController from "./BaseController";
import JSONModel from "sap/ui/model/json/JSONModel";

/**
 * @namespace influenceportal.controller
 */
export default class Main extends BaseController {
  private readonly ideasModel = new JSONModel({});

  onInit(): void {
    super.onInit();
    this.getView()?.setModel(this.ideasModel, "ideasModel");
  }
}
```

- **`@namespace`** – kein normaler Kommentar, UI5 braucht ihn um den Controller der richtigen View zuzuordnen
- **`private readonly ideasModel`** – das Model wird als Klassenvariable definiert damit es in allen Funktionen des Controllers verfügbar ist
- **`super.onInit()`** – ruft den `onInit` des BaseControllers auf. Wenn der BaseController eigene Initialisierungslogik hat, muss `super.onInit()` immer als erstes aufgerufen werden damit diese auch ausgeführt wird. Ohne diesen Aufruf würde die Logik im BaseController übersprungen.
- **`this.getView()?.setModel()`** –  nach diesem Aufruf kann man in der View mit {ideasModel>/...} auf die Daten zugreifen. Ohne setModel weiß die View nichts vom Model. Das `?.` ist Optional Chaining. Es bedeutet: wenn `getView()` null zurückgibt, wird der Rest übersprungen statt einen Fehler zu werfen

---

## Lifecycle Hooks

Lifecycle Hooks sind Funktionen die UI5 automatisch zu bestimmten Zeitpunkten aufruft.

### `onInit`

Der wichtigste Lifecycle Hook – wird einmal aufgerufen wenn der Controller zum ersten Mal erstellt wird. Hier wird alles eingerichtet:

```typescript
onInit(): void {
  // 1. BaseController initialisieren
  super.onInit();

  // 2. Models registrieren
  this.getView()?.setModel(this.ideasModel, "ideasModel");

  // 3. Route abonnieren
  this.getRouter()
    .getRoute("Main")
    .attachPatternMatched(this.onRouteMatched, this);
}

async onRouteMatched(): Promise<void> {
  // 4. Daten laden
  const ideas = await this.ideaService.getAllIdeas();
  this.ideasModel.setData({ ideas });
}
```

**Warum Daten im `onRouteMatched` laden und nicht direkt in `onInit`?**

- `onInit` wird nur **einmal** aufgerufen – beim ersten Erstellen des Controllers
- `onRouteMatched` wird aufgerufen **jedes Mal** wenn der User auf diese Seite navigiert – auch wenn er wegnavigiert und zurückkommt

Wenn man Daten direkt in `onInit` lädt, sind sie beim zweiten Besuch der Seite nicht aktuell. Im `onRouteMatched` sind sie es immer.

### `onExit`

Wird aufgerufen wenn der Controller zerstört wird. Hier räumt man auf – z.B. Event-Listener entfernen:

```typescript
onExit(): void {
  // aufräumen
}
```

### `onBeforeRendering` und `onAfterRendering`

Werden kurz vor bzw. nach dem Rendern der View aufgerufen. In der Praxis sehr selten verwendet.

---

## Model-Binding im Controller

Models werden als private Klassenvariablen definiert, in `onInit` registriert, und dann über den Service befüllt:

```typescript
export default class Main extends BaseController {
  private readonly ideasModel = new JSONModel({});

  onInit(): void {
    super.onInit();
    this.getView()?.setModel(this.ideasModel, "ideasModel");
    this.getRouter()
      .getRoute("Main")
      .attachPatternMatched(this.onRouteMatched, this);
  }

  async onRouteMatched(): Promise<void> {
    const ideas = await this.ideaService.getAllIdeas();
    this.ideasModel.setData({ ideas });
  }
}
```

Einzelne Werte können auch direkt gelesen und geschrieben werden:

```typescript
// Wert lesen
const title = this.ideasModel.getProperty("/title");

// Wert schreiben
this.ideasModel.setProperty("/title", "Neue Idee");
```

---

## Event-Handler

Event-Handler sind Funktionen die auf User-Interaktionen reagieren. In der View werden sie so verknüpft:

```xml
<Button text="Speichern" press=".onSave" />
```

Das `.` vor dem Funktionsnamen sagt UI5 dass die Funktion im Controller der View zu finden ist.

### Ohne Event-Parameter

Wenn man keine Informationen über das auslösende Element braucht:

```typescript
onSave(): void {
  const title = this.ideasModel.getProperty("/title");
  // z.B. validieren, weiterverarbeiten
}
```

### Mit Event-Parameter

Wenn man auf das Element zugreifen muss das das Event ausgelöst hat – z.B. um `customData` auszulesen (siehe customData-Wiki):

```typescript
onIdeaPress(event: Event): void {
  const source = event.getSource<Button>();
  const ideaId = source.data("ideaId");
}
```

### Async Event-Handler

Wenn nach dem Event ein Service aufgerufen wird:

```typescript
async onSave(): Promise<void> {
  const idea = this.ideasModel.getData();
  await this.ideaService.saveIdea(idea);
  this.getRouter().navTo("Main");
}
```