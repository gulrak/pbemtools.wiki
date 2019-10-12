# floor() 

Rundung von Fließkommazahlen

## Syntax 

```
<int>=floor(<expr>)
```

## Beschreibung 

Hiermit können Fließkommawerte zur nächstkleineren Ganzzahl, wobei negative Werte in negativere Richtung (nicht etwa Richtung 0!) gewandelt werden.

## Parameter 

<dl>
<dt><code>expr</code></dt><dd> Ausdruck der ausgewertet und anschließend gerundet werden soll.  </dd>
</dl>

## Beispiel 

```
$fVal=0.65
$iVal=floor($fVal)
```

Die Variable `$iVal` enthält danach den Wert `0`.

## Referenzen 

[[ceil()|VorlageDokuFcnCeil]]