# typeof() 

Ermittelt den Typ eines Ausdrucks oder einer Variable

## Syntax 

```
<int>=typeof(<exp>)
```

## Beschreibung 

Mittels dieser Funktion kann man den Typ eines Ausdrucks feststellen. Der zurückgegebene Wert ist einer der folgenden:

<dl>
<tr><td  bgcolor="#E0E0E0"> 0 </td><td  bgcolor="#E0E0E0"> TYPE_NULL </td><td  bgcolor="#E0E0E0"> auf diesen Typ liefert [[isnothing|VorlageDokuFcnIsnothing]]() einen Wert ungleich null, dies ist also ein "Nichts" </td></tr>
<tr><td  bgcolor="#E0E0E0"> 1 </td><td  bgcolor="#E0E0E0"> TYPE_ERROR </td><td  bgcolor="#E0E0E0"> dies ist das Ergebnis eines Fehlerhaften Ausdruckes </td></tr>
<tr><td  bgcolor="#E0E0E0"> 2 </td><td  bgcolor="#E0E0E0"> TYPE_INT </td><td  bgcolor="#E0E0E0"> eine Ganzzahl, d.h. ohne Nachkommastellen </td></tr>
<tr><td  bgcolor="#E0E0E0"> 3 </td><td  bgcolor="#E0E0E0"> TYPE_FLOAT </td><td  bgcolor="#E0E0E0"> eine Fließkommazahl </td></tr>
<tr><td  bgcolor="#E0E0E0"> 4 </td><td  bgcolor="#E0E0E0"> TYPE_STRING </td><td  bgcolor="#E0E0E0"> ein String bzw. Textausdruck </td></tr>
<tr><td  bgcolor="#E0E0E0"> 6 </td><td  bgcolor="#E0E0E0"> TYPE_ARRAY </td><td  bgcolor="#E0E0E0"> ein Feld, also [[#array|VorlageDokuCmdArray]] </td></tr>
<tr><td  bgcolor="#E0E0E0"> 7 </td><td  bgcolor="#E0E0E0"> TYPE_DICT </td><td  bgcolor="#E0E0E0"> ein Assoziativer Behälter [[#dict|VorlageDokuCmdDict]] </td></tr>
</dl>

Es ist <em>dringend</em> empfohlen, <em>nicht</em> die Zahlen zu verwenden, da
sie sich in zukünftigen Versionen ändern können. In der `'standard.vms'`
sind daher mittels des [[#const|VorlageDokuCmdConst]]-Befehls die oben
angegebenen Konstanten definiert die man am besten einbindet und
die angepasst werden, wenn sich die Werte ändern

## Parameter 

<dl>
<dt><code>exp</code></dt><dd> Ausdruck oder Variable deren Typ gesucht ist.  </dd>
</dl>

## Beispiel 

<em>Leider noch kein Beispiel.</em>

## Referenzen 

-