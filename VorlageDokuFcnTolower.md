# tolower() 

Umwandlung von Strings in Kleinbuchstaben

## Syntax 

```
<str>=tolower(<txt>)
```

## Beschreibung 

Durch diese Funktion kann man alle Großbuchstaben in einem String in Kleinbuchstaben umwandeln. Die Umwandlung erfolgt auch bei Umlauten korrekt.

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Text dessen Großbuchstaben gewandelt werden sollen.  </dd>
</dl>

## Beispiel 

```
#message 'Test: '+tolower('Dies ist ein Test!')
```

Gibt in der Zugvorlage den Text `'Test: dies ist ein test!'` aus.

## Referenzen 

[[toupper()|VorlageDokuFcnToupper]]