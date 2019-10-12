# #ifregion 

Ausführung von Befehlen in Abhängigkeit von der Region

## Syntax 

```
#ifregion <Regionsname> { Befehl1 [: ...] } [#else { Befehl2 [: ...] }]
```

## Beschreibung 

Dieser Metabefehl ermöglicht es, in Abhängigkeit der Region in der sich die Ausführende Einheit befindet, einen Befehlsblock auszuführen oder nicht. Regionsname ist dabei wird dabei mit dem Namen der aktuellen Region verglichen. Sind beide gleich, so wird der direkt folgende Block ausgeführt, anderenfalls der einem [[`#else`|VorlageDokuCmdElse]] folgende Block, oder wenn dieser nicht existiert nach dem [[`#ifregion`|VorlageDokuCmdIfregion]] in der Ausführung fortgefahren.

Aufgrund der Abhängigkeit von einem gültigen Regionskontext darf [[`#ifregion`|VorlageDokuCmdIfregion]] nur in Einheiten, also der Zugvorlage, sowie in [[`OnRegion`|VorlageDokuOnRegion]] und [[`EndRegion`|VorlageDokuEndRegion]] verwendet werden.

## Parameter 

<dl>
<dt><code>Regionsname</code></dt><dd> Ist die Einheit in dieser Region, so wird der Teil im ersten Klammerblock ausgeführt. Andernfalls wird nach dem [[#if|VorlageDokuCmdIf]] oder im Klammerblock des <code>[[#else|VorlageDokuCmdElse]]</code> fortgefahren. </dd>
</dl>

## Beispiel 

Ein Wagenzug soll zwischen zwei Regionen (Thule und Omsk) auf einer W-NW-SO-O-Route pendeln:

```
EINHEIT tr3k; Die Schlepper [4,200$]
  // #ifregion 'Thule' { NACH Westen Nordwesten }
  // #ifregion 'Omsk' { NACH Suedosten Osten }
  ... (hier könnten Be- und Entladebefehle folgen)
```

Man könnte natürlich auch [:globe_with_meridians:&nbsp;ROUTE](http://www.eressea.de/rules/de/BefListe.html#ROUTE) oder [[#every|VorlageDokuCmdEvery]] benutzen, aber wenn man z.B. mal eine Runde verweilen, oder einen dringenden Abstecher aus der Route heraus machen, so muß man einiges anpassen. Dieses "Skript" aber wirkt ausserhalb der beiden Regionen nicht und setzt seine Arbeit gleich bei wiedereintreffen in einer der beiden Regionen fort, als ob nichts war.

## Referenzen 

[[#if|VorlageDokuCmdIf]], [[#ifunit|VorlageDokuCmdIfunit]]