# and() 

Binäre UND-Verknüpfung

## Syntax 

```
int=and(expr1,expr2)
```

## Beschreibung 

Diese Funktion ermittelt den binären UND-Wert der beiden Parameter.

## Parameter 

<dl>
<dt><code>expr1</code></dt><dd> Erster Operand der verknüpft werden soll. </dd>
<dt><code>expr2</code></dt><dd> Zweiter Operand. </dd>
</dl>

## Beispiel 

```
#if and(partei[$pnr].status,8)
{
    #debug 'HELFE GIB ist gesetzt'
}
```

Gibt `HELFE GIB ist gesetzt` aus, wenn zur Partei mit der Nummer in $pnr der GIB-Hilfsstatus gesetzt ist.

## Referenzen 

[[or()|VorlageDokuFcnOr]], [[xor()|VorlageDokuFcnXor]], [[not()|VorlageDokuFcnNot]]