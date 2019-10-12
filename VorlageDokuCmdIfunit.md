# #ifunit 

Ausführung von Befehlen in Abhängigkeit vom Vorhandensein einer Einheit

## Syntax 

```
#ifunit <Einheitennummer> { Befehl1 [: ...] } [#else { Befehl2 [: ...] }]
```

## Beschreibung 

Dieser Metabefehl ermöglicht es, in Abhängigkeit von der Anwesenheit einer bestimmten Einheit in der Region in der sich die Ausführende Einheit befindet, einen Befehlsblock auszuführen oder nicht. Es wird dazu nachgesehen ob die Einheit mit der Kennung Einheitennummer in der gleichen Region ist. Ist dies der Fall, so wird der direkt folgende Block ausgeführt, anderenfalls der einem [[#else|VorlageDokuCmdElse]] folgende Block, oder wenn dieser nicht existiert nach dem [[#ifunit|VorlageDokuCmdIfunit]] in der Ausführung fortgefahren.

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[#if|VorlageDokuCmdIf]], [[#ifregion|VorlageDokuCmdIfregion]]