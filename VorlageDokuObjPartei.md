# partei 

## Beschreibung 

Das `partei` Objekt enthält die Informationen, die über die jeweiligen Parteien aus dem Report gewonnen werden konnten. Es sind also alle Attribute der CR-Blöcke `PARTEI`, `ALLIANZ`, bzw. `ADRESSEN` u. `ALLIIERTE` (je nach Spiel) vorhanden.

Um auf die Daten einer Partei zuzugreifen, verwendet man:

```
partei[<nummer>].<Attribut>
```

:information_source: **ACHTUNG:** Die meisten der Attribute existieren nur für die eigene Partei!

## Attribute 

<dl>
<dt><code>AnzahlPersonen</code></dt><dd> Anzahl der Personen in der Partei (nur eigene Partei)  </dd>
<dt><code>Allianz[&lt;PNr&gt;]</code></dt><dd> Der Helfe-Status der Partei des Partei-Objektes im Verhältnis zur Partei <code>&lt;PNr&gt;</code> </dd>
<dt><code>Banner</code></dt><dd> Das Banner der Partei  </dd>
<dt><code>Email</code></dt><dd> Die Adresse, unter der man den Spieler erreichen kann  </dd>
<dt><code>Locale</code></dt><dd> Die eingestellte Sprache (nur eigene Partei)  </dd>
<dt><code>Magiegebiet</code></dt><dd> Das gewählte Magiegebiet der Partei (nur eigene Partei)  </dd>
<dt><code>Optionen</code></dt><dd> Die Optionen (Bitkombination als Nummer) der Partei (nur eigene Partei)  </dd>
<dt><code>Parteiname</code></dt><dd> Der Name der Partei  </dd>
<dt><code>Punkte</code></dt><dd> Der Punktestand (nur eigene Partei)  </dd>
<dt><code>Punktedurchschnitt</code></dt><dd> Der Durchschnitt an Punkten für eine Partei aus meiner Altersgruppe (nur eigene Partei)  </dd>
<dt><code>Rekrutierungskosten</code></dt><dd> Kosten pro neuem Angehörigen dieser Partei (nur eigene Partei)  </dd>
<dt><code>Status</code></dt><dd> Der eigene Status zu dieser Partei  </dd>
<dt><code>Typ</code></dt><dd> Rasse, der die Mitglieder der Partei normalerweise angehören (nur eigene Partei)  </dd>
<dt><code>Typprefix</code></dt><dd> Rassenprefix der Partei, falls einer gesetzt wurde (Build 441)  </dd>
</dl>

## Referenzen 

-