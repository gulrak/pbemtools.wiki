# unit 

Stellt die Daten über eine Einheit bereit

## Beschreibung 

Das `unit` Objekt enthält relevante Einheiten-Informationen aus dem Basisreport, der für die Vorlage verwendet wurde. Hier kann man auf die wichtigsten Infos zugreifen.

Um auf die aktuelle Einheit zuzugreifen, verwendet man:

```
unit.<Attribut>
```

Will man auf eine Einheit zugreifen, deren Einheitennummer man kennt, so erfolgt dies mit:

```
unit[<enr>].<Attribut>
```

Man kann auch über die Region die Einheiten erreichen:

```
region.unit[<index>].<Attribut>
region[<x>,<y>].unit[<index>].<Attribut>
```

Index kann dabei eine Zahl von `0` bis `region.einheiten-1` sein.

## Attribute 

<dl>
<dt><code>Alias</code></dt><dd> Nummer der letzten Runde vor <code>NUMMER EINHEIT</code>  </dd>
<dt><code>Anzahl</code></dt><dd> Anzahl der Personen in der Einheit  </dd>
<dt><code>Anderepartei</code></dt><dd> Partei, als die die Einheit verkleidet ist  </dd>
<dt><code>Aura</code></dt><dd> Aktueller Aura-Pegel  </dd>
<dt><code>Auramax</code></dt><dd> Maximaler Aura-Pegel  </dd>
<dt><code>Bauwerk</code></dt><dd> Nummer des Bauwerkes, in dem die Einheit ist (oder 0)  </dd>
<dt><code>Beschr</code></dt><dd> Beschreibung der Einheit  </dd>
<dt><code>Bewacht</code></dt><dd> Bewache-Status der Einheit  </dd>
<dt><code>Commands.size</code></dt><dd> Befehlseinträge der Einheit  </dd>
<dt><code>Commands[&lt;idx&gt;]</code></dt><dd> Die jeweiligen Befehls-Einträge  </dd>
<dt><code>Effects.size</code></dt><dd> Anzahl der Effekte, die auf die Einheit wirken  </dd>
<dt><code>Effects[&lt;idx&gt;]</code></dt><dd> Die jeweiligen Effects-Einträge  </dd>
<dt><code>Einheitsbotschaften.size</code></dt><dd> Anzahl der Botschaften an die Einheit  </dd>
<dt><code>Einheitsbotschaften[&lt;idx&gt;]</code></dt><dd> Die jeweiligen Botschaften  </dd>
<dt><code>frei.reiten</code></dt><dd> freie Kapazität, wenn die Einheit reitet  </dd>
<dt><code>frei.gehen</code></dt><dd> freie Kapazität, wenn die Einheit geht  </dd>
<dt><code>Gegenstaende.size</code></dt><dd> Anzahl der verschiedenen Gegenstände in der Einheit  </dd>
<dt><code>Gegenstaende[&lt;idx&gt;].Anzahl</code></dt><dd> Anzahl der Gegenstände des idx-ten Typs  </dd>
<dt><code>Gegenstaende[&lt;idx&gt;].Name</code></dt><dd> Bezeichnung der Gegenstände des idx-ten Typs  </dd>
<dt><code>&lt;Gegenstand&gt;</code></dt><dd> Menge von diesen Gegenstand (die Gegenstandsnamen müssen im Singular sein, wie im CR, Umlaute oder Umlautumschreibungen ist egal)  </dd>
<dt><code>Gewicht</code></dt><dd> Gewicht der Einheit in GE  </dd>
<dt><code>Gruppe</code></dt><dd> Ungleich 0, wenn die Einheit in einer Gruppe ist  </dd>
<dt><code>Gruppe.&lt;attribut&gt;</code></dt><dd> Attribute der [[Gruppe|VorlageDokuObjGruppe]], in der die Einheit ist  </dd>
<dt><code>HasMetas</code></dt><dd> Ungleich 0, wenn die Einheit eigene Metabefehle hat  </dd>
<dt><code>Hunger</code></dt><dd> Hungerflag  </dd>
<dt><code>Kampfstatus</code></dt><dd> Kampfstatus der Einheit, wie im CR  </dd>
<dt><code>Kampfzauber.size</code></dt><dd> Anzahl der Kampfzauber-Einträge in der Einheit  </dd>
<dt><code>Kampfzauber[&lt;idx&gt;].Key</code></dt><dd> Report-Block-Key des Kampfzauber-Eintrages  </dd>
<dt><code>Kampfzauber[&lt;idx&gt;].&lt;Attribut&gt;</code></dt><dd> Zugriff auf Kampfzauber.  </dd>
<dt><code>kap.reiten</code></dt><dd> Gesamtkapazität, wenn die Einheit reitet  </dd>
<dt><code>kap.gehen</code></dt><dd> Gesamtkapazität, wenn die Einheit geht  </dd>
<dt><code>Name</code></dt><dd> Der Name der Einheit  </dd>
<dt><code>Nummer</code></dt><dd> Gibt die Einheitennummer an (Base36)  </dd>
<dt><code>Output[&lt;idx&gt;]</code></dt><dd> Zugriff auf die bisher durch Metabefehle erzeugten Zeilen von Einheitsbefehlen (so wie sie in der Zugvorlage auftauchen). Es wirkt wie echtes [[#array|VorlageDokuCmdArray]], erlaubt also Zuweisung zu Elementen. </dd>
<dt><code>Output.Size</code></dt><dd> Gibt die Anzahl der bisher erzeugten Einheitsbefehle zurück.  </dd>
<dt><code>Partei</code></dt><dd> Parteinummer der Partei, zu der die Einheit gehört  </dd>
<dt><code>Parteiname</code></dt><dd> Parteiname der Partei der Einheit  </dd>
<dt><code>Parteitarnung</code></dt><dd> Parteitarnungszustand der Einheit  </dd>
<dt><code>Position</code></dt><dd> Position der Einheit in einem Gebäude/Schiff (0 wenn ausserhalb)  </dd>
<dt><code>Privat</code></dt><dd> Private Beschreibung der Einheit  </dd>
<dt><code>[[region|VorlageDokuObjRegion]][&lt;dx&gt;,&lt;dy&gt;]</code></dt><dd> Ermöglicht den Zugriff auf Regionen relativ zur Position dieser Einheit (immer in der gleichen Ebene wie die Einheit)  </dd>
<dt><code>Schiff</code></dt><dd> Nummer des Schiffes, an Bord dessen die Einheit ist (oder 0)  </dd>
<dt><code>Silber</code></dt><dd> Silbermenge der Einheit  </dd>
<dt><code>Talente.size</code></dt><dd> Anzahl der Talente der Einheit  </dd>
<dt><code>Talente[&lt;idx&gt;].Name</code></dt><dd> Name des idx-ten Talents  </dd>
<dt><code>Talente[&lt;idx&gt;].Stufe</code></dt><dd> Stufe des idx-ten Talents  </dd>
<dt><code>Talente[&lt;idx&gt;].Tage</code></dt><dd> Tage des idx-ten Talents  </dd>
<dt><code>Talente.&lt;Talent&gt;[&lt;idx&gt;]</code></dt><dd> Lerntage (idx=0) oder Stufe (idx=1) Talents  </dd>
<dt><code>&lt;Talent&gt;.Stufe</code></dt><dd> Stufe, die die Einheit in diesem Talent erreicht hat  </dd>
<dt><code>&lt;Talent&gt;.Tage</code></dt><dd> Anzahl der Lerntage in dem Talent (auch bei den Talenten ist Umlaut oder Umlautumschreibung gleichwertig)  </dd>
<dt><code>Temp</code></dt><dd> Tempnummer in der letzten Runde  </dd>
<dt><code>Typ</code></dt><dd> Rasse der Einheit  </dd>
<dt><code>Unaided</code></dt><dd> wenn dieser Wert ungleich 0 ist, zeigt dies an, daß ihr in Kämpfen keine Hilfe zuteil wird  </dd>
<dt><code>Verkleidet</code></dt><dd> Partei, als die die Einheit verkleidet ist  </dd>
<dt><code>Verraeter</code></dt><dd> Flag in Einheiten, die sich als eigene ausgeben  </dd>
<dt><code>WahrerTyp</code></dt><dd> tatsächliche Rasse bei rassegetarnten Einheiten  </dd>
<dt><code>X</code></dt><dd> x-Position der Einheit in Report-Koordinaten  </dd>
<dt><code>Y</code></dt><dd> y-Position der Einheit in Report-Koordinaten  </dd>
<dt><code>Z</code></dt><dd> z-Position der Einheit in Report-Koordinaten (also quasi die Ebene)  </dd>
</dl>

## Referenzen 

-