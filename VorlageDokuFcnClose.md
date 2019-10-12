# close() 

Schließen einer Datei

## Syntax 

```
<int>=close(<handle>)
```

## Beschreibung 

Jede mit [[open()|VorlageDokuFcnOpen]] geöffnete Datei sollte mit `close()` wieder geschlossen werden. Vorlage
schließt allerdings auch am Ende alle noch offenen Dateien.

## Parameter 

<dl>
<dt><code>handle</code></dt><dd> Zuvor mit <code>open()</code> erhaltenes Datei-Handle  </dd>
</dl>

## Beispiel 

Siehe [[write()|VorlageDokuFcnWrite]].

## Referenzen 

[[open()|VorlageDokuFcnOpen]]