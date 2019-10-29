# Vorlage Aufruf 

## Syntax 

```

vorlage [Optionen] [CR-Datei1] [CR-Datei2] [...] [CR-DateiXY]
```

Für nicht so konsolenerfahrene:

<code>Optionen</code>, <code>CR-Datei1</code> usw. sind sogenannte <em>Parameter</em>, sprich zusätzliche Informationen die man dem Programm mitteilen will, das man gerade aufruft. Das Programm in diesem Fall ist <code>vorlage</code>.
Die Schreibweise in eckigen Klammern bedeutet dass der Parameter <em>optional</em> ist, also dass er angegeben werden **kann** aber nicht **muss**. In diesem Fall könnte ich also Vorlage starten ohne irgendwelche <em>Parameter</em> angeben zu müssen.
## Beschreibung 

Vorlage ist für die Benutzung von einer Konsole (Kommandozeile oder Eingabeaufforderung, unter Win32 fälschlicherweise auch oft "DOS-Fenster" genannt) aus gedacht. Es gibt aber alternative Benutzungsmöglichkeiten, auf die weiter unten noch eingegangen wird.

Die CR-Dateien (Computer-Report-Dateien) können in nahezu beliebiger Reihenfolge angegeben werden, da Vorlage sie intern eh nach Bedarf sortiert und verwendet. Einzige Einschränkung ist: Wenn der erste CR keinen gültigen VERSION-Kopf mit einer Angabe des Spiel-Namens (z.B. "Eressea";Spiel) enthält, muß das Spiel mit der Option <code>'-cfg'</code> festgelegt werden.

## Optionen 


