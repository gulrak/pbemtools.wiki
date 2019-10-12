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
<dt><code>$Var1</code><br><code>$Var2</code><br><code>$Var3</code></dt><dd>Bezeichner der Variablen die angelegt werden sollen. Groß- und Kleinschreibung wird unterschieden.</dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[#array|VorlageDokuCmdArray]], [[#dict|VorlageDokuCmdDict]]