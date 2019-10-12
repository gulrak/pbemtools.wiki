# antoi() 

Text nach Integer Konvertierung

## Syntax 

```
<int>=antoi(<str>,<basis>)
```

## Beschreibung 

Die Funktion erlaubt es einen String in einen Integer zu konvertieren. Der String str wird dabei als eine Folge von Ziffern und, je nach Basis basis, Zeichen angesehen die als Zahl interpretiert werden können.

Wenn im String Zeichen vorkommen die in einer Zahl der gewählten Basis ungültig sind, wird die Konvertierung dort abgebrochen und die bis dahin erkannten Ziffern als Zahl interpretiert.

Wenn der String der leere String ist, oder überhaupt nur aus ungültigen Zeichen besteht, wird 0 zurückgegeben.

## Parameter 

<dl>
<dt><code>str</code></dt><dd> String der in einen Integer konvertiert werden soll.  </dd>
<dt><code>basis</code></dt><dd> Basis in der die Zahl im String vorliegt (2-36).  </dd>
</dl>

## Beispiel 

```
$s='1234'
$a=antoi($s,10)
$b=antoi($s,36)
```

Zunächst bekommt `$a` den Zahlenwert des Strings, als sei `'1234'` eine gewöhnliche Dezimalzahl. Dann bekommt `$b` den Zahlenwert, der sich bei Interpretation von `'1234'` als Base36 Zahl ergibt.

## Referenzen 

[[itoan()|VorlageDokuFcnItoan]]