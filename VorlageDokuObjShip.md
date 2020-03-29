# ship 

## Beschreibung 

Das Object `ship` wird benutzt, um auf die Daten von Schiffen zuzugreifen. Es kann auf zwei Arten verwendet werden.

Um ein Schiff anzusprechen dessen Identifikations-Nummer einem bekannt ist, verwendet man:

```
ship[<id>].<Attribut>
```

Kennt man die Schiffskennung bei Befehlserstellung nicht, so ermöglicht einem die folgende Lösung den Zugriff auf die Schiffe einer Region.

```
region.ship[<Index>].<Attribut>
```

Index kann dabei eine Zahl von `0` bis `region.ship.size-1` sein.

## Attribute 

<dl>
<dt><code>Anzahl</code></dt><dd> Anzahl der Schiffe einer Flotte (ab v1.7, wenn das Spiel Flotten unterstützt)</dd>
<dt><code>Beschr</code></dt><dd> Beschreibung des Schiffes  </dd>
<dt><code>Effects.size</code></dt><dd> Anzahl der Effekte, die auf das Schiff wirken  </dd>
<dt><code>Effects[&lt;idx&gt;]</code></dt><dd> Die jeweiligen Effects-Einträge  </dd>
<dt><code>Größe</code></dt><dd> Größe des Schiffes in Größenpunkten (z.B. bei Eressea kleiner dem Maximum, wenn das Schiff noch in Bau ist)  </dd>
<dt><code>Insassen</code></dt><dd> Anzahl der Personen im Schiff  </dd>
<dt><code>Kapazität</code></dt><dd> Kapazität des Schiffstyps  </dd>
<dt><code>Kapitän</code></dt><dd> Nummer der Einheit, die das Kommando über das Schiff hat  </dd>
<dt><code>Küste</code></dt><dd> Ablegerichtung des Schiffes  </dd>
<dt><code>Ladung</code></dt><dd> Aktuelle Ladung des Schiffes in Gewichtseinheiten  </dd>
<dt><code>MaxLadung</code></dt><dd> Maximal mögliche Ladung in Gewichtseinheiten, unter Berücksichtigung des Schadens  </dd>
<dt><code>Name</code></dt><dd> Name des Schiffes  </dd>
<dt><code>Nummer</code></dt><dd> Eindeutige ID-Kennung  </dd>
<dt><code>Prozent</code></dt><dd> Fertigstellungsanteil des Schiffes (z.B in Empiria)  </dd>
<dt><code>Schaden</code></dt><dd> Schaden (z.B. durch Sturm) des Schiffes in Prozent  </dd>
<dt><code>Typ</code></dt><dd> Klasse des Schiffes (also "Karavelle" oder "Boot" o.ä.)  </dd>
</dl>

## Referenzen 

-