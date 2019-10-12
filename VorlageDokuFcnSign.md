# sign() 

Vorzeichen eines Ausdrucks ermitteln

## Syntax 

```
<int>=sign(<expr>)
```

## Beschreibung 

Durch die Funktion kann man das Vorzeichen eines Ausdrucks ermitteln. Es wird für negative Zahlen -1, für positive Zahlen 1 und für die 0 eine 0 zurückgegeben.

## Parameter 
<dl>
<dt><code>expr</code></dt><dd> Ausdruck der ausgewertet und dessen Vorzeichen ermittelt werden soll.  </dd>
</dl>

## Beispiel 

```
$r=sign(-20)
```

Dies gibt in `$r` den Wert `-1` zurück.

## Referenzen 

[[abs()|VorlageDokuFcnAbs]]