# region 

## Beschreibung 

Das `region` Objekt enthält relevante Regions-Informationen aus dem Basisreport, der für die Vorlage verwendet wurde. Hier kann man auf die wichtigsten Infos zugreifen.

Um die Region zu verwenden in der sich die aktuelle Einheit befindet, verwendet man:

```
region.<Attribut>
```

Will man auf eine Region zugreifen, deren Koordinaten man kennt, so erfolgt dies (je nachdem ob Standardebene oder nicht) mit:

```
region[<x>,<y>].<Attribut>
region[<x>,<y>,<ebene>].<Attribut>
```

Man kann auch eine Region in relativer Position zu einer Einheit verwenden:

```
unit.region[<dx>,<dy>].<Attribut>
unit[<enr>].region[<dx>,<dy>].<Attribut>
```

## Attribute 

<dl>
<dt><code>Arbeitsplätze</code></dt><dd> Arbeitsplätze insgesamt (also nicht nur freie)  </dd>
<dt><code>Ausgaben</code></dt><dd> Kosten, die man in dieser Region in einer Runde hat (gemessen an der letzten Runde)  </dd>
<dt><code>Baeume</code></dt><dd> Anzahl der Bäume, die in der Region zur Zeit stehen  </dd>
<dt><code>Bauern</code></dt><dd> Bevölkerungszahl der Bauern  </dd>
<dt><code>Bauwerke</code></dt><dd> Identisch zu <code>building.size</code>, dessen Verwendung vorzuziehen ist  </dd>
<dt><code>building.Size</code></dt><dd> Anzahl der <a href="VorlageDokuObjBuilding"><code>building</code></a> Objekte (bzw. Anzahl der Gebäude) in der Region  </dd>
<dt><code>building[&lt;Index&gt;]</code></dt><dd> Ermöglicht den Zugriff auf die Gebäude in einer Region  </dd>
<dt><code>Char</code></dt><dd> Kartenzeichen der Region für eine ASCII-Karte  </dd>
<dt><code>Durchreise.size</code></dt><dd> Anzahl der Durchreise-Meldungen in der Region  </dd>
<dt><code>Durchreise[&lt;Index&gt;]</code></dt><dd> Die jeweiligen Durchreise-Meldungen  </dd>
<dt><code>Durchschiffung.size</code></dt><dd> Anzahl der Durchschiffungs-Meldungen in der Region  </dd>
<dt><code>Durchschiffung[&lt;Index&gt;]</code></dt><dd> Die jeweiligen Durchschiffungs-Meldungen  </dd>
<dt><code>Effects.size</code></dt><dd> Anzahl der Effekte, die auf die Region wirken  </dd>
<dt><code>Effects[&lt;Index&gt;]</code></dt><dd> Die jeweiligen Effects-Einträge  </dd>
<dt><code>Einheiten</code></dt><dd> Identisch zu <a href="VorlageDokuObjUnit"><code>unit.size</code></a>, dessen Verwendung vorzuziehen ist  </dd>
<dt><code>Einnahmen</code></dt><dd> Silbermenge, die man letzte Runde ungefähr eingenommen hat  </dd>
<dt><code>Eisen</code></dt><dd> Eisenvorrat im Berg, wenn zu sehen (-2 bedeutet die Menge ist unbekannt, -1 es gibt kein Eisen in der Region) </dd>
<dt><code>Gewinn</code></dt><dd> Abschöpfbare Silbermenge mit Steuereintreiben oder Unterhalt ohne die Bauernrücklagen zu senken  </dd>
<dt><code>grenze.Size</code></dt><dd> Anzahl der <a href="VorlageDokuObjGrenze"><code>grenze</code></a> Objekte in der Region  </dd>
<dt><code>grenze[&lt;Index&gt;]</code></dt><dd> Zugriff auf die Subobjekte <a href="VorlageDokuObjGrenze"><code>grenze</code></a> über einen Index  </dd>
<dt><code>Herb</code></dt><dd> Pseudo-Variable für das in der Region vorkommende Kraut (wird z.B. von [:globe_with_meridians:&nbsp;Magellan](http://eressea.upb.de/magellan) geschrieben)  </dd>
<dt><code>Insel</code></dt><dd> Gibt die Zugehörigkeit zu einer Insel an (falls entsprechende [[Insel-Infos|VorlageDoku#insel]] im <a href="http://www.studis.de/Eressea/Tools/">:globe_with_meridians:&nbsp;Mercator</a> bzw. Vorlage-Format gefunden wurden)  </dd>
<dt><code>Laen</code></dt><dd> Laenvorrat im Berg, wenn zu sehen (-2 bedeutet die Menge ist unbekannt, -1 es gibt kein Laen in der Region) </dd>
<dt><code>Land</code></dt><dd> ungleich <code>0</code>, wenn die Region eine Landregion ist  </dd>
<dt><code>Lohn</code></dt><dd> Lohn, den die eigenen Einheiten (nicht die Bauern) für die Arbeit bekommen  </dd>
<dt><code>Mallorn</code></dt><dd> ungleich <code>0</code>, wenn es sich bei den Bäumen um Mallorn handelt  </dd>
<dt><code>Message.Size</code></dt><dd> Anzahl der Regionsmeldungen </dd>
<dt><code>Message.[&lt;Index&gt;].&lt;Attribut&gt;</code></dt><dd> Ermöglicht den Zugriff auf die Attribute der Regionsmeldungen </dd>
<dt><code>Name</code></dt><dd> Name der Region  </dd>
<dt><code>Personen</code></dt><dd> Anzahl eigener Personen in der Region  </dd>
<dt><code>Pferde</code></dt><dd> Bestand freilaufender Pferde der Region  </dd>
<dt><code>Pool.Silber</code></dt><dd> Eigene Silbermenge in der Region  </dd>
<dt><code>Pool.&lt;Gegenstand&gt;</code></dt><dd> Menge eines bestimmten Gegenstandes (z.B. Holz/Silber/...), die in der Region vorhanden ist  </dd>
<dt><code>Pool.Size</code></dt><dd> Anzahl der Einträge im Materialpool </dd>
<dt><code>Pool.[&lt;Index&gt;].Name</code></dt><dd> Bezeichnung eines Gegenstands im Materialpool </dd>
<dt><code>Pool.[&lt;Index&gt;].Anzahl</code></dt><dd> Anzahl des Gegenstands im Materialpool  </dd>
<dt><code>preise.&lt;luxusgut&gt;</code></dt><dd> Handelsgutspreise des angegebenen Luxusgutes  </dd>
<dt><code>preise.Size</code></dt><dd> Anzahl der Luxusgüter über die Preisinformationen vorliegen  </dd>
<dt><code>preise[&lt;Index&gt;].Silber</code></dt><dd> Die Luxusgüterpreise als Array, um eine Bearbeitung ohne Kenntnis der Namen zu ermöglichen  </dd>
<dt><code>preise[&lt;Index&gt;].Name</code></dt><dd> Die Namen der Luxusgüter zu den indizierbaren Preisen  </dd>
<dt><code>resource.Size</code></dt><dd> Gibt die Grösse der Resourcenliste an  </dd>
<dt><code>resource[&lt;Index&gt;].&lt;Attribut&gt;</code></dt><dd> Zugriff auf Attribut der angegebenen Resource. Dabei kann der Index sowohl ein Integer als auch ein String sein.  </dd>
<dt><code>Rekruten</code></dt><dd> Gibt an wieviele Bauern rekrutiert werden können  </dd>
<dt><code>Schiffe</code></dt><dd> Identisch zu <code><a href="VorlageDokuObjShip">ship</a>.size</code>, dessen Verwendung vorzuziehen ist  </dd>
<dt><code>ship.Size</code></dt><dd> Anzahl der <code><a href="VorlageDokuObjShip">ship</a></code> Objekte (bzw. Schiffe) in der Region  </dd>
<dt><code>ship[&lt;Index&gt;]</code></dt><dd> Ermöglicht den Zugriff auf die Schiffe in einer Region  </dd>
<dt><code>Silber</code></dt><dd> Silberreserven der Bauern in der Region  </dd>
<dt><code>Silberpool</code></dt><dd> Eigene Silbermenge in der Region (d.h. der Wert ist gleichbedeutend mit <code>region.Pool.Silber</code>)  </dd>
<dt><code>Steine</code></dt><dd> Anzahl der (sichtbar abbaubaren) Steine in der Region  </dd>
<dt><code>Strasse</code></dt><dd> Prozentuale Fertigstellung der Strassen in der Region (für Spiele/Versionen ohne <code><a href="VorlageDokuObjGrenze">grenze</a></code> Blöcke)  </dd>
<dt><code>Terrain</code></dt><dd> Geländetyp der Region (Ozean, Berge, ...)  </dd>
<dt><code><a href="VorlageDokuObjUnit">unit</a>.Size</code></dt><dd> Anzahl der <code><a href="VorlageDokuObjUnit">unit</a></code> Objekte in der Region (und somit Anzahl der sichtbaren Einheiten)  </dd>
<dt><code><a href="VorlageDokuObjUnit">unit</a>[&lt;Index&gt;]</code></dt><dd> Ermöglicht den Zugriff auf die Einheiten in einer Region  </dd>
<dt><code>Unterhalt</code></dt><dd> Maximale mit Unterhaltung eintreibbare Silbermenge  </dd>
<dt><code>Verorkt</code></dt><dd> 1, falls die Region verorkt ist, 0 sonst.  </dd>
<dt><code>X</code></dt><dd> x-Koordinate der Region  </dd>
<dt><code>Y</code></dt><dd> y-Koordinate der Region  </dd>
<dt><code>Z</code></dt><dd> z-Koordinate der Region  </dd>
</dl>

###  Inseln 

Um Inselzugehörigkeit festzulegen, empfiehlt sich
ein zusätzlicher Karten-CR mit einem Insel-Tag pro Insel,
sprich in irgend einer Region der zusammenhängenden Landmasse.

Man besorgt sich also einen Karten-CR mit passendem Ursprung
oder erzeugt ihn sich (z.B. mit `'-map karte.cr'` bei Vorlage,
oder einfach mit irgendeinem der vielen anderen Tools) und
markiert z.B. die Heimat-Region auf der eigenen Insel im Computer-Report
mit einem Editor im `REGION` Block von

```

REGION 0 0
"Heimatregion";Name
"Ebene";Terrain
...
```

ergänzen zu

```

REGION 0 0
"Heimatregion";Name
"Ebene";Terrain
"Schatzinsel";Insel
...
```

Wenn man nun diesen Karten-CR dem nächsten Aufruf mitgibt,
so wird dieses Tag von Vorlage auch in alle mit dieser
Region verbundenen Land-Regionen übertragen, so das für alle
Regionen der Insel gilt: `region.insel=='Schatzinsel'`

Komplizierter wird es nur, wenn man eine z.B. Halbinsel mit
einem eigenen Namen haben will. Dabei hilft aber, das
dieses "Auslaufen" der Insel-Namen nur in angrenzende
Landregionen ohne Insel-Namen erfolgt. Beispiel:

```

   . . . . . . . .
  . . . . . . . . 
   . a a . b b . .
  . a a a b b b . 
   . . a b . b b .
  . . . . b . . .
   . . . b b . . .
  . . . . . . . .
```

Hier soll der eine Teil der Insel (`a`) "Kierill", der andere
(`b`) "Targarn" heissen. Dann muß man halt nur die Grenzregionen
mit Insel-Tags markieren, der Rest läuft dann automatisch.
Also reicht es aus, alle im folgenden groß geschrieben Regionen
mit entsprechenden Namen zu versehen:

```

   . . . . . . . .
  . . . . . . . . 
   . a a . b b . .
  . a a A B b b . 
   . . A B . b b .
  . . . . b . . .
   . . . b b . . .
  . . . . . . . .
```

## Referenzen 

-