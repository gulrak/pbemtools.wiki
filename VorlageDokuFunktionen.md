# Funktionen 

Funktionen sind im Vorlage-Kontext normalerweise Unterprogramme die einen Wert
zurückliefern. Es gibt jedoch eine Reihe von Funktionen die Teil des Sprachumfangs
von Vorlage sind. Diese realisieren vor allem Funktionalitäten die in der
Metasprache nur schlecht, sehr inperformant oder überhaupt nicht implementiert werden
können, sei es aus Performance-Gründen, oder weil man nicht auf notwendige Funktionen
des Betriebssystems zugreifen kann.

Wie die Metabefehle, so kann man auch die Funktionen in Gruppen einteilen:

## Numerische Funktionen 

Diese Funktionen dienen dazu, zwischen Zahlenformaten zu konvertieren oder
Operationen auf numerische Werte durchzuführen:

[[abs()|VorlageDokuFcnAbs]], [[and()|VorlageDokuFcnAnd]], [[ceil()|VorlageDokuFcnCeil]], [[exp()|VorlageDokuFcnExp]], [[float()|VorlageDokuFcnFloat]], [[floor()|VorlageDokuFcnFloor]],
[[int()|VorlageDokuFcnInt]], [[log()|VorlageDokuFcnLog]], [[log10()|VorlageDokuFcnLog10]], [[not()|VorlageDokuFcnNot]], [[or()|VorlageDokuFcnOr]], [[random()|VorlageDokuFcnRandom]], [[sign()|VorlageDokuFcnSign]], [[xor()|VorlageDokuFcnXor]]

## String-Funktionen 

String-Funktionen dienen dazu, Zeichenketten zu bearbeiten, zu konvertieren
oder auch zu vergleichen. Einige von ihnen unterstützen [[reguläre Ausdrücke|VorlageDokuRegulaereAusdruecke]]:

[[after()|VorlageDokuFcnAfter]], [[antoi()|VorlageDokuFcnAntoi]], [[before()|VorlageDokuFcnBefore]], [[change()|VorlageDokuFcnChange]],
[[crop()|VorlageDokuFcnCrop]], [[equals()|VorlageDokuFcnEquals]], [[flatten()|VorlageDokuFcnFlatten]],
[[itoan()|VorlageDokuFcnItoan]], [[length()|VorlageDokuFcnLength]], [[match()|VorlageDokuFcnMatch]], [[substr()|VorlageDokuFcnSubstr]],
[[tolower()|VorlageDokuFcnTolower]], [[toupper()|VorlageDokuFcnToupper]], [[xname()|VorlageDokuFcnXname]]

## Dateibehandlung 

Diese Funktionen ermöglichen es, auf Dateien zuzugreifen oder welche zu
erstellen. Es handelt sich dabei im Prinzip um Textdateien:

[[close()|VorlageDokuFcnClose]], [[open()|VorlageDokuFcnOpen]], [[read()|VorlageDokuFcnRead]], [[readline()|VorlageDokuFcnReadline]],
[[status()|VorlageDokuFcnStatus]], [[statustext()|VorlageDokuFcnStatustext]], [[system()|VorlageDokuFcnSystem]],
[[write()|VorlageDokuFcnWrite]], [[writeline()|VorlageDokuFcnWriteline]]

## Sonstige Funktionen 

Hier sind Funktionenm, die nicht so recht in eine der anderen Kategorien passen:

[[isnothing()|VorlageDokuFcnIsnothing]], [[time()|VorlageDokuFcnTime]], [[typeof()|VorlageDokuFcnTypeof]]