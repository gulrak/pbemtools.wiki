# writeline() 

Schreiben einer Zeile in eine Datei

## Syntax 

```
<int>=writeline(<handle>,<text>)
```

## Beschreibung 

Mittels dieser Funktion kann ein String als Zeile in eine geöffnete Datei geschrieben werden. Das Zeilenende ist
das des jeweiligen Betriebssystems und es wird die geschriebene Länge oder 0 zurückgegeben. Einen Fehlerzustand
kann man aber auch mit [[status()|VorlageDokuFcnStatus]] erfragen.

## Parameter 

<dl>
<dt><code>handle</code></dt><dd> Datei-Handle der zum Schreiben geöffneten Datei  </dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[open()|VorlageDokuFcnOpen]], [[readline()|VorlageDokuFcnReadline]]