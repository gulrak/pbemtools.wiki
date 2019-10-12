# statustext() 

Fehlermeldung zu einer Datei ermitteln

## Syntax 

```
<str>=statustext(<handle>)
```

## Beschreibung 

Mittels dieser Funktion kann im Falle eines Fehlers ermittelt werden welche Ursache den
Fehler ausgelöst hat. Es wird ein Text zurückgegeben der i.d.R. vom Betriebssystem stammt.

## Parameter 

<dl>
<dt><code>handle</code></dt><dd> Datei-Handle der Datei, bei deren Behandlung ein Fehler auftrat  </dd>
</dl>

## Referenzen 

[[status()|VorlageDokuFcnStatus]]