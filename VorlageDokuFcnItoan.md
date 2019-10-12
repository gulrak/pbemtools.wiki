# itoan() 

Integer nach Text Konvertierung

## Syntax 

```
<str>=itoan(<val>,<basis>)
```

## Beschreibung 

Die Funktion [[itoan()|VorlageDokuFcnItoan]] erlaubt es Zahlen in Strings mit wählbarer Basis zu konvertieren.

## Parameter 

<dl>
<dt><code>val</code></dt><dd> Zahlenwert der in einen String umgewandelt werden soll.  </dd>
<dt><code>basis</code></dt><dd> Basis zu der der Wert umgewandelt werden soll.  </dd>
</dl>

## Beispiel 

```
$i=1234
$a=itoan($i,10)
$b=itoan($i,36)
```

Die Variable `$a` bekommt den Inhalt von `$i` als Dezimalzahlenstring konvertiert, während `$b` auf den Base36-String von `$i` gesetzt wird.

## Referenzen 

[[antoi|VorlageDokuFcnAntoi]]()