# before() 

Text vor Muster extrahieren

## Syntax 

```
<str>=before(<txt>,<rexp>)
```

## Beschreibung 

Die Funktion gibt alles von dem String `txt` vor dem ersten Treffer des [[regulären Ausdrucks|VorlageDokuRegulaereAusdruecke]] `rexp` zurück bzw. den kompletten String `txt`, falls es keinen Treffer für den regulären Ausdruck `rexp` gibt. Vorlages reguläre Ausdrücke nutzen im Prinzip die Perl-Syntax, mit der [[Abweichung|VorlageDokuRegulaereAusdruecke]] das Backslashes doppelt geschrieben werden müssen.

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Textausdruck, dessen Anfang extrahiert werden soll.  </dd>
<dt><code>expr</code></dt><dd> Regulärer Ausdruck, vor dessen ersten Auftreten alles als Ergebnis geliefert wird.  </dd>
</dl>

## Beispiel 

```
$EinheitName='Holzfaeller Lehrer'
$LehrerInWas=before($EinheitName,' Lehrer$')
```

Danach enthält `$LehrerInWas` den String `'Holzfaeller'`. (In der Praxis würde der String in diesem Beispiel dann evtl. aus `unit.privat` stammen, falls man dort zu erlernende oder zu lehrende Berufe unterbringen würde.)

## Referenzen 

[[after()|VorlageDokuFcnAfter]], [[change()|VorlageDokuFcnChange]], [[crop()|VorlageDokuFcnCrop]], [[match()|VorlageDokuFcnMatch]], [[Reguläre Ausdrücke|VorlageDokuRegulaereAusdruecke]]