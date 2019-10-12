# #input 

Abfragen von Benutzereingaben

## Syntax 

```
#input [<Aufforderung> [<Variable>]]
```

## Beschreibung 

Dieser Befehl hält die Ausführung an, erbittet mittels des Textes Aufforderung eine Eingabe und weist diese der angegebenen Variable zu. Wird die Variable weggelassen wird das Ergebnis verworfen, wird auch der Aufforderungs-Text weggelassen, so erscheint stattdessen `[Weiter mit der Eingabetaste]`.

## Parameter 

<dl>
<dt><code>Aufforderung</code></dt><dd> Text mit der die Eingabe angefordert werden soll </dd>
<dt><code>Variable</code></dt><dd> Variable in der die Eingabe abgelegt wird </dd>
</dl>

## Beispiel 

Es soll interaktiv entschieden werden wie viel Mallorn diese Runde geschlagen wird:

```
#if region.mallorn
{
    #message 'In der Region wachsen zur Zeit '+region.baeume+' Mallornbäume.'
    #input 'Wieviele schlagen?' $ToDo
    MACHE $ToDo Mallorn
}
```

Erst wird geprüft ob überhaupt Mallorn in der Region wächst. Dann wird ausgegeben wieviele Mallornbäume in der Region stehen. Anschließend gibt [[#input|VorlageDokuCmdInput]] die Frage aus und wartet auf die Eingabe. Diese wird in `$ToDo` gespeichert und schließlich soviel Mallorn geschlagen wie gewünscht.

## Referenzen 

[[#message|VorlageDokuCmdMessage]]