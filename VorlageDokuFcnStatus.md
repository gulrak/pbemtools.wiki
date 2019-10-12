# status() 

Gibt den Fehlerstatus eines Datei-Handles zurück.

## Syntax 

```
<int>=status(<handle>)
```

## Beschreibung 

Um Festzustellen, in welchem Zustand sich ein Datei-Handle befindet, kann man diesen mittels [[status()|VorlageDokuFcnStatus]] erfragen. Es werden folgende Stati zurückgeliefert:

<dl>
<dt><code>STAT_OK</code></dt><dd> Fehlerfreier Zustand  </dd>
<dt><code>STAT_EOF</code></dt><dd> Das Dateiende wurde beim Lesen erreicht  </dd>
<dt><code>STAT_ERROR</code></dt><dd> Etwas ging schief und ein erklärender Text kann über <code>[[statustext|VorlageDokuFcnStatustext]]()</code> erfragt werden  </dd>
</dl>

## Parameter 

<dl>
<dt><code>handle</code></dt><dd> Datei-Handle der geöffneten Datei, deren Status man abfragen will  </dd>
</dl>

## Referenzen 

[[statustext()|VorlageDokuFcnStatustext]]