# ceil() 

Rundung von Fließkommazahlen

## Syntax 

```
<int>=ceil(<expr>)
```

## Beschreibung 

Hiermit können Fließkommawerte zur nächstgrößeren Ganzzahl gewandelt werden, wobei negative Zahlen vom Betrag her kleiner werden.

## Parameter 

<dl>
<dt><code>expr</code></dt><dd> Ausdruck der berechnet und gerundet werden soll.  </dd>
</dl>

## Beispiel 

```
$fVal=0.65
$iVal=ceil($fVal)
```

Die Variable `$iVal` enthält danach den Wert `1`.

## Referenzen 

[[floor()|VorlageDokuFcnFloor]]