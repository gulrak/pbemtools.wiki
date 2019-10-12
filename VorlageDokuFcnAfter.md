# after() 

Text hinter Muster extrahieren

## Syntax 

```
<str>=after(<txt>,<rexp>)
```

## Beschreibung 

Die Funktion gibt alles von dem String `txt` nach dem ersten Treffer des [[regulären Ausdrucks|VorlageDokuRegulaereAusdruecke]] `rexp` zurück bzw. einen leeren String, falls es keinen Treffer für den regulären Ausdruck `rexp` innerhalb des Strings `txt` gibt. Vorlages reguläre Ausdrücke nutzen im Prinzip die Perl-Syntax, mit der [[Abweichung|VorlageDokuRegulaereAusdruecke]] das Backslashes doppelt geschrieben werden müssen.

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Textausdruck, dessen Ende extrahiert werden soll.  </dd>
<dt><code>rexp</code></dt><dd> Regulärer Ausdruck, nach dessen ersten Auftreten alles als Ergebnis geliefert wird.  </dd>
</dl>

## Beispiel 

```
$EinheitName='Gandalfs Holzfaeller'
$EinheitName2='Gandalfs Waffenbauer'
$Beruf=after($EinheitName,'^Gandalfs ')
$Beruf2=after($EinheitName2,'^Gandalfs ')
```

Danach enthalten `$Beruf` bzw. `$Beruf2` die jeweiligen Berufskennzeichnungen der Einheiten, also `'Holzfaeller'` bzw `'Waffenbauer'`.

## Referenzen 

[[before()|VorlageDokuFcnBefore]], [[change()|VorlageDokuFcnChange]], [[crop()|VorlageDokuFcnCrop]], [[match()|VorlageDokuFcnMatch]], [[Reguläre Ausdrücke|VorlageDokuRegulaereAusdruecke]]