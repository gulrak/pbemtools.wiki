# readline() 

Einlesen einer Zeile aus einer Datei

## Syntax 

```
<str>=readline(<handle>)
```

## Beschreibung 

Mittels dieser Funktion kann eine Textzeile aus einer geöffneten Datei gelesen werden. Das Zeilenende ist
dabei betriebssystemtolerant und die gelesene Zeile wird als String zurückgegeben. Einen Fehlerzustand
kann man mit [[status()|VorlageDokuFcnStatus]] erfragen.

## Parameter 

<dl>
<dt><code>handle</code></dt><dd> Datei-Handle der zum Lesen geöffneten Datei  </dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[open()|VorlageDokuFcnOpen]], [[writeline()|VorlageDokuFcnWriteline]]