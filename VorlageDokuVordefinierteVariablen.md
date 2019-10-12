# Vordefinierte Variablen 

Vorlage erzeugt bei der Ausführung der Skripte schon von sich aus einige Variablen, die verschiedenen Zwecken dienen.

## Variablen 

<dl>
<dt><code>$CURRENTMETA</code></dt><dd> Index des aktuellen Metabefehls der aktuellen Einheit in </code>UNIT.OUTPUT</code> bei Verwendung der Option <code>'--fullcom'</code>.</dd>
<dt><code>$EXECINLINE</code></dt><dd> Nur wenn diese Variable auf einen Wert ungleich 0 gesetzt ist, werden die Inline-Befehle der Einheiten ausgeführt.</dd>
<dt><code>$MINPASSES</code></dt><dd> Der mit der Option <code>'-mi'</code> übergebene Wert für die minimale Anzahl von Passes.</dd>
<dt><code>$PASSNUM</code></dt><dd> Die Nummer des aktuellen Passes, wird sie von Hand in <code>OnExit</code> um eins inkrementiert, können zusätzliche Passes über den Wert von <code>$MINPASSES</code> hinaus erzwungen werden.</dd>
</dl>

## Konstanten 

<dl>
<dt><code>BUILDNUMBER</code></dt><dd> Die Build-Nummer der verwendeten Vorlage-Version als Integer, also z.B. 512 für die Release 1.6, oder der String 'BUILDNUMBER' für Versionen vor 1.6rc7 bzw. kleiner Build 509.</dd>
<dt><code>GAME</code></dt><dd> Der Name des aktuellen Spiels (aus dem CR).</dd>
<dt><code>TOOLVERSION</code></dt><dd> Die Version von Vorlage als String, also z.B. <code>'1.6'</code> oder (vor V1.6rc7) der String <code>'TOOLVERSION'</code>.</dd>
</dl>

## Referenzen 

-