# #if 

Bedingte Ausführung von Befehlen

## Syntax 

```
#if <Bedingung> { Befehl1 [: ...] } [#else { Befehl2 [: ...] }]
```

## Beschreibung 

Dieser Metabefehl ermöglicht es, in Abhängigkeit von einer Bedingung einen Befehlsblock auszuführen oder nicht. Bedingung ist dabei ein Ausdruck der ausgewertet und gegen null verglichen wird. Ist er ungleich null, so wird der direkt auf die Bedingung folgende Block ausgeführt, anderenfalls der einem [[#else|VorlageDokuCmdElse]] folgende Block, oder wenn dieser nicht existiert nach dem [[#if|VorlageDokuCmdIf]] in der Ausführung fortgefahren.

## Parameter 

<dl>
<dt><code>Bedingung</code></dt><dd> Ein Ausdruck der ausgewertet wird und dessen Wert ungleich 0 sein muß damit der Teil im ersten Klammerblock ausgeführt wird. Andernfalls wird nach dem <code>[[#if|VorlageDokuCmdIf]]</code> oder im Klammerblock des <code>[[#else|VorlageDokuCmdElse]]</code> fortgefahren. </dd>
</dl>

## Beispiel 

Eine Holzfällereinheit soll solange der Baumbestand größer als 650 Bäume ist so viel fällen wie sie kann, sonst weiter lernen:

```
EINHEIT f00; Die Holzer [5,150$] hinten
  // #if region.baeume>650 { MACHE Holz } #else { LERNE Holzfaellen }
  ; Für die laufende Runde einfach mal von Hand lernen lassen
  LERNE Holzfaellen
```

(Das ist natürlich ein eher schlichtes Holzfällerprogramm, das man zwar benutzen, aber auch verfeinern kann. Ein etwas besseres Beispiel ist auch unter [[#call|VorlageDokuCmdCall]] zu finden.)

## Referenzen 

[[#ifregion|VorlageDokuCmdIfregion]], [[#ifunit|VorlageDokuCmdIfunit]]