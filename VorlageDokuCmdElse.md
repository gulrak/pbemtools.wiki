# #else 

Alternativen Ausführungsblock für eine Bedingung einleiten

## Syntax 

```
#if <Bedingung> { Befehl1 [: ...] } [#else { Befehl2 [: ...] }]
#ifregion <Regionsname> { Befehl1 [: ...] } [#else { Befehl2 [: ...] }]
#ifunit <Einheitennummer> { Befehl1 [: ...] } [#else { Befehl2 [: ...] }]
```

## Beschreibung 

Mittels [[`#else`|VorlageDokuCmdElse]] kann man bei bedingten Ausführungen angeben, welche Befehle
für den Fall gelten das die Bedingung nicht greift.

## Referenzen 

[[#if|VorlageDokuCmdIf]], [[#ifregion|VorlageDokuCmdIfregion]], [[#ifunit|VorlageDokuCmdIfunit]]