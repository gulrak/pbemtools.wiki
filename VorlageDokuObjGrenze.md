# grenze 

## Beschreibung 

Das Objekt `grenze` enthält die Informationen aus dem GRENZE-Block des CRs. Dieser Block wird u.a. in Eressea dazu verwendet um Objekte oder Phänomene zwischen zwei Regionen zu beschreiben, also für Straßen, Nebelwände und Ähnliches. Verwendet wird es immer über ein [[region|VorlageDokuObjRegion]] Object:

```
region.grenze[<idx>].<Attribut>
```

## Attribute 

<dl>
<dt><code>Effects.size</code></dt><dd> Anzahl der Effekte, die auf die Grenze wirken  </dd>
<dt><code>Effects[&lt;idx&gt;]</code></dt><dd> Die jeweiligen Effects-Einträge  </dd>
<dt><code>Prozent</code></dt><dd> Grad der Vollendung des Grenzobjektes  </dd>
<dt><code>Richtung</code></dt><dd> Die Richtung in der das Objekt liegt. Dabei entspricht z.B. <code>0</code> bei Eressea Nordwesten und die weiteren Nummern den Himmelsrichtungen im Uhrzeigersinn  </dd>
<dt><code>Typ</code></dt><dd> Art des Grenzobjektes (z.B. "Strasse")  </dd>
</dl>

## Referenzen 

[[region|VorlageDokuObjRegion]]