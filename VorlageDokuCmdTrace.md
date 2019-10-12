# #trace 

Unterstützung zur Fehlersuche in Unterprogrammen und Funktionen aktivieren

## Syntax 

```
#trace <Modus>
```

## Beschreibung 

Dieser Befehl dient zur Fehlersuche in Unterprogrammen und Funktionen. Er wird einfach vor den verdächtigen Bereich (im Zweifel an den Anfang) des Unterprogrammes bzw. der Funktion gesetzt und aktiviert, je nach Parameter, einen Trace-Modus.

## Parameter 

Der Parameter `Modus` legt den Ablaufverfolgungsmodus fest. Es gelten folgende Werte:

<dl>
<dt><code>1</code></dt><dd> Es wird eine Ablaufverfolgung aktiviert, d.h. mit jedem Metabefehl der ausgeführt wird, wird die Zeile mit dem nächsten Befehl, sowie der Inhalt der lokalen Variablen ausgegeben. Der Programmablauf wird dabei nicht angehalten.  </dd>
<dt><code>0</code></dt><dd> Hiermit kann die Ablaufverfolgung (z.B. am Ende eines Unterprogrammes) abgeschaltet werden. Alternativ kann auch der Befehl [[#notrace|VorlageDokuCmdNotrace]] verwendet werden. Der Ablauf wird dann wieder "leise" fortgesetzt.  </dd>
<dt><code>2</code></dt><dd> Damit wird in den [[SkriptDebugger|VorlageDokuSkriptDebugger]] gesprungen. Es wird, wie bei der Ablaufverfolgung, die Zeile mit dem nächsten Befehl, sowie der Inhalt der lokalen Variablen ausgegeben. Anschließend springt Vorlage in den Debugger und ein Prompt <code>'&gt;'</code> fordert zur Eingabe von Debugger-Befehlen auf. Durch Eingabe von <code>'q'</code> wird mit der Ausführung normal fortgefahren.  </dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

[[#proc|VorlageDokuCmdProc]], [[#func|VorlageDokuCmdFunc]], [[SkriptDebugger|VorlageDokuSkriptDebugger]]