# #sort 

Sortierung von Arrays

## Syntax 

```
#sort <array> [<lessfunc> [<arg1> [...]]]
```

## Beschreibung 

Dieser Befehl ermöglicht es Arrays zu sortieren. Wird der Name einer Vergleichsfunktion lessfunc angegeben, so wird diese verwendet, andernfalls der Kleiner-Operator.

Die aufgerufene Funktion, falls angegeben, sollte die Signatur wie z.B.

```
#func LessThan $arrayname $i1 $i2
```

haben und bekommt in `$arrayname` den Namen des Arrays (für Inplace-Zugriff) und in `$i1` und `$i2` jeweils die Indizes der beiden Einträge. Die Funktion sollte einen Wert ungleich `0` liefern, falls für die beiden Indizes `'$($arrayname)[$i1]<$($arrayname)[$i2]'` gilt, sonst `0`.

Die eventuell weiter angegebenen Werte werden an die Funktion durchgereicht, sie muss dann aber auch exakt so viele Parameter erwarten, wie dem Befehl mitgegeben werden, sonst erfolgt eine Fehlermeldung.

Zu beachten ist, dass bei Verwendung einer eigenen `LessThan` Funktion sich das zu sortierende Array im globalen Kontext befinden muss, da die `LessThan` Funktion sonst nicht darauf zugreifen kann.

Der [[#sort|VorlageDokuCmdSort]]-Befehl verwendet intern den Quicksort-Algorithmus und ist dank interner Kopiertricks vor allem bei Behältern im Array immer einer Eigenimplementierung vorzuziehen.

## Parameter 

<dl>
<dt><code>array</code></dt><dd> Hier wird das zu sortierende Array übergeben  </dd>
<dt><code>lessfunc</code></dt><dd> Optionale "Kleiner-als-Funktion" die für die Vergleiche beim Sortieren verwendet wird  </dd>
<dt><code>arg1</code></dt><dd> Erster der optionalen Parameter die (z.B. zur Sortiermodus-Wahl) an die "Kleiner-als-Funktion" übergeben werden  </dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

-