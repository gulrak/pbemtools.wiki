# #include 

Einbinden weiterer Skriptdateien

## Syntax 

```
#include File
```

## Beschreibung 

Dieser Befehl ermöglicht es, aus einer eigenen Skriptdatei weitere einzubinden so das man diese nicht beim Aufruf mit `'-i'` angeben muß. Pfadangaben aus der Konfigurationsdatei des Spiels werden dabei berücksichtigt.

Es ist zum Beispiel zu empfehlen in der eigenen Skriptdatei `standard.vms` einzubinden, weil darin u.U. nützliche Funktionen oder zukünftige Erweiterungen oder Korrekturen am Vorlage-Verhalten realisiert werden.

## Parameter 

File      Skriptdatei die eingebunden werden soll, evtl. mit Pfadangabe

## Referenzen 

Aufruf, Konfiguration