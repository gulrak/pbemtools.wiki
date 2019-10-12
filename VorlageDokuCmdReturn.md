# #return 

Verlassen einer Funktion mit Rückgabewert

## Syntax 

```
#return <expr>
```

## Beschreibung 

Dieser Befehl ist dazu gedacht Funktionen an belibiger Stelle zu unterbrechen und den Wert von expr an den Aufrufer zurückzugeben. Er ersetzt auch die alte (noch funktionierende) Methode der Werterückgabe über die Variable `$RETURN` deren Unterstützung wohl in Zukunft wegfallen wird.

## Parameter 

<dl>
<dt><code>expr</code></dt><dd> Ausdruck der ausgewertet und dessen Ergebnis an den quasi an Stelle der Funktion im aufrufenden Ausdruck verwendet wird.  </dd>
</dl>

## Beispiel 

Siehe Beispiel für [[#func|VorlageDokuCmdFunc]].

## Referenzen 

[[#proc|VorlageDokuCmdProc]]