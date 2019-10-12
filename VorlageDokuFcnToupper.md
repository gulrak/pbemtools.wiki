# toupper() 

Umwandlung von Strings in Großbuchstaben

## Syntax 

```
<str>=toupper(<txt>)
```

## Beschreibung 

Durch diese Funktion kann man (fast) alle Kleinbuchstaben in einem String in Großbuchstaben umwandeln. Die Umwandlung erfolgt auch bei Umlauten korrekt, einzig das ß wird nicht umgewandelt, weil es keinen Großbuchstaben dafür gibt, und die Stringlänge unverändert bleiben soll. (Sonst könnte man zwei S dafür erzeugen.)

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Text dessen Kleinbuchstaben gewandelt werden sollen.  </dd>
</dl>

## Beispiel 

```
#message 'Test: '+toupper('Dies ist ein Test!')
```

Gibt in der Zugvorlage den Text `'Test: DIES IST EIN TEST!'` aus.

## Referenzen 

[[tolower()|VorlageDokuFcnTolower]]