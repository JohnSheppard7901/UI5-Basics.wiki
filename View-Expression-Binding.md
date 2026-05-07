Expression Binding ermöglicht inline-Logik direkt im XML der View. Normalerweise kann man mit `{modelName>/pfad}` nur einen Wert aus dem Model anzeigen – Expression Binding erlaubt es diesen Wert noch zu berechnen oder eine Bedingung drauf anzuwenden, bevor er im Control landet.

Der Syntax startet immer mit `{=`:

```xml
{= AUSDRUCK }
```

Model-Werte werden innerhalb des Ausdrucks mit `${modelName>/pfad}` referenziert.

---

## Ternary Operator

Der häufigste Anwendungsfall – je nach Bedingung wird einer von zwei Werten verwendet:

```xml
type="{= ${userModel>/showPwd} ? 'Text' : 'Password' }"
```

Wenn `showPwd` im Model `true` ist, wird der Input-Type auf `"Text"` gesetzt – der User sieht das Passwort im Klartext. Sonst bleibt es `"Password"`. Das passiert komplett in der View ohne eine Funktion im Controller.

Das gleiche Prinzip funktioniert auch für Icons oder Tooltips – z.B. beim Toggle-Button der dazu gehört:

```xml
icon="{= ${userModel>/showPwd} ? 'sap-icon://hide' : 'sap-icon://show' }"
tooltip="{= ${userModel>/showPwd} ? 'Passwort verbergen' : 'Passwort anzeigen' }"
```

---

## Weitere Anwendungsfälle

### Sichtbarkeit steuern

Ein sehr typischer Fall – ein Control nur anzeigen wenn eine Bedingung erfüllt ist:

```xml
<Button text="Löschen" visible="{= ${userModel>/isAdmin} === true }" />
```

### Strings zusammenbauen

Mehrere Model-Werte zu einem String kombinieren:

```xml
<Text text="{= ${userModel>/firstname} + ' ' + ${userModel>/lastname} }" />
```

### Berechnungen

Einfache mathematische Operationen direkt in der View:

```xml
<Text text="{= ${orderModel>/price} * 1.2 }" />
```

---

## Wann nicht verwenden

Expression Binding ist für **einfache** Logik gedacht die direkt in der View Sinn macht. Sobald der Ausdruck länger oder schwerer lesbar wird, gehört die Logik in den Controller – dort ist sie besser lesbar, wartbar und testbar.

```typescript
// Besser im Controller als komplexes Expression Binding in der View
getDiscountedPrice(): number {
  const price = this.orderModel.getProperty("/price");
  const discount = this.orderModel.getProperty("/discount");
  return price * (1 - discount / 100);
}
```