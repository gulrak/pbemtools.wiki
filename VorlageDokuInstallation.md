# Installation 

## Allgemeines 

Vorlage ist zur Zeit für drei Betriebssystem-Zweige erhältlich: Für 32-Bit-Windows (Win95/98/NT/2k/XP), für x86-Linux sowie für Mac OS X (PowerPC). Der Source steht nicht zur freien Verfügung, daher gibt es auch für Linux nur eine Binär-Distribution.

## Vorlage unter Windows 

Die Windows Zip-Datei, die mit jedem gebräuchlichen UNZIP-Tool zu entpacken ist, enthält folgende Dateien:

<dl>
<dt><code>vorlage.exe</code></dt><dd> Dies ist das eigentliche Programm. Es wird aufgerufen, wann immer man eine neue Zugvorlage erstellen will.</dd>
<dt><code>vorlage.cfg</code></dt><dd> Die Datei ist eine Konfigurationsdatei, in der relevante Spielwerte Empirias in lesbarer Form eingetragen sind, welche immer dann verwendet werden, wenn kein Spielname erkannt oder festgelegt wurde. An dieser Datei sollte man nichts verändern, solange man nicht weiß, welche Konsequenzen das hat.</dd>
<dt><code>eressea.cfg</code></dt><dd> Dies ist die Eressea-spezifische Version von <code>vorlage.cfg</code> </dd>
<dt><code>verdanon.cfg</code></dt><dd> Die Verdanon-spezifische Version von <code>vorlage.cfg</code> </dd>
<dt><code>vinyambari.cfg</code></dt><dd> Die Vinyambar I-spezifische Version von <code>vorlage.cfg</code> </dd>
<dt><code>vinyambarii.cfg</code></dt><dd> Die Vinyambar II-spezifische Version von <code>vorlage.cfg</code> </dd>
<dt><code>gav62mod.cfg</code></dt><dd> Die Sitanleta-spezifische Version von <code>vorlage.cfg</code> </dd>
<dt><code>standard.vms</code></dt><dd> Diese Datei beinhaltet Konstanten, Standard-Prozeduren und Funktionen, die unter Verwendung der Metabefehlssprache geschrieben wurden. Diese Datei wird erst dann interessant werden, wenn man sich mit der Funktionsweise des Vorlagengenerators vertraut gemacht hat.</dd>
<dt><code>history.txt</code></dt><dd> Diese Datei enthält eine kurze Übersicht aller Änderungen in den Versionen und kann manchmal als wertvolle Informationsquelle dienen, wenn man eine Option oder einen Befehl nicht in der Doku findet.</dd>
</dl>

Die Dokumentation ist nicht mehr Bestandteil der Auslieferung. Die aktuellste Version kann jederzeit online unter [https://github.com/gulrak/pbemtools/wiki](https://github.com/gulrak/pbemtools/wiki) eingesehen werden, der ursprünglich letzte Stand vor der Wiederaufnahme des Projektes ist unter [https://www.gulrak.net/vorlage/doku](https://www.gulrak.net/vorlage/doku) archiviert oder als Offline-Version zu beziehen.

## Vorlage unter Linux und Mac OS X 

Unter Linux wurde das ganze als tar-gzip gepackt, und kann mit jeder gebraeuchlichen Linux-Installation entpackt werden (z.B. mit `tar xfvz vorl16linux.tar.gz` für die zu dieser Doku passende Version), wobei folgende Dateien entstehen:

<dl>
<dt><code>vorlage</code></dt><dd> Dies ist das eigentliche Programm. Es wird aufgerufen wann immer man eine neue Zugvorlage erstellen will.</dd>
<dt><code>.vorlagerc</code></dt><dd> Die Datei ist eine Konfigurationsdatei, in der relevante Spielwerte Empirias in lesbarer Form eingetragen sind, welche immer dann verwendet werden, wenn kein Spielname erkannt oder festgelegt wurde. Die Datei sollte, wie die anderen Dateien mit dem Muster '.&lt;spielname&gt;rc', in das <tt>$HOME</tt>-Verzeichnis gelegt werden. An dieser Datei sollte man nichts verändern, solange man nicht weiss welche Konsequenzen das hat.</dd>
<dt><code>.eressearc</code></dt><dd> Dies ist die Eressea-spezifische Version von <code>.vorlagerc</code>, auch diese Datei gehört in das <tt>$HOME</tt>-Verzeichnis.</dd>
<dt><code>.verdanonrc</code></dt><dd> Die Verdanon-spezifische Version von <code>.vorlagerc</code>, die ebenfalls nach <code>$HOME</code> gehört.</dd>
<dt><code>.vinyambarirc</code></dt><dd> Die Vinyambar I-spezifische Version von <code>.vorlagerc</code>, die ebenfalls nach <code>$HOME</code> gehört.</dd>
<dt><code>.vinyambariirc</code></dt><dd> Die Vinyambar II-spezifische Version von <code>.vorlagerc</code>, die ebenfalls nach <code>$HOME</code> gehört.</dd>
<dt><code>.gav62modrc</code></dt><dd> Die Sitanleta-spezifische Version von <code>.vorlagerc</code>, die ebenfalls nach <code>$HOME</code> gehört.</dd>
<dt><code>standard.vms</code></dt><dd> Diese Datei beinhaltet Konstanten, Standard-Prozeduren und Funktionen, die unter Verwendung der Metabefehlssprache geschrieben wurden. Diese Datei wird erst dann interessant werden, wenn man sich mit der Funktionsweise des Vorlagengenerators vertraut gemacht hat.</dd>
<dt><code>history.txt</code></dt><dd> Diese Datei enthält eine kurze Übersicht aller Änderungen in den Versionen und kann manchmal als wertvolle Informationsquelle dienen, wenn man eine Option oder einen Befehl nicht in der Doku findet.</dd>
</dl>

Die Dokumentation ist nicht mehr Bestandteil der Auslieferung. Die aktuellste Version kann jederzeit online unter [https://github.com/gulrak/pbemtools/wiki](https://github.com/gulrak/pbemtools/wiki) eingesehen werden, der ursprünglich letzte Stand vor der Wiederaufnahme des Projektes ist unter [https://www.gulrak.net/vorlage/doku](https://www.gulrak.net/vorlage/doku) archiviert oder als Offline-Version zu beziehen.
