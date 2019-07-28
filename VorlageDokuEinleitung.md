# Einleitung

`VORLAGE.EXE` ist ein Konsolen-Programm, welches es ermöglicht, aus dem Computer-Report (CR) von Eressea, Verdanon, Empiria o.ä. eine Zugvorlage erstellen zu lassen, ähnlich der, die man mit dem normalen Report bekommt.

Die Beispiele und Texte in der Doku sind eher auf Eressea Spiel bezogen. Dies soll weder eine Wertung sein, noch andeuten, nur dieses Spiel werde unterstützt.

Die von Vorlage erzeugte Zugvorlage kann in einigen Bereichen aufgepeppt werden, um die Erstellung des Zuges zu vereinfachen.

Ein Beispiel (Auszug einer imaginären Vorlage):

```
 REGION -3,6 ; Grollbat (Berg, 175 Personen, 4132$ Silber)
 ; ECheck Lohn 13
 ;  H S  |Bauern:    453 +28|Silber:   17278 +127|Unterhalt:   810  +7|
 ; S B . |Rekruten:   22  +1|Eisen:      513  -11|Gewinn:     1812 +84|
 ;  E .  |Pferde:     13  -3|Laen:         0     |Baeume:        0    |
 ;       |Balsam:     48  +0|Gewürz:      35   +0|Juwel:         0  +7|
 ;       |Myrrhe:     50  +0|Öl:          39   +0|Seide:        84  -6|
 ;       |Weihrauch:  56  -4
 ; Regionseinnahmen:  1628 Silber
 ; Regionsausgaben:   1750 Silber
 ; > Die Testaten (87) spendete 20 Silber an Schmarotzer (12).
 ; Durchgereist: Schlampige Transporteure (p0ng)

 ; -   -   -   -   -   -   -   -   -   -   -   -
 ; In Burg 'Cammelot' (4321) [3/50]:

  EINHEIT  b1ob;      Die Waffenschmiede [3,0$] flieht
  ; Gew: 174.0GE  Gehen: -127.8GE/16.2GE
  ; I Die Waffenschmiede (b1ob) in Grollbat (-3,6) produziert 4 Kriegsäxte.
  ; Waffenbau 5 [180]

  ; 18 Holz, 27 Kriegsaxt
    MACHE Kriegsaxt
```
Die Gewichtsangaben bedeuten: Gesamtgewicht der Einheit, sowie freie / theoretische Kapazität beim Reiten bzw. Gehen. Ist Reiten nicht möglich (z.B. keine Pferde oder kein Talent), wird die Reitangabe weggelassen. Sind zu viele Pferde vorhanden, so wird statt dessen dieses angezeigt.
