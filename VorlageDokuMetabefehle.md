# Metabefehle 

Metabefehle sind Befehle die in der Regel auf der Ebene von PBEM-Befehlen stehen. Sie werden
jedoch nicht wie diese in die Ausgabe übernommen, sondern von Vorlage interpretiert. Sie
dienen dazu Bedingte Ausführungen zu steuern oder Ausgaben durchzuführen. Daher werden sie
in folgende Gruppen eingeteilt:

## Kontrollanweisungen 

Mit Kontrollanweisungen können bedingt oder unbedingt andere Anweisungen oder PBEM-Befehle
ausgeführt werden. Zu den Kontrollanweisungen gehören folgende Metabefehle:

[[#after|VorlageDokuCmdAfter]], [[#break|VorlageDokuCmdBreak]], [[#call|VorlageDokuCmdCall]], [[#every|VorlageDokuCmdEvery]], [[#forever|VorlageDokuCmdForever]], [[#if|VorlageDokuCmdIf]], [[#ifregion|VorlageDokuCmdIfregion]], [[#ifunit|VorlageDokuCmdIfunit]], [[#next|VorlageDokuCmdNext]], [[#return|VorlageDokuCmdReturn]], [[#while|VorlageDokuCmdWhile]]


## Ein-/Ausgabeanweisungen 

Diese Metabefehle erlauben es auf verschiedene Weise Daten ein- bzw. auszugeben:

[[#config|VorlageDokuCmdConfig]], [[#debug|VorlageDokuCmdDebug]], [[#default|VorlageDokuCmdDefault]], [[#input|VorlageDokuCmdInput]], [[#message|VorlageDokuCmdMessage]], [[#table|VorlageDokuCmdTable]], [[#tag|VorlageDokuCmdTag]]


## Definitionsanweisungen 

Die Definitionsanweisungen erzeugen Variablen, Funktionen oder Prozeduren zur späteren
Verwendung im Skript. In den aktuellen Versionen von Vorlage ist für Variable die
Definition standardmäßig nicht vorgeschrieben. Erst durch Verwendung der Aufrufoption
[[ `-fd` |VorlageDokuAufruf]] kann dies erzwungen werden. Der Vorteil ist, das Tippfehler
leichter gefunden werden, da Vorlage solche Variablen dann als undefiniert meldet.

[[#array|VorlageDokuCmdArray]], [[#dict|VorlageDokuCmdDict]], [[#func|VorlageDokuCmdFunc]], [[#proc|VorlageDokuCmdProc]], [[#var|VorlageDokuCmdVar]]


## Debuging-Anweisungen 

Diese Metabefehle dienen der Unterstützung bei der Fehlersuche:

[[#debug|VorlageDokuCmdDebug]], [[#notrace|VorlageDokuCmdNotrace]], [[#trace|VorlageDokuCmdTrace]]


## Sonstige 

Folgende Metabefehle passen in keine der Gruppen. Sie dienen speziellen aufgaben wie dem
Einbinden weiterer Skriptdateien oder dem Sortieren von Feldern:

[[#include|VorlageDokuCmdInclude]], [[#sort|VorlageDokuCmdSort]]