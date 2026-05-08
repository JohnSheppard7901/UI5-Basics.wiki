# SAP UI5 Routing

In einer Single Page Application (SPA) wie UI5 gibt es technisch gesehen nur eine HTML-Seite die geladen wird. Routing löst das Problem dass trotzdem verschiedene "Seiten" der App verschiedene URLs haben sollen, der Back-Button des Browsers funktioniert, und URLs direkt aufgerufen oder geteilt werden können.

In UI5 definiert man Routen – also welche URL zu welcher View gehört. Wenn der User navigiert, wechselt UI5 die angezeigte View und aktualisiert die URL, ohne die Seite neu zu laden.

---

## Routen in der `manifest.json` definieren

Die gesamte Routing-Konfiguration liegt in der `manifest.json`. Sie besteht aus zwei Teilen – **routes** und **targets**:

```json
"routes": [
  {
    "name": "RouteMain",
    "pattern": ":?query:",
    "target": ["TargetMain"]
  },
  {
    "name": "Main",
    "pattern": "main",
    "target": ["Main"]
  },
  {
    "name": "Details",
    "pattern": "details/{id}",
    "target": ["Details"]
  },
  {
    "name": "CreateIdea",
    "pattern": "createIdea/{id}/{isNew}",
    "target": ["CreateIdea"]
  }
],
"targets": {
  "TargetMain": {
    "id": "Main",
    "name": "Main"
  },
  "Main": {
    "id": "Main",
    "name": "Main"
  },
  "Details": {
    "id": "Details",
    "name": "Details"
  },
  "CreateIdea": {
    "id": "CreateIdea",
    "name": "CreateIdea"
  }
}
```

- **`name`** – eindeutiger Name der Route, wird im Controller für die Navigation verwendet
- **`pattern`** – das URL-Muster. Fixe Segmente wie `"main"` werden direkt gematcht, `{id}` ist ein Platzhalter für einen dynamischen Wert
- **`target`** – welche View angezeigt wird wenn die Route passt. Verweist auf einen Eintrag in `targets`.
- **`id`** – eindeutige ID der View-Instanz
- **`name`** (in targets) – Name der View-Datei die geladen wird

### Mehrere Parameter

Eine Route kann mehrere Parameter haben:

```json
"pattern": "createIdea/{id}/{isNew}"
```

Beim Aufruf von `createIdea/5/true` wäre dann `id = "5"` und `isNew = "true"`.

### Default-Route

Die `RouteMain` mit dem Pattern `:?query:` ist eine spezielle Route die alles abfängt was keiner anderen Route entspricht – also z.B. wenn jemand die App ohne spezifische URL aufruft. Das `:?query:` bedeutet dass ein optionaler Query-Parameter erlaubt ist, aber nichts davon Pflicht ist. Diese Route sollte immer als **erste** in der Liste stehen damit sie als Fallback greift. Der dazugehörige `TargetMain` Eintrag in `targets` definiert welche View dabei angezeigt wird.

---

## Navigation im Controller

Für die Navigation greift man im Controller auf den **Router** zu:

```typescript
onNavToDetails(): void {
  const router = this.getOwnerComponent().getRouter();
  router.navTo("Details", {
    id: "42"
  });
}
```

`navTo` nimmt den Route-Namen und ein Object mit den Parametern. UI5 baut daraus automatisch die URL – in diesem Fall `details/42`.

Für eine Route ohne Parameter:

```typescript
router.navTo("Main");
```

---

## Parameter auf der Zielseite auslesen

Auf der Ziel-View muss die Route **abonniert** werden um die Parameter zu bekommen. Das passiert im `onInit` des Controllers:

```typescript
onInit(): void {
  const router = this.getOwnerComponent().getRouter();
  router.getRoute("Details").attachPatternMatched(this.onRouteMatched, this);
}

onRouteMatched(event: Event): void {
  const args = event.getParameter("arguments");
  const id = args.id;
  // jetzt kann mit der id gearbeitet werden, z.B. Daten laden
}
```

- **`attachPatternMatched`** – die übergebene Funktion wird aufgerufen sobald der User auf diese Route navigiert
- **`event.getParameter("arguments")`** – gibt alle URL-Parameter als Object zurück

Bei mehreren Parametern funktioniert es gleich:

```typescript
onRouteMatched(event: Event): void {
  const args = event.getParameter("arguments");
  const id = args.id;
  const isNew = args.isNew;
}
```

---

## Back-Navigation

Für den Zurück-Button verwendet man in UI5 nicht direkt den Browser-Back, sondern die UI5 **History**. Das stellt sicher dass man auch dann sauber navigiert wenn der User die URL direkt aufgerufen hat und es keine vorherige Seite gibt:

```typescript
onNavBack(): void {
  const history = History.getInstance();
  const previousHash = history.getPreviousHash();

  if (previousHash !== undefined) {
    window.history.go(-1);
  } else {
    this.getOwnerComponent().getRouter().navTo("Main");
  }
}
```

- Wenn es eine vorherige Seite in der App gibt → geh zurück
- Wenn nicht (z.B. URL wurde direkt aufgerufen) → navigiere zur Hauptseite

Dieses Pattern findet sich in fast jedem Controller der eine Detail- oder Unterseite anzeigt.