# crop() 

Textteil durch Muster aus String extrahieren

## Syntax 

```
<str>=crop(<txt>,<rexp>)
```

## Beschreibung 

Die Funktion gibt den auf den [[regulären Ausdruck|VorlageDokuRegulaereAusdruecke]] `rexp` passenden Teil der Stringrepresentation von `txt` zurück. Vorlages reguläre Ausdrücke nutzen im Prinzip die Perl-Syntax, mit der [[Abweichung|VorlageDokuRegulaereAusdruecke]] das Backslashes doppelt geschrieben werden müssen.

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Dies ist der Text aus dem ein Teil extrahiert werden soll.  </dd>
<dt><code>rexp</code></dt><dd> Dieser Reguläre Ausdruck wird verwendet um den auszuschreibenden Teil zu bestimmen.  </dd>
</dl>

## Beispiel 

Angenommen die Privatbeschreibung enthalte Angaben über Gegenstandsbedarf wie `'HolzBed:100'`

```
$s=unit.privat
$Holzbedarf=antoi(crop(crop($s,'HolzBed:(\\d+)'),'\\d+'),10)
```

Dies ergibt den dort gespeicherten Holzbedarf in `$Holzbedarf`.

## Referenzen 

[[substr()|VorlageDokuFcnSubstr]], [[after()|VorlageDokuFcnAfter]], [[before()|VorlageDokuFcnBefore]], [[change()|VorlageDokuFcnChange]], [[match()|VorlageDokuFcnMatch]], [[Reguläre Ausdrücke|VorlageDokuRegulaereAusdruecke]]