#  GRUPPE 

## Beschreibung 

Das GRUPPE-Objekt enthält relevante Informationen zu einer Gruppe, also einer Organisationshilfe für Einheiten.

`Gruppe` ist ein Unterobjekt von [[unit|VorlageDokuObjRegion]] wo es über `unit.gruppe.<Attribut>` benutzt wird, sowie von [[report|VorlageDokuObjReport]] wo es über einen fortlaufenden Index (`0` bis `report.gruppe.size`) als `report.gruppe[<Index>].<Attribut>` erreicht werden kann.

## Attribute 

<dl>
<dt><code>Allianz[&lt;PNr&gt;]</code></dt><dd> Helfe-Status der Gruppe gegenüber der Partei <code>PNr</code>  </dd>
<dt><code>Name</code></dt><dd> Name der Gruppe  </dd>
<dt><code>Nummer</code></dt><dd> Base36-Nummer der Gruppe  </dd>
</dl>

## Referenzen 

[[report|VorlageDokuObjReport]], [[unit|VorlageDokuObjRegion]]