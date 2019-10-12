# #notrace 

Deaktivieren der Unterstützung zur Fehlersuche

## Syntax 

```
#notrace
```

## Beschreibung 

Dieser Befehl schaltet die durch [[#trace|VorlageDokuCmdTrace]] aktivierte Ablaufverfolgung wieder ab, so das das Programm wieder schnell und ohne zusätzliche Ausgaben abläuft.

Man verwendet ihn vor allem am Ende von Unterprogrammen in denen man einen Fehler gesucht hat.

[[#notrace|VorlageDokuCmdNotrace]] ist gleichbedeutend mit [[#trace|VorlageDokuCmdTrace]] 0 sowie dem `'q'`-Befehl des Skriptdebuggers.

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[#trace|VorlageDokuCmdTrace]], [[SkriptDebugger|VorlageDokuSkriptDebugger]]