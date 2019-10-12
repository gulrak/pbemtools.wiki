# read() 

Lesen eines Wertes aus einer Datei

## Syntax 

```
<val>=read(<handle>)
```

## Beschreibung 

Mit der Funktion können zuvor mittels [[write()|VorlageDokuFcnWrite]] geschriebene Werte wieder eingelesen werden.
Das erwartete Format ist also ebenfalls eine XML-Untermenge. Vorlage liest keine beliebigen
gültigen XML-Dateien ein und unterstützt insbesondere nur ISO-8859-1-Kodierung.

## Parameter 

<dl>
<dt><code>handle</code></dt><dd> Datei-Handle der mit <code>[[open|VorlageDokuFcnOpen]]()</code> zum Lesen geöffneten Datei  </dd>
</dl>

## Beispiel 

```
#var $handle $rc
#dict $dict
$handle=open('test.xml',MODE_READ)
#if STAT_OK!=status($handle)
{
    #debug 'Datei konnte nicht geöffnet werden!'
}
#else
{
    $dict=read($handle)
}
$rc=close($handle)
```

Liest das Dictionary das im Beispiel zu [[write()|VorlageDokuFcnWrite]] geschrieben wurde wieder ein.

## Referenzen 

[[open()|VorlageDokuFcnOpen]](), [[write()|VorlageDokuFcnWrite]]()