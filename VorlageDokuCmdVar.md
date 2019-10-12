# #var 

Deklaration von Variablen

Syntax

```
#var $Var1 [$Var2 [$Var3 [...]]]
```

## Beschreibung 

Der Befehl erlaubt es Variable anzulegen. Verwendet man ihn außerhalb von Funktionen oder Prozeduren, so sind die Variablen global, d.h. von allen Funktionen, Prozeduren und den eingebetteten Befehlen der Einheiten aus sichtbar. Wird er hingegen innerhalb der Funktionen oder Prozeduren verwendet, so ist die Sichtbarkeit auf diese beschränkt und die Variablen werden nach Verlassen gelöscht.

:information_source: **ACHTUNG:** Es ist nicht möglich [[#var|VorlageDokuCmdVar]] innerhalb der Zugvorlage (bzw. dem CR) zu verwenden.

## Parameter 
<dl>
<tr><td  bgcolor="#E0E0E0"> $Var1<br />$Var2<br />$Var3<br />  </td><td  bgcolor="#E0E0E0"> Bezeichner der Variablen die angelegt werden sollen. Groß- und Kleinschreibung wird unterschieden.  </td></tr>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[#array|VorlageDokuCmdArray]], [[#dict|VorlageDokuCmdDict]]