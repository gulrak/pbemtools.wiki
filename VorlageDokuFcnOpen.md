# open() 

Öffnen einer Datei

## Syntax 

```
$handle=open(<filename>,<modus>)
```

## Beschreibung 

Die in `filename` angegebene Datei wird geöffnet. Mit `modus`
wählt man die Zugriffsart:

<dl>
<dt><code>MODE_READ</code></dt><dd> Datei zum Lesen öffnen  </dd>
<dt><code>MODE_WRITE</code></dt><dd> Datei zum Schreiben öffnen  </dd>
<dt><code>MODE_APPEND</code></dt><dd> Datei zum Anhängen geöffnet  </dd>
</dl>

`MODE_READ`, `MODE_WRITE` und `MODE_APPEND` sind Konstanten die in `'standard.vms'`
deklariert sind. Ob es geklappt hat erfragt man mit [[status()|VorlageDokuFcnStatus]]
da die Funktion immer ein Handle liefert, das also auch im
Fehlerfall wieder mit [[close()|VorlageDokuFcnClose]]  geschlossen werden muß.

## Parameter 

<dl>
<dt><code>filename</code></dt><dd> Name der zu öffnenden Datei  </dd>
<dt><code>modus</code></dt><dd> Art des Zugriffs  </dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

-