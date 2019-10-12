# flatten() 

Zeichenkonvertierung für Dictionary-Schlüssel

## Syntax 

```
<str>=flatten(<txt>)
```

## Beschreibung 

Die Funktion [[flatten()|VorlageDokuFcnFlatten]] gibt die Stringrepresentation des Wertes ohne Leerzeichen, Umlaute und Großbuchstaben zurück, d.h. Leerzeichen (auch die Tilde) werden entfernt, Umlaute und Großbuchstaben konvertiert.

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Wert der "egalisiert" werden soll.  </dd>
</dl>

## Beispiel 

```
$name=flatten('Lustige blaue Schlümpfe')
```

Danach steht in `$name` der Text `'lustigeblaueschluempfe'`.

## Referenzen 

[[equals()|VorlageDokuFcnEquals]]