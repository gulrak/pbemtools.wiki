# races 

## Beschreibung 

Das Objekt `races` bildet die Regelinformationen über die Rassen des Spiels in einem Objekt ab. Die Informationen stammen dabei aus der Konfigurationsdatei und für jeden Attributsnamen in der ersten Spalte gibt es ein Attribut in dem Objekt.

Um auf die Daten einer Rasse zuzugreifen, verwendet man:

```
races[<Name>].<Attribut>
```

## Attribute 

<dl>
<dt><code>Einzahl</code></dt><dd> Bezeichnung der Rasse im Singular  </dd>
<dt><code>Gewicht</code></dt><dd> Gewicht in GE eines Wesens dieser Rasse  </dd>
<dt><code>Kapazität</code></dt><dd> Tragekapazität in GE  </dd>
<dt><code>Magieresistenz</code></dt><dd> Resistenz gegen Magische Effekte  </dd>
<dt><code>Mehrzahl</code></dt><dd> Bezeichnung der Rasse im Plural  </dd>
<dt><code>Rekrutierungskosten</code></dt><dd> Kosten zur Rekrutierung eines Individuums  </dd>
<dt><code>Rüstung</code></dt><dd> Natürliche Rüstung dieser Rasse  </dd>
<dt><code>Trefferpunkte</code></dt><dd> Anzahl der Trefferpunkte, die ein Individuum einstecken kann  </dd>
<dt><code>Unterhalt</code></dt><dd> Kosten pro Runde für Ernährung  </dd>
<dt><code>Wagenzug</code></dt><dd> Anzahl der Individuen, um einen Wagen ohne Pferde zu ziehen oder 0, wenn nicht möglich  </dd>
<dt><code>&lt;Talent&gt;</code></dt><dd> Bonus (positiv) oder Malus (negativ) auf das entsprechende Talent  </dd>
</dl>

## Referenzen 

-