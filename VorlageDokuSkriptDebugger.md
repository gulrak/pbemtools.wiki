# Der Skriptdebugger 

Um Fehler in komplexen Skripten zu finden hat Vorlage einen Debugger, mit dem man den Ablauf von Skripten überwachen und verfolgen kann.

## Aktivierung 

Der Debugger wird mittels `'[[#trace|VorlageDokuCmdTrace]] 2'` aktiviert. Es erfolgt eine Ausgabe der als nächstes auszuführenden Befehlszeile, sowie der lokalen Variablen nebst Inhalt.

Man kann den Debugger aber auch aus dem Lauf heraus aktivieren indem man CTRL+BRK beziehungsweise auf deutschen Tastaturen STRG+UNTBR drückt. (Diese Funktion ist zur zeit nur unter Win32 realisiert.)

## Kommandos 

Der Debugger versteht folgende Kommandos:

<dl>
<dt><code>b [&lt;exp&gt;]</code></dt><dd> Abbruchbedingungen anzeigen(ohne Angabe von <code>exp</code>), oder setzen  </dd>
<dt><code>bd &lt;n&gt;</code></dt><dd> Abbruchbedingung <code>n</code> löschen  </dd>
<dt><code>e &lt;exp&gt;</code></dt><dd> Ausdruck <code>exp</code> auswerten und Ergebnis anzeigen  </dd>
<dt><code>g</code></dt><dd> Globale Variablen ausgeben  </dd>
<dt><code>l</code></dt><dd> Ohne Trace bis zum Verlassen des Kontextes fortfahren  </dd>
<dt><code>n &lt;n&gt;</code></dt><dd> Einen (bzw. <code>n</code>) Schritt(e) ausführen, Aufrufe überspringen  </dd>
<dt><code>q</code></dt><dd> Debugger beenden und ohne Trace fortfahren  </dd>
<dt><code>q!</code></dt><dd> Debugger beenden und weitere [[#trace|VorlageDokuCmdTrace]] ignorieren  </dd>
<dt><code>r</code></dt><dd> Ausfuehrung mit Trace fortsetzen  </dd>
<dt><code>s [&lt;n&gt;]</code></dt><dd> Einen (bzw. <code>n</code>) Schritt(e) in der Ausfuehrung fortsetzen  </dd>
<dt><code>v</code></dt><dd> Ausgeben des lokalen Kontextes  </dd>
<dt><code>w</code></dt><dd> Ausgeben des Aufruf-Verlaufs (call-stack)  </dd>
</dl>

## Referenzen 

[[#trace|VorlageDokuCmdTrace]]