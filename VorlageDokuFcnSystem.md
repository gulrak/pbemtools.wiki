# system() 

Ausführen eines externen Programmes

## Syntax 

```
<int>=system(<command>)
```

## Beschreibung 

Die Funktion ruft ein externes Programm auf. Der Standard-Ausgabestrom des Programmes wird dabei von Vorlage
abgefangen und als Text-Datei emuliert. Der von [[system()|VorlageDokuFcnSystem]] zurückgegebene Wert ist ein Datei-Handle das
es ermöglicht die Ausgaben des aufgerufenen Programmes mit [[readline()|VorlageDokuFcnReadline]] oder (wenn es entsprechende Daten
liefert) [[read()|VorlageDokuFcnRead]] einzulesen.

## Parameter 

<dl>
<dt><code>command</code></dt><dd> String der ausgeführt wird  </dd>
</dl>

## Beispiel 

```
#var $fh $line
$fh=system('dir')
#while status($fh)==STAT_OK
{
    $line=readline($fh)
    #debug $line
}
#debug 'rc: '+close($fh)
```

Das Beispiel gibt unter Windows den Inhalt des aktuellen Verzeichnises aus.

## Referenzen 

[[readline()|VorlageDokuFcnReadline]], [[read()|VorlageDokuFcnRead]]