# match() 

Ausdruck gegen ein Muster vergleichen

## Syntax 

```
<int>=match(<txt>,<rexp>)
```

## Beschreibung 

Die Funktion `match(<val>,<rexp>)` wendet auf die Stringrepresentation von `txt` die den [[regulären Ausdruck|VorlageDokuRegulaereAusdruecke]] `rexp` an und gibt einen Wert ungleich 0 zurück, wenn der Ausdruck passt. Vorlages reguläre Ausdrücke nutzen im Prinzip die Perl-Syntax, mit der [[Abweichung|VorlageDokuRegulaereAusdruecke]] das Backslashes doppelt geschrieben werden müssen.

Beginnend mit 1.6rc4 setzt die Funktion zusätzlich nach einem Treffer eine Reihe von speziellen
Variablen, mit denen man auf Untermuster zugreifen kann. Dies geschieht in Anlehnung an Perl.
Im Einzelnen sind dies:

<dl>
<dt><code>$&</code></dt><dd> gesamter Treffer  </dd>
<dt><code>$`</code></dt><dd> Text vor dem Treffer (Dollar gefolgt von einem Backtick) </dd>
<dt><code>$´</code></dt><dd> Text nach dem Treffer einfügen (Dollar gefolgt von einem Akut-Akzent, nicht Dollar und Single Quote / <code>$'</code> wie bei Perl!) </dd>
<dt><code>$&lt;i&gt;</code></dt><dd> Trefferanteil des i-ten Untermusters (0&lt;i&lt;Anzahl der Subpatterns)  </dd>
</dl>

Untermuster werden von links nach recht durch die Position der öffnenden runden
Klammer nummeriert.

## Parameter 

<dl>
<dt><code>txt</code></dt><dd> Ausdruck, dessen Textrepresentation mit dem Muster verglichen werden soll.  </dd>
<dt><code>rexp</code></dt><dd> Regulärer Ausdruck der auf den zu prüfenden Ausdruck angewendet wird.  </dd>
</dl>

## Beispiel 

Wenn die Einheiten einen Namensstandard haben, dass alle Lehrer auf den String `'Lehrer'` enden (z.B. Holzfaeller Lehrer):

```
$s=unit.name
#if match($s,'Lehrer$')
{
  #message 'Einheit ist Lehrer'
}
```

Um die durch [[match()|VorlageDokuFcnMatch]] gesetzten Variablen zu verdeutlichen dient folgendes Beispiel:

```
$text='Ein dicker runder Gnom'
#if match($text,'d(\\w+)r')
{
    ; Hier sind jetzt folgende Werte gesetzt:
    ; $&='dicker'
    ; $1='icke'
    ; $+='icke'
    ; $`='Ein '
    ; $´=' runder Gnom'
}
```

## Referenzen 

[[after()|VorlageDokuFcnAfter]], [[before()|VorlageDokuFcnBefore]], [[change()|VorlageDokuFcnChange]], [[crop()|VorlageDokuFcnCrop]], [[Reguläre Ausdrücke|VorlageDokuRegulaereAusdruecke]]