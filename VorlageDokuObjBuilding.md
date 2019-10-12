# building 

## Beschreibung 

Das `building` Objekt enthält relevante Informationen über ein bestimmtes Gebäude. Es ist i.d.R. die Abbildung des CR-Blockes `BURG`. Dabei gibt es zwei Möglichkeiten auf ein Gebäude zuzugreifen:

Um ein Gebäude anzusprechen dessen Identifikations-Nummer einem bekannt ist, verwendet man:

```
building[<id>].<Attribut>
```

Kennt man die Bauwerkskennung bei Befehlserstellung nicht, so ermöglicht einem die folgende Lösung den Zugriff auf die Gebäude einer Region.

```
region.building[<Index>].<Attribut>
```

Index kann dabei eine Zahl von `0` bis `region.building.size-1` sein.

## Attribute 

<dl>
<dt><code>Beschr</code></dt><dd> Beschreibungstext des Gebäudes  </dd>
<dt><code>Besitzer</code></dt><dd> Einheit mit Kommando über das Gebäude  </dd>
<dt><code>Bonus</code></dt><dd> Einnahmebonus, den das Gebäude für die Bauern bringt (ab Build 440)  </dd>
<dt><code>Effects.size</code></dt><dd> Anzahl der Effekte, die auf das Bauwerk wirken  </dd>
<dt><code>Effects[&lt;Index&gt;]</code></dt><dd> Die jeweiligen Effects-Einträge  </dd>
<dt><code>Groesse</code></dt><dd> Aktuelle Größe des Bauwerks in Stufen  </dd>
<dt><code>Insassen</code></dt><dd> Anzahl der Personen in dem Bauwerk  </dd>
<dt><code>Kapazitaet</code></dt><dd> Anzahl der Plätze im Bauwerk, falls nicht größenabhängig. 0 sonst.  </dd>
<dt><code>Name</code></dt><dd> Name des Bauwerkes  </dd>
<dt><code>Nummer</code></dt><dd> Eindeutige ID-Kennung  </dd>
<dt><code>Typ</code></dt><dd> Klasse des Bauwerks (also "Burg" oder "Schmiede" o.ä.)  </dd>
<dt><code>Talent</code></dt><dd> benötigtes Mindestbautalent (nur für Eressea)  </dd>
<dt><code>Unterhalt</code></dt><dd> Silberkosten pro Runde für das Bauwerk  </dd>
</dl>

## Referenzen 

[[region|VorlageDokuObjRegion]]