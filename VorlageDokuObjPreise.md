#  PREISE 

## Beschreibung 

Das PREISE-Objekt enthält relevante Handelsgut-Informationen aus dem Basisreport, der für die Vorlage verwendet wurde. Hier kann man auf die wichtigsten Infos zugreifen.

`preise` ist ein Unterobjekt von [[region|VorlageDokuObjRegion]].

Auf Preise kann man zum einen direkt durch dessen Namen zugreifen:

```
region.preise.<Luxusgut>
```

Man erhält dann direkt den Preis. Oder man verwendet einen Index im Bereich `0<=Index<region.preise.size`:

```
region.preise[<Index>].<Attribut>
```

## Attribute 

<dl>
<dt><code>Name</code></dt><dd> Name des Handelsguts  </dd>
<dt><code>Silber</code></dt><dd> Preis  </dd>
</dl>

## Referenzen 

[[region|VorlageDokuObjRegion]]