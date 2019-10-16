# Häufig gestellte Fragen 

- [Warum gibst Du den Source nicht heraus? Ist Vorlage so geheim? ](#warum-gibst-du-den-source-nicht-heraus-ist-vorlage-so-geheim-)
- [Beim Einlesen von CRs kommt die Warnung "Unbekannte Feldkennung ..."](#beim-einlesen-von-crs-kommt-die-warnung-unbekannte-feldkennung-)
- [Warum zuckt nur kurz ein Fenster auf wenn ich Vorlage starte und das war's? ](#warum-zuckt-nur-kurz-ein-fenster-auf-wenn-ich-vorlage-starte-und-das-wars-)
- [Warum bekomme ich bei Befehlen mit Ausdrücken so viele Fehlermeldungen? ](#warum-bekomme-ich-bei-befehlen-mit-ausdrcken-so-viele-fehlermeldungen-)
- [Ich habe mich bei einem Objekt-Attribut vertippt. Warum bekam ich keine Fehlermeldung? ](#ich-habe-mich-bei-einem-objekt-attribut-vertippt-warum-bekam-ich-keine-fehlermeldung-)
- [Warum komme ich beim Nachrechnen für einen Wagenzug auf eine andere Kapazität als Vorlage? ](#warum-komme-ich-beim-nachrechnen-fr-einen-wagenzug-auf-eine-andere-kapazitt-als-vorlage-)
- [Warum stimmen die Werte für Eisen oder Laen nicht, wenn ich alle Resourcen meiner Regionen per Skript summiere? ](#warum-stimmen-die-werte-fr-eisen-oder-laen-nicht-wenn-ich-alle-resourcen-meiner-regionen-per-skript-summiere-)
- [Wie bekomme ich Anführungszeichen in den CR? ](#wie-bekomme-ich-anfhrungszeichen-in-den-cr-)
- [Wie kann ich Einheiten für andere Clients als bestätigt markieren? ](#wie-kann-ich-einheiten-fr-andere-clients-als-besttigt-markieren-)
- [Wie berechnet man den Abstand zwischen zwei Hex-Regionen? ](#wie-berechnet-man-den-abstand-zwischen-zwei-hex-regionen-)

----

#### Warum gibst Du den Source nicht heraus? Ist Vorlage so geheim? 

Das ist eine sehr lange Geschichte, die ich nun damit abkürzen will, das sich das ändern wird.
Ich habe mir vorgenommen das 20. Jahr dieses Projektes zum Anlass zu nehmen, es zu entstauben,
nicht veröffentlichbaren Code zu ersetzen und nach einigen Releases die hoffentlich von Spielern
als Fortschritt abgenickt werden, den Quelltext hier zu veröffentlichen. Sicher würde ich
vieles heute anders implementieren, aber trotzdem wäre es schade um die viele Arbeit. :wink:

Also, kein genaues Datum, vielleicht nicht pünktlich vor dem Jahresende, sicher nicht mehr als
ein paar Monate ab jetzt, dann ist der soweit möglich entstaubte Source hier unter 3-Clause-BSD
zu finden.

----

#### Beim Einlesen von CRs kommt die Warnung "Unbekannte Feldkennung ..."

Wenn im CR Tags erscheinen die Vorlage nicht kennt, sei es durch Änderungen am Server, oder durch
andere Tools, dann meldet Vorlage dies mit der genannten Warnung. Der Name des neuen Tags
wird dabei mit angegeben. Um Ruhe zu haben, muss man im CR schauen, zu welchem Block das Tag
gehört, die Meldung zur Unbekannten Feldkennung `"id"` zum Beispiel bezieht sich auf das neue
`id` Tag in `REGION`-Blöcken.

In der [[Konfigurationsdatei|VorlageDokuKonfiguration]] des Spiels (für Eressea `eressea.cfg` unter Windows und für andere
Betriebssysteme `.eressearc`) kann man im Kapitel `[CRTags]` das neue Tag für Vorlage eintragen.
Das Format ist dabei, das es für jeden Block-Typ in dem es neue Tags gibt eine Zeile gibt,
beginnend mit dem Namen des Blocks in Anführungszeichen, in diesem Beispiel also `"REGION"` und
dahinter eine Liste der neuen Tags, zum Beispiel in der aktuellen Eressea-Konfiguration:

```
[CRTags]
"EINHEIT", "familiarmage"
"REGION", "id", "letztebauern", "letztepferde", "letztessilber", "letzterekruten", "letzterlohn", "letzteseisen", "letztebaeume", "letzteschoesslinge", "letztesteine", "letzteslaen"
"SCHIFF", "speed"
```
Im viel selteneren Fall, das ein ganzer Block im CR neu ist, wird ein Eintrag in dem Kapitel
`[CRHierarchy]` benötigt. Hier gilt für die Zeilen folgendes Format:

```
"BLOCKNAME", <unique>, 0, 0, <nkey>, ["KEY1", ...,] ["SUBBLK1", ...]
```
Dabei bedeuten:

<dl>
<dt><code>BLOCKNAME</code></dt><dd>Name des Eltern-Blocks, dies können zur Zeit nicht alle Blöcke (aber die meisten) sein</dd>
<dt><code>&lt;unique&gt;</code></dt><dd>0: Block hat keine IDs oder diese sind nicht global eindeutig<br>
1: Block hat IDs und ist global eindeutig</dd>
<dt><code>0, 0</code></dt><dd>Für Erweiterungen vorgesehen</dd>
<dt><code>&lt;nkey&gt;</code></dt><dd>0-n: Block hat (max.) 0 bis n IDs</dd>
<dt><code>"KEYn"</code></dt><dd>Namen unter der die IDs ansprechbar sein sollen</dd>
<dt><code>"SUBBLKn"</code></dt><dd>Namen der in diesem Block erlaubten Subblöcke</dd>
</dl>

**Beispiel:**

In der aktuellen Eressea-Konfiguration wird dies schon verwendet um die Blöcke
`ISLAND` und `LETZTEPREISE` zu unterstützen die aus anderen Tools und nicht aus
dem Server-CR stammen:

```
[CRHierarchy]
"VERSION", 0,0,0,0, "ISLAND"
"REGION", 0,0,0,0, "LETZTEPREISE"
"ISLAND", 1,0,0,1, "nummer"
"LETZTEPREISE", 0,0,0,0
```
Man sieht, das man immer auch den Parent-Block auflisten muss, aber die Flags von bekannten Blöcken, hier `VERSION` und `REGION` werden ignoriert und sollten auf `0`gesetzt werden. 

**ACHTUNG:** `[CRHierarchy]` ist ein experimentelles Feature, das nicht durchgängig
von Vorlage benutzt wird; das bedeutet, man kann zwar neue Blöcke
damit in Vorlage einbinden, aber bestehende dürfen damit nicht
umdefiniert werden, da dies nicht mit der Datenhaltung
harmoniert, ebenso hat das Flag &lt;unique&gt; noch keinerlei Auswirkungen

Bei Verwendung von Keys kann nur über diese auf das Subobjekt
zugegriffen werden; Ein Zugriff über Index ist zur Zeit weder für die
Attribute, noch die Objekte möglich.

----

#### Warum zuckt nur kurz ein Fenster auf wenn ich Vorlage starte und das war's? 

Vorlage ist eine Konsolenanwendung, d.h. es wird z.B. unter Windows nicht durch Doppelklick gestartet, sondern über die Eingabeaufforderung (das "DOS-Fenster"). Wie Vorlage richtig zu benutzen ist erfährt man am besten im Abschnitt über den Aufruf, oder man benutzt im Windows-Fall z.B. WinVorlage.

:information_source: **Achtung:** WinVorlage ist sehr veraltet und unterstützt die aktuelle Version von Vorlage nur noch bedingt. Abhilfe ist z.B. [:globe_with_meridians:&nbsp;Vorlage GUI](http://www.x8bit.de/projekte/vgui) von _Ronny Gorzelitz_. Alternativ kann man Vorlage auch aus [:globe_with_meridians:&nbsp;Magellan](http://eressea.upb.de/magellan/), einem komfortablen grafischen Eressea-Java-Client, heraus benutzen.

----

#### Warum bekomme ich bei Befehlen mit Ausdrücken so viele Fehlermeldungen? 

Parameter für Metabefehle werden, wie auch bei Eressea-Befehlen durch Leerzeichen getrennt. Daraus resultiert, das in Ausdrücken im Gegensatz zu vielen anderen Programmiersprachen keine Leerzeichen vorkommen dürfen. Es empfiehlt sich also danach mal zu schauen.

----

#### Ich habe mich bei einem Objekt-Attribut vertippt. Warum bekam ich keine Fehlermeldung? 

Vorlage sollte nicht abhängig davon sein, welche Attribute mir zum Zeitpunkt der Implementation bekannt sind. Daher kann es nicht wissen, ob es ein Attribut gibt, und gibt im Zweifelsfall eben nichts (oder 0) zurück. Um das zu unterbinden, bietet sich die Option [[--pedantic|VorlageDokuAufruf]] an. Sie erzwingt, das die Attribute Vorlage bekannt sein müssen (neue also in der [[Konfigurationsdatei|VorlageDokuKonfiguration]] nachgepflegt werden müssen).

----

#### Warum komme ich beim Nachrechnen für einen Wagenzug auf eine andere Kapazität als Vorlage? 

Vorlage berechnet die Kapazität ohne die Fahrer des Wagenzuges abzuziehen. Dies ist halt das tatsächliche Fassungsvermögen (eben die Kapazität) des Zuges. Natürlich kann man ohne die Kutscher nicht fahren, aber das macht den Wert nicht falsch. Um die nutzbare Kapazität zu bekommen muß man das Gewicht der Einheit abziehen, z.B. in einer Funktion:

```
#func ReitKapazitaet $ENr
{
    $kutscher=unit[$ENr].anzahl*races[unit[$ENr].rasse].Gewicht
    #return unit[$ENr].kap.reiten-$kutscher
}
```

----

#### Warum stimmen die Werte für Eisen oder Laen nicht, wenn ich alle Resourcen meiner Regionen per Skript summiere? 

Vorlage gibt für `region.eisen` oder `region.laen` u.U. negative Werte zurück. Eine `-1` bedeutet
dabei, dass es kein Eisen gibt, eine `-2` hingegen, das man keine Einheit mit genug Talent in der Region hat, um die Frage
zu beantworten. Ob ein Terrain Eisen oder Laen enthalten kann, legen die entsprechenden Spalten im Kapitel `[Terrains]` der
Konfigurationsdateien fest. Man muß also vor dem Aufaddieren jeweils prüfen ob der Wert größer 0 ist.

----

#### Wie bekomme ich Anführungszeichen in den CR? 

Garnicht. Vorlage verhindert die Ausgabe von Anführungszeichen, weil es bisher in der Strukturbeschreibung
keine Aussagen bezüglich der Behandlung gibt. Die Message-Regeln im CR verwenden allerdings inzwischen den
Backslash zum escapen, so das sich das vermutlich in Zukunft ändern wird. In der Zwischenzeit kann man
sich der Alternativform mit Tilden (~) bedienen.

```
// Achtung falsch:
// #after 2 { BENENNE EINHEIT "Botschafter Kosh" }
```

wird zu

```
// Besser:
// #after 2 { BENENNE EINHEIT Botschafter~Kosh }
```

bzw. in Ausdrücken

```
// Wenn es ein Ausdruck ist (unsinniges Beispiel):
// #after 2 { BENENNE REGION '|'+region[0,0].name+'|' }
// oder
// #after 2 { BENENNE REGION change(region[0,0].name,' ','~') }
```

Eressea behandelt "Foo bar" und Foo~bar gleich, d.h. im späteren Report
sind die Tilden nicht mehr enthalten.

----

#### Wie kann ich Einheiten für andere Clients als bestätigt markieren? 

Früher war der übliche Weg eine Einheit zu markieren, ihr in den Befehlen einen
speziellen Kommentar zu geben:

```
#message 'bestaetigt'
```

ergibt

```
; bestaetigt
```

Und wird dann vom Client u.U. erkannt.

Wenn man einen CR erzeugt, ist aber inzwischen speziell für Magellan üblich,
ein zusätzliches Tag `ejcOrdersConfirmed` in den CR einzufügen. Folgender Code
erledigt dies:

```
#tag EINHEIT ejcOrdersConfirmed 1
```

Wem das zu lang ist, der kapselt das halt in einer Prozedur mit kurzem Namen. :wink:

----

#### Wie berechnet man den Abstand zwischen zwei Hex-Regionen? 

Basierend auf einem Code von Hubert Mackenberg in Vorlage-Skript übertragen:

```
; Code based on C Code by Hubert Mackenberg. Thanks.
; Abstand zwischen $x1,$y1 und $x2,$y2 berechnen
#func HexDistance $x1 $y1 $x2 $y2
{
    #var $dx $dy
    $dx=$x1-$x2
    $dy=$y1-$y2

    ; Bei negativem dy am Ursprung spiegeln, das veraendert
    ; den Abstand nicht

    #if $dy<0
    {
        $dy=-$dy
        $dx=-$dx
    }

    ; dy ist jetzt >=0, fuer dx sind 3 Faelle zu untescheiden
    #if $dx>=0
    {
        #return $dx+$dy
    }
    #else
    {
        #if -$dx>=$dy { #return -$dx }
        #else { #return $dy }
    }
}
```
