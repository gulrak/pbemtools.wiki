# report 

## Beschreibung 

Das `report` Objekt enthält relevante Informationen aus dem Basisreport, der für die Vorlage verwendet wurde. Hier kann man auf die wichtigsten globalen Infos zugreifen.

Um das Objekt zu benutzen verwendet man:

```
report.<Attribut>
report[<dr>].<Attribut>
```

wobei im zweiten Fall eine Runden-Distanz angegeben werden kann, also z.B. -1 für die Vorrunde, falls der Vorrunden-CR ebenfalls beim Start übergeben wurde.

## Attribute 

<dl>
<dt><code>Message.size</code></dt><dd> Anzahl der Messages im Report  </dd>
<dt><code>Message[&lt;idx&gt;].&lt;Attribut&gt;</code></dt><dd> Nachrichten des Bezugsreports. Attribute: <code>rendered</code> für den Text der Nachricht, sowie alle anderen Attribute eines <code>MESSAGE</code> Blocks  </dd>
<dt><code>Partei</code></dt><dd> Gibt die Nummer der Partei an (Basis häng von Config Datei ab)  </dd>
<dt><code>Personen</code></dt><dd> Enthält die Anzahl der Personen dieser Partei  </dd>
<dt><code>[[region|VorlageDokuObjRegion]].size</code></dt><dd> Anzahl der Regionen im Report  </dd>
<dt><code>[[region|VorlageDokuObjRegion]][&lt;idx&gt;]</code></dt><dd> Unterobjekt zum Zugriff auf die Regionen im Report  </dd>
<dt><code>Rekrutierungskosten</code></dt><dd> Die Rassenspezifischen Kosten, die man für eine Person zahlt (z.B. 110 beim Zwerg in Eressea)  </dd>
<dt><code>Runde</code></dt><dd> Die Auswertungsrunde (z.B. 159 im März 14 bei Eresseas alter Zeitrechnung)  </dd>
<dt><code>Spiel</code></dt><dd> Enthält den Namen des Spiels, aus dem der Report stammt (sofern vorhanden, default "Eressea" o. "Empiria" je nach Version des CR) (ab Build 440)  </dd>
</dl>

## Referenzen 

-