<dl>
<dt><code>-b</code></dt><dd> Gibt alle Beschreibungen (Einheit/Region/Gebäude/Schiff) aus.</dd>
<dt><code>-cfg spiel</code></dt><dd> Vorlage besorgt sich Konfigurationsinformationen in Abhängigkeit vom Spiel aus dem der Computer-Report stammt. Dies ist im Report bei neueren Versionen eingetragen. Hat der erste Report aus irgendeinem Grund keine solchen Infos, so kann der Spielname (und damit der Basisname der Konfiguration) mit dieser Option gesetzt werden. Unter Windows wird der Name der Konfigurationsdatei aus dem Spielnamen und der Endung <code>'.cfg'</code> erzeugt, unter Linux aus <code>'.'</code>, dem kleingeschriebenenen Spielnamen sowie <code>'rc'</code>. Die Option <code>'-cfg Eressea'</code> erwartet unter Windows eine Konfigurationsdatei namens <code>'eressea.cfg'</code> und unter Linux eine Datei <code>'.eressearc'</code>.</dd>
<dt><code>--cfgpath</code></dt><dd> Überschreibt den Pfad, unter dem nach Konfigurationsdateien gesucht wird. Dieser ist standardmäßig unter Windows der Pfad von <code>vorlage.exe<code> und unter den anderen Systemen <code>$HOME</code>.</dd>
<dt><code>-cr</code></dt><dd> Auswertung der Metabefehle und Ausgabe eines neuen Computer-Reports, der die erzeugten Befehle enthält. Dies ist vor allem für Anwender anderer Tools gedacht, die gerne auch die Metabefehlsfunktionalität von Vorlage nutzen würden.</dd>
<dt><code>-cl e</code></dt><dd> Vorlage gibt durch diese Option eine Warnung aus, wenn ein Behälter mehr als <code>e</code> Elemente enthält.
</dd>
<dt><code>-e file</code></dt><dd> Fehlermeldungen und (falls sonst keine Parameter angegeben werden) Optionserklärung von Vorlage in eine Datei ausgeben lassen.</dd>
<dt><code>-d</code></dt><dd> Schaltet die [#table](CmdTable.html) und [#debug](CmdDebug.html) Ausgaben ein, sonst werden sie unterdrückt.</dd>
<dt><code>-do file</code></dt><dd> Eingebaute Optionserklärung von Vorlage in eine Datei ausgeben lassen.</dd>
<dt><code>-e file</code></dt><dd> Lenkt die Fehlermeldungen in eine Datei um.</dd>
<dt><code>-et</code></dt><dd> Vorlage springt beim Auftreten von Fehlern in den Skriptdebugger.</dd>
<dt><code>-f</code></dt><dd> Dieser Schalter bewirkt, dass Vorlage eine bereits existierende Zugvorlage bzw. einen bestehenden Computerreport mit dem durch <code>-o</code> bzw. <code>-ox</code> festgelegten Namen überschreiben wird. Ohne diese Option würde Vorlage statt dessen mit einer Fehlermeldung abbrechen.</dd>
<dt><code>-fd</code></dt><dd> Fordert das Deklarieren von Variablen vor deren erstem Gebrauch, ansonsten gibt es eine Fehlermeldung.</dd>
<dt><code>-fr</code></dt><dd> Erzwingt das Generieren der Nachrichtentexte durch Vorlage, anstatt die <code>rendered</code>-Tags des CRs zu verwenden.</dd>
<dt><code>--fullcom</code></dt><dd> Übernehmen aller persistenten Kommentare in <code>UNIT.OUTPUT<code> vor Ausführung der Skripte, um auch diese aus Skripten heraus ändern zu können.</dd>
<dt><code>--fullregs</code></dt><dd> Es wird nicht nur für Regionen mit eigenen Einheiten, sondern für alle Regionen des Basis-Reports, sowie alle Regionen aus anderen Reports die das Attribut <code>visibility<code> enthalten, <code>[OnRegion](OnRegion.html)</code> aufgerufen.</dd>
<dt><code>-g</code></dt><dd> Bewirkt, dass die Einheitenkommentare um eine Gegenstandsliste erweitert werden, es wird also ausgegeben, was die Einheit alles mit sich führt.</dd>
<dt><code>-gr namensteil</code></dt><dd> Mit dieser Option kann man erreichen, dass nur für Einheiten einer bestimmten Gruppe eine Zugvorlage erstellt wird. Es werden die anderen Einheiten der Partei als verbündete Einheiten angezeigt, falls man fremde Einheiten anzeigen lässt. Allerdings werden alle Berechnungen die die Region betreffen weiterhin auf Basis der Partei ausgeführt, d.h. Einnahmen, Ausgaben, Personenzahlen oder Materialpool sind weiter die der ganzen Partei. Dieses Feature funktioniert nicht für die CR-Ausgabe.
</dd>
<dt><code>-hb</code></dt><dd> Diese Option bewirkt zu Beginn der Zugvorlage die Ausgabe des Gesamteinkommens, sowie der Gesamtausgaben der letzten Runde. Des Weiteren werden diese beiden Werte auch für jede Region berechnet und dort ausgegeben.
</dd>
<dt><code>-i file</code></dt><dd> Mit dieser Option werden Skriptdateien, die Sammlungen von Funktionen und/oder Unterprogrammen enthalten können, eingebunden und stehen den Metabefehlen zur Verfügung. Die Option kann mehrfach verwendet werden, um mehr als eine Skriptdatei einbinden zu können. Wenn folgende Skriptdateien Funktionen oder Unterprogramme definieren, die bereits von einer geladenen Datei definiert wurden, so werden die jeweils vorherigen von den neuen verdeckt, also nur die jeweils letzten verwendet.
</dd>
<dt><code>-k</code></dt><dd> Die Angabe dieser Option bewirkt die Ausgabe einer Umgebungskarte und von Regionsinfos zu Beginn jedes Regionsbereiches, und es wird etwa folgendes erzeugt:
</dd>
</dl>
<pre>
 ;  H S  |Bauern:   453|Silber: 17278|Unterhalt:  810|
 ; S B . |Rekruten:  22|Eisen:    513|Gewinn:    1812|
 ;  E .  |Pferde:    13|Laen:       0|Baeume:       0|
</pre>
<dl>
<dt><code>-kk</code></dt><dd> Erzeugt eine Karte zu Beginn der Vorlage, die alle Regionen des Basis-Reports enthält und bei der die Lücken durch evtl. vorhandene Infos aus anderen CRs ergänzt wurden.
</dd>
<dt><code>--kkall</code></dt><dd> Karte aller Regionen aller Reports in den Beginn der Zugvorlage einfügen.
</dd>
<dt><code>-kl</code></dt><dd> Diese Option hat die Funktion von <code>-k</code>, aber zusätzlich werden auch noch die Preise für Luxusgüter ausgegeben.
</dd>
<dt><code>-l</code></dt><dd> Bei Benutzung dieser Option wird erreicht, dass die Einheitenkommentare um eine Gewichtsübersicht erweitert werden. Hierbei wird das Gesamtgewicht der Einheit, wenn möglich die freie Kapazität und die theoretisch mögliche Kapazität (ohne Kutscher/Reiter) beim Reiten, sowie die freie und die theoretisch mögliche Kapazität beim Gehen angezeigt.
</dd>
<dt><code>-m</code></dt><dd> Diese Option bewirkt die Ausgabe des Materialpools der eigenen Partei in einer Region. Die Informationen werden hinter dem regulären Regionsinfo-Bereich ausgegeben. In Verbindung mit <code>-up</code> wird auch bei den Parteizusammenfassungen am Regionsende der Materialpool der Parteien ausgegeben.
</dd>
<dt><code>-map file</code></dt><dd> Die Option erzeugt eine Karte mit dem gesammelten geographischen Wissen der CRs die angegeben wurden. Es werden von den Regionen nur Terrain, Name sowie evtl. Insel ausgegeben.
</dd>
<dt><code>--mapr file</code></dt><dd> Die Option gibt wie <code>'-map'</code> ein Karten-CR aus, in diesem werden aber auch die Runden-Infos eingetragen.
</dd>
<dt><code>-mi n</code></dt><dd> Bewirkt die Aktivierung der Multi-Pass-Unterstützung von Vorlage, d.h. die Auswertung der Einheiten sowie der Rückruf-Prozeduren erfolgt <code>n</code> -fach. Außerdem wird die vordefinierte Variable <code>$MINPASSES</code> mit dem übergebenen Wert <code>n</code> belegt.
</dd>
<dt><code>-more</code></dt><dd> Die Option aktiviert das Verhalten, nach jeder durch Bildschirmausgaben gefüllten Bildschirmseite anzuhalten und auf die Eingabetaste zu warten (ab Build 440).
</dd>
<dt><code>-mr xo yo</code></dt><dd> Sorgt dafür, dass in allen folgenden Regionen <code>xo</code> und <code>yo</code> zu den Koordinaten addiert wird. Dies ist die einzige Option die auch zwischen den CRs übergeben werden darf.
</dd>
<dt><code>-n</code></dt><dd> Mit dieser Option werden Nachrichten aus dem Computer-Report, die eine Region betreffen, dieser zugeordnet und mit den Regionsinfos ausgegeben. Nachrichten, die Einheiten betreffen, diesen (auch mehreren) zugeordnet und dort ausgegeben.
</dd>
<dt><code>--no-battle-messages</code></dt><dd>Blendet Detail-Messages zu Kämpfen aus, die ab v1.7.3 mit <code>-n</code> in der Zugvorlage erscheinen. [<i>ab v1.7.3</i>]
</dd>
<dt><code>-nrzv</code></dt><dd> Erzeugt eine Zugvorlage, die sich möglichst nah an der originalen im NR orientiert.
</dd>
<dt><code>-nv</code></dt><dd> Die Option unterdrückt die Ausgabe der Zugvorlage komplett.
</dd>
<dt><code>-o file</code></dt><dd> Diese Option legt fest, dass die Ausgabe (Zugvorlage oder Computer-Report) in die hier (bei Bedarf mit Pfad) angegebene Datei ausgegeben wird. Existiert diese schon, so wird sie nur überschrieben, wenn <code>-f</code> verwendet wird, sonst abgebrochen. Im Dateinamen für die Option <code>-o</code> können nun generisch Daten des Reports eingefügt werden, indem man <code>@p</code> für die dezimale Parteinummer, <code>@P</code> für die Parteinummer im derzeit gültigen Format, <code>@r</code> für die Runde, <code>@j</code> für das Jahr, <code>@m</code> für den Monat (dezimal) und <code>@w</code> für die Woche einfügt; so ergibt z.B. <code>'-o @p2@j@m@w.er'</code> einen Namen wie ich ihn benutze (4920221.er für Partei 49 (1d), zweites Zeitalter, zweites Jahr, zweiter Monat und erste Woche); Bei alter Zeitrechnung ist der Monat, wie das Jahr auch, mit evtl. führender Null zweistellig.
</dd>
<dt><code>-ox ext</code></dt><dd> Ähnlich wie <code>-o</code> sorgt diese Option für die Ausgabe in eine Datei. Dabei wird als Dateiname der Name und Pfad des Basis-Computer-Reportes verwendet, die Endung hingegen durch ext ersetzt. Existiert diese schon, so wird sie nur überschrieben, wenn <code>-f</code> verwendet wird, sonst abgebrochen.<br /> :information_source: **<em>Achtung:</em>** <em>Zusammen mit Option <code>-cr</code> und dem Parameter <code>cr</code> für die Option <code>-ox</code> hat dies ein Überschreiben des Ausgangs-Reportes zur Folge, wenn Überschreiben erlaubt ist. Daher ist bei Benutzung von <code>-ox</code> zusammen mit <code>-cr</code> Vorsicht geboten!</em>
</dd>
<dt><code>--output-encoding e</code></dt><dd> Legt den Zeichensatz für Ausgaben fest, erlaubt sind <code>iso-8859-1</code>, <code>macroman</code> sowie <code>cp437</code> und <code>cp850</code> sowie ab Version v1.7.3 <code>utf-8</code>. Der Default ist <code>iso-8859-1</code>.
</dd>
<dt><code>-p n</code></dt><dd> Diese Option legt fest, für welchen Spieler die Vorlage erstellt wird, wenn Computer-Reports von verschiedenen Spielern übergeben werden. Wird sie nicht verwendet, erstellt Vorlage für jeden Spieler, von dem ein Report aus der aktuellen Runde übergeben wurde, auch eine Zugvorlage. Dies macht nur Sinn, wenn die Option <code>-ox</code> verwendet wird, da sonst alle Zugvorlagen in eine Datei geleitet werden und von Hand zerlegt werden müssten.
</dd>
<dt><code>-pb</code></dt><dd> Hiermit wird erreicht, dass zu jeder Einheit evtl. vorhandene BESCHREIBE-PRIVAT-Texte mit als Kommentar eingebaut werden.
</dd>
<dt><code>--pedantic</code></dt><dd> Mittels der Option werden Zugriffe auf Objekte oder Attribute, die weder intern, noch im CFG-File (unter <code>'[CRTags]'</code> oder <code>'[CRHierarchy]'</code>) codiert sind, mit einer Fehlermeldung quittiert um z.B. Tippfehler leichter zu finden.
</dd>
<dt><code>-pi</code></dt><dd> Dadurch wird die Ausgabe von 'Progress-Informations', also Fortschritts-Informationen aktiviert. Sie kosten etwas zusätzliche Zeit, aber helfen u.a. bei der Suche nach Endlosschleifen.
</dd>
<dt><code>-pm</code></dt><dd> Diese Option bewirkt, dass Vorlage in BESCHREIBE-PRIVAT-Texten nach Metabefehlen sucht und sie ausführt. Diese Option dient dazu, Metabefehle in Spielen zu ermöglichen, in denen keine persistenten Kommentare (<code>'//'</code>) vorhanden sind, also vor allem für Empiria.
</dd>
<dt><code>-pw p</code></dt><dd> Fügt das Passwort <code>p</code> in die Zugvorlage ein.
</dd>
<dt><code>-q</code></dt><dd> Die Angabe dieser Option bewirkt, dass die Arbeitsmeldungen und Zeitmessungen von Vorlage unterbleiben.
</dd>
<dt><code>-rc</code></dt><dd> Unterdrückt das Löschen von im CR vorhandenen Befehlen bei der Metabefehlsauswertung.
</dd>
<dt><code>--rseed</code></dt><dd> Ermöglicht die Übergabe eines festen Startwertes für den Zufallsgenerator, um Probleme zu debuggen, der jeweils bei einem Lauf verwendete wird ausgegeben, wenn die erste Zufallszahl erzeugt wird.
</dd>
<dt><code>-si</code></dt><dd> Mit diesem Schalter bewirkt man, dass Vorlage die Regionen so sortiert, dass Regionen die gemeinsam auf einer Insel liegen, oder die (bei Verwendung von Insel-Attribut-Karten) Regionen, die in einer gleich benannten Region liegen, in der Zugvorlage auch zusammen erscheinen.
</dd>
<dt><code>-sb</code></dt><dd> Wird diese Option aktiviert, so sortiert Vorlage die Einheiten nach Bauwerken/Schiffen und gibt zudem für jedes Bauwerk/Schiff einen Info-Kommentar aus.
</dd>
<dt><code>-sk</code></dt><dd> Durch diese Option wird dafür gesorgt, dass der Kommandoinhaber eines Gebäudes oder Schiffes unabhängig von anderen Sortierungen zu Beginn steht.
</dd>
<dt><code>-st</code></dt><dd> Diese Option bewirkt, dass Einheiten einer Region nach Talenten sortiert werden. Wird es zusammen mit <code>-sb</code> verwendet, so werden die Einheiten innerhalb eines gemeinsamen Aufenthaltsortes (Burg, Schiff, etc.) nach Talenten sortiert.
</dd>
<dt><code>--strip-duplicate-descr</code></dt><dd> Mehrzeilige Einheitenbeschreibungen die in der gleichen Region doppelt oder mehrfach vorkommen, nach dem ersten Auftreten auf eine Zeile kürzen.
</dd>
<dt><code>-t</code></dt><dd> Um die Talentwerte der Einheiten in der Zugvorlage sehen zu können, muss diese Option verwendet werden.
</dd>
<dt><code>-td</code></dt><dd> Diese Option bewirkt (wie <code>-t</code>) die Anzeige der Talentwerte, aber zusätzlich werden, falls auch ein Report der Vorrunde übergeben wurde, auch die Änderungen angezeigt. Dies ist vor allem für Spiele mit sich vermehrenden Rassen interessant.
</dd>
<dt><code>-u</code></dt><dd> Durch Angabe dieser Option gibt Vorlage auch die fremden Einheiten in einer Region in einem dem Normal-Report nachempfundenen Kommentar aus.
</dd>
<dt><code>-un</code></dt><dd> Diese Option bewirkt, dass nicht alle fremden Einheiten, sondern nur neue Einheiten oder Einheiten mit neuem Besitzer in der Region angezeigt werden.
</dd>
<dt><code>-up</code></dt><dd> Mit dieser Option kann man am Ende des Regionsabschnittes eine Zusammenfassung der Informationen über fremde Parteien in einer Region bekommen. Es werden Parteiname, Anzahl der Personen sowie in Kombination mit <code>-m</code> auch der Materialpool der jeweiligen Partei in der Region ausgegeben.
</dd>
<dt><code>-uq</code></dt><dd> Dieser Schalter unterdrückt alle Daten außer den Regionskommentaren und ist für Regionsreports sinnvoll.
</dd>
<dt><code>-us</code></dt><dd> Normalerweise werden die fremden Einheiten bei Verwendung von <code>-u</code> nach den eigenen Einheiten ausgegeben. Durch diese Option zusammen mit <code>-sb</code> werden sie hingegen wie die eigenen Einheiten in die Bauwerke/Schiffe mit einsortiert und man erkennt so ihren tatsächlichen Aufenthaltsort, ohne erst nochmal einen Blick in den Normalreport werfen zu müssen.
</dd>
<dt><code>-uv</code></dt><dd> Dies ist eine Alternative zu <code>-u</code> die bewirkt, dass die Gegenstände und Beschreibungstexte der fremden Einheiten ebenfalls angezeigt werden.
</dd>
<dt><code>-v</code></dt><dd> Vorlage gibt eine Versionsinfo aus und beendet sich.
</dd>
<dt><code>--version2</code></dt><dd> Für Konstrukte die ab Version 2 nicht mehr unterstützt werden wird eine Warnung erzeugt.
</dd>
<dt><code>-w len</code></dt><dd> Hiermit wird Vorlage angewiesen, beim Erzeugen der Zugvorlage die Info-Zeilen auf <code>len</code> Zeichen Länge zu begrenzen und im Zweifelsfall umzubrechen. Die angegebene Länge darf 40 nicht unterschreiten. Der Default ist 100.
</dd>
<dt><code>-wc len</code></dt><dd> Ähnlich der Option <code>-w l</code>, aber wirkt nur auf Eressea-Befehlszeilen, nicht auf Kommentare. Die angegebene Länge darf 40 nicht unterschreiten, der Default ist der Wert der mit <code>-w l</code> gesetzt wurde. [<i>ab v1.7.3</i>]
</dd>
<dt><code>-wait</code></dt><dd> Vorlage wartet bei Angabe dieser Option am Ende der Ausführung auf einen Druck auf die Eingabetaste. Dies ist vor allem interessant für fernbediente Aufrufe (z.B. aus WinVorlage), um dort Gelegenheit zu erhalten, die Ausgaben von Vorlage zu lesen.
</dd>
<dt><code>-wall</code></dt><dd> Alle Warnungen werden unterdrückt.
</dd>
<dt><code>-wfirst</code></dt><dd> Fehlermeldungen nur einmal pro auftretender Stelle ausgeben.
</dd>
<dt><code>-ws</code></dt><dd> Warnungen über unbekannte Feldkennungen im CR unterdrücken, sie können für die meisten Blöcke, auch wenn Vorlage sie nicht kennt, über die Attribute abgefragt werden.
</dd>
<dt><code>-xn file</code></dt><dd> Mittels der Option können xNamer-Regel-Dateien importiert werden.
</dd>
</dl>

Will man sehr viele Optionen verwenden, so empfiehlt sich die Verwendung eines Options-Files in dem man einfach die Optionen wie bei einem Aufruf durch Leerzeichen getrennt einträgt. Man darf auch mehrere Zeilen verwenden. Das File bindet man dann mittels <code>'@optionsfile.txt'</code> ein, und Vorlage behandelt die Parameter so als ob sie in der Kommandozeile stünden. Damit kann man dann auch u.U. bestehende Betriebssystemgrenzen bei der Länge eines Aufrufes umgehen.

## Beispiel 

Hier nun ein Beispielaufruf unter Windows. Unter Linux sind Aufruf und Ausgaben identisch, einzig die Pfadtrenner sind '/' statt '\' und das Prompt (die Eingabeaufforderung) sieht anders aus.

```

C:\Eressea>vorlage -kl -sb -t -uv -up -o Vorlage.txt r187\0815.cr r188\0815.cr
lese r187\0815.cr ... done. (1.35 sek.)
lese r188\0815.cr ... done. (1.43 sek.)
erstelle Regions- und Einheitendatenbank ... done. (1.05 sek.)
erstelle Zugvorlage ... done. (1.23 sek.)
Zeit ueber alles: 5.87 sek.
C:\Eressea>_
```

## Referenzen 

-