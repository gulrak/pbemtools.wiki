# Konfiguration 

## Allgemeines 

Vorlage verwendet zum Ablegen von Konfigurationsdaten eine Textdatei in der die Daten in Kapiteln gegliedert abgelegt sind. Der Aufbau dieser Dateien ist Zeilenorientiert, d.h. eine Zeile kann nicht umgebrochen werden.

Zeilen die mit einem Semikolon beginnen sind Kommentarzeilen und werden ebenso wie Leerzeilen ignoriert und können zur Strukturierung und Dokumentation der Konfigurationsdatei verwendet werden.

Kapitel zeichnen sich durch einen Kapitelnamen in eckigen Klammern aus. Der Name muss dabei ohne weitere Kommentare oder Leerzeichen solo in einer Zeile stehen.

Je nach Art des Kapitels können danach eine oder mehrere Zeilen mit Nutzdaten folgen.

## Kapiteltypen 

Um den Ansprüchen verschiedener Konfigurationsdaten gerecht zu werden können die Daten in den Kapiteln auf unterschiedliche Weise strukturiert werden. Dabei werden im Allgemeinen folgende Typen unterschieden:

**Zuweisungskapitel** ist ein Kapitel das zur Zeit nur für das Kapitel [Options] Verwendung findet. Hier wird dann in jeder Zeile ein Konfigurationswert gesetzt. So wird zum Beispiel mit

```

Passwort = "Foobar"
```

ein Default-Passowort für Computer-Reporte ohne Passwort festgelegt (z.B. Eressea). Folgende Einträge sind zur Zeit möglich:

<dl>
<dt><code>Passwort</code></dt><dd> Default-Passwort für Reports ohne gesetztes Passwort. (Der Wert muss in Anführungszeichen angegeben werden)</dd>
<dt><code>EBase</code></dt><dd> Zahlenbasis für Einheitennummern (wird i.d.R. automatisch ermittelt)</dd>
<dt><code>BBase</code></dt><dd> Zahlenbasis für Gebäudenummern sowie Schiffsnummern (normalerweise ebenfalls automatisch)</dd>
<dt><code>PBase</code></dt><dd> Zahlenbasis für Parteinummern (s.o.)</dd>
</dl>

**TABH** ist eine Objekt-Tabelle die auf eine horizontale Anordnung der Objekte spezialisiert ist. Jede Spalte enthält dabei ein bestimmtes Attribut und jede Zeile ein Objekt. In der Standard-Konfiguration ist [Terrains] ein Beispiel für diese Art von Tabellen. Die Namen der Attribute werden dabei nicht aus der Datei gelesen, sondern intern vergeben, bzw. beim Einlesen mittels [[#config|VorlageDokuCmdConfig]] als Parameter übergeben. Die erste Spalte dient als Index bzw. Schlüssel für die Tabelle.

**TABV** ist eine Objekt-Tabelle, bei der jede Spalte ein Objekt darstellt und die Zeilen die Attribute enthalten. Hierbei sind die Objektschlüssel die Einträge in der ersten Zeile, d.h. das erste Attribut eines Objektes ist sein Schlüssel und auch als Attribut NAME zu erreichen. Die erste Spalte enthält die Namen der Attribute, so dass hier alle Information in der Tabelle untergebracht sind.

**NESTED** ist eine Objekt-Tabelle die komplexere Objekte abbildet, indem sie eine Schachtelung in einer Ebene ermöglicht. Jede Zeile enthält ein Objekt, Spalten gibt es in dem Sinne keine. Der Aufbau einer Objektzeile ist dabei:

```

Schlüssel|  numer. Attribute  | 1. Subobjekt mit Attributen    | etc.
---------+--------------------+--------------------------------+-----
"<Key>",  [<num>, "Name", ...] ["SubObj", <num>, "Name", [...]] [...]
```
<br />

## Spielspezifische Konfiguration 

Vorlage liest bei der Ausführung spielspezifische Daten aus Konfigurationsdateien deren Name sich nach dem Spiel richtet. Der Name wird i.d.R. aus dem Computer-Report ermittelt. Die Konventionen haben sich dabei inzwischen etwas geändert:

<dl>
<tr><td  bgcolor="#E0E0E0"> &nbsp; </td><th  colspan="2" bgcolor="#E0E0FF"> **Vorlage bis V1.6rc4** </th></tr>
<tr><td  bgcolor="#E0E0E0"> &nbsp; </td><th  bgcolor="#E0E0FF"> **Win** </th><th  bgcolor="#E0E0FF"> **Unix** </th></tr>
<tr><td  bgcolor="#E0E0E0"> Eressea </td><td  bgcolor="#E0E0E0"> `eressea.cfg` </td><td  bgcolor="#E0E0E0"> `.eressearc` </td></tr>
<tr><td  bgcolor="#E0E0E0"> Sitanleta  </td><td  bgcolor="#E0E0E0"> `gav62mod.cfg` </td><td  bgcolor="#E0E0E0"> `.gav62modrc` </td></tr>
<tr><td  align="right" bgcolor="#E0E0E0"> Vinyambar&nbsp;I </td><td  bgcolor="#E0E0E0"> `vinyambar&nbsp;i.cfg` </td><td  bgcolor="#E0E0E0"> `.vinyambar&nbsp;irc` </td></tr>
<tr><td  bgcolor="#E0E0E0"> Vinyambar&nbsp;II </td><td  bgcolor="#E0E0E0"> `vinyambar&nbsp;ii.cfg` </td><td  bgcolor="#E0E0E0"> `.vinyambar&nbsp;iirc` </td></tr>
</dl>

<dl>
<tr><td  bgcolor="#E0E0E0"> &nbsp; </td><th  colspan="2" bgcolor="#E0E0FF"> **Vorlage ab V1.6rc5** </th></tr>
<tr><td  bgcolor="#E0E0E0"> &nbsp; </td><th  bgcolor="#E0E0FF"> **Win default** </th><th  bgcolor="#E0E0FF"> **Win user** </th></tr>
<tr><td  bgcolor="#E0E0E0"> Eressea </td><td  bgcolor="#E0E0E0"> `eressea.cfg` </td><td  bgcolor="#E0E0E0"> `eressea-user.cfg` </td></tr>
<tr><td  bgcolor="#E0E0E0"> Sitanleta  </td><td  bgcolor="#E0E0E0"> `gav62mod.cfg` </td><td  bgcolor="#E0E0E0"> `gav62mod-user.cfg` </td></tr>
<tr><td  align="right" bgcolor="#E0E0E0"> Vinyambar&nbsp;I </td><td  bgcolor="#E0E0E0"> `vinyambari.cfg` </td><td  bgcolor="#E0E0E0"> `vinyambari-user.cfg` </td></tr>
<tr><td  bgcolor="#E0E0E0"> Vinyambar&nbsp;II </td><td  bgcolor="#E0E0E0"> `vinyambarii.cfg` </td><td  bgcolor="#E0E0E0"> `vinyambarii-user.cfg` </td></tr>
<tr><td  bgcolor="#E0E0E0"> &nbsp; </td><th  bgcolor="#E0E0FF"> **Unix default** </th><th  bgcolor="#E0E0FF"> **Unix user** </th></tr>
<tr><td  bgcolor="#E0E0E0"> Eressea </td><td  bgcolor="#E0E0E0"> `.eressearc` </td><td  bgcolor="#E0E0E0"> `.eressea-user-rc` </td></tr>
<tr><td  bgcolor="#E0E0E0"> Sitanleta  </td><td  bgcolor="#E0E0E0"> `.gav62modarc` </td><td  bgcolor="#E0E0E0"> `.gav62mod-user-rc` </td></tr>
<tr><td  align="right" bgcolor="#E0E0E0"> Vinyambar&nbsp;I </td><td  bgcolor="#E0E0E0"> `.vinyambarirc` </td><td  bgcolor="#E0E0E0"> `.vinyambari-user-rc` </td></tr>
<tr><td  bgcolor="#E0E0E0"> Vinyambar&nbsp;II </td><td  bgcolor="#E0E0E0"> `.vinyambariirc` </td><td  bgcolor="#E0E0E0"> `.vinyambarii-user-rc` </td></tr>
</dl>

Dabei wird ab V16.rc5 immer erst geschaut, ob es das entsprechende Kapitel in der User-Datei gibt, und wenn das nicht der Fall
ist, oder es diese User-Datei nicht gibt, wird die Default-Datei verwendet. Auf diese Weise kann man dann Änderungen in der User-Datei
machen und sie werden nicht durch neue Versionen der Default-Dateien überschrieben und diese müssen nicht immer wieder
auf die eigenen Bedürfnisse angepasst werden.