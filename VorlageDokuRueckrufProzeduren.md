# Rückruf-Prozeduren 

Rückruf-Prozeduren (Callbacks) sind Prozeduren oder Funktionen, die von Vorlage unter bestimmten Bedingungen oder zu bestimmten Zeitpunkten der Vorlagenerstellung aufgerufen werden, wenn sie existieren. Wenn sie nicht existieren wird ohne sie normal weitergearbeitet.

Sie dienen dazu, allgemeine Verhaltensweisen und Regeln zu implementieren, ohne in den Zügen übermäßig viele Befehle stehen zu haben. Das macht den Zug übersichtlicher und entlastet auch den Spielserver.

## Existierende Rückruf-Prozeduren 

Folgende Prozeduren werden zu den genannten Zeitpunkten aufgerufen, sofern sie existieren:

<dl>
<dt><code>[[OnInit|VorlageDokuOnInit]]</code></dt><dd> Aufruf erfolgt zum Beginn der Zugerstellung  </dd>
<dt><code>[[OnExit|VorlageDokuOnExit]]</code></dt><dd> Wird am Ende der Zugerstellung aufgerufen  </dd>
<dt><code>[[OnRegion|VorlageDokuOnRegion]]</code></dt><dd> Vor der Abarbeitung jeder Region  </dd>
<dt><code>[[EndRegion|VorlageDokuEndRegion]]</code></dt><dd> Nach der Abarbeitung jeder Region  </dd>
<dt><code>[[OnBuilding|VorlageDokuOnBuilding]]</code></dt><dd> Wird nach [[OnRegion|VorlageDokuOnRegion]] und vor [[EndRegion|VorlageDokuEndRegion]] aufgerufen </dd>
<dt><code>[[OnShip|VorlageDokuOnShip]]</code></dt><dd> Wird nach [[OnRegion|VorlageDokuOnRegion]] und vor [[EndRegion|VorlageDokuEndRegion]] aufgerufen </dd>
<dt><code>[[OnUnit|VorlageDokuOnUnit]]</code></dt><dd> Vor jeder Einheit  </dd>
<dt><code>[[EndUnit|VorlageDokuEndUnit]]</code></dt><dd> Nach jeder Einheit  </dd>
<dt><code>[[CreateRegionHeader|VorlageDokuCreateRegionHeader]]</code></dt><dd> Übernimmt, wenn vorhanden, die Ausgabe des Regionskopfes  </dd>
<dt><code>[[CreateUnitHeader|VorlageDokuCreateUnitHeader]]</code></dt><dd> Übernimmt, wenn vorhanden, die Ausgabe des Einheitenkopfes  </dd>
<dt><code>[[CalcUnitCapacities|VorlageDokuCalcUnitCapacities]]</code></dt><dd> Eine Rückruf-Funktion, die die Kapazitätsberechnungen übernimmt, wenn sie existiert  </dd>
<dt><code>[[OutputLineFilter|VorlageDokuOutputLineFilter]]</code></dt><dd> Eine Rückruf-Funktion, die das Filtern der Zugvorlage-Ausgaben ermöglicht  </dd>
</dl>