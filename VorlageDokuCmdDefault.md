# #default 

Einbetten der langen Original-Befehle in die Vorlage

## Syntax 

```
#default
```

## Beschreibung 

Der Befehl ermöglich es, die normalerweise durch Metabefehle unterdrükten Befehle aus dem Report in die Vorlage zu übernehmen.

## Beispiel 

Der Befehl ist vor allem in Verbindung mit dauerhaften Befehlen Sinnvoll. Hier ein Beispiel mit ROUTE. Der ROUTE-Befehl kann ja nicht in [[#forever|VorlageDokuCmdForever]] verwendet werden, weil er vom Server verändert werden soll. Also muß er so benutzt werden, aber die Metabefehle überleben. Das Beispiel zeigt wie das benutzt wird.

```
EINHEIT foo; Trageviel [1,140$] hinten
  ; Dieser Transporter pendelt mit dem ROUTE-Befehl
  ; der ja eigentlich nächste Runde unterdrükt
  ; würde (weg. der Metabefehle) aber durch das
  ; default erhalten bleibt.
  // #ifregion 'Magrathea' { GIB 1234 unit.stein Stein }
  // #default
  ROUTE Osten Nordosten Suedwesten Westen
```

## Referenzen 

-