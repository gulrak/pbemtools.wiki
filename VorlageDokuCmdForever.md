# #forever 

Ständiges Wiederholen der Befehle

## Syntax 

```
#forever { Befehl1 [: Befehl2 [: ...]] }
```

## Beschreibung 

Dieser Befehl kopiert einfach immer die angegebenen Befehle in die Zugvorlage. Er ist vor allem gedacht, um Ausdrücke in Eressea-Befehlen zu ermöglichen.

## Beispiel 

Dieses Beispiel sorgt dafür, das ab jetzt immer ein Faß Öl weniger gekauft wird, als die Region zuließe, um gegen Abwanderungen oder Rekrutierungen besser gewappnet zu sein. Ja, `'KAUFE ALLES ÖL'` wäre einfacher. :wink:

```
EINHEIT zock; Die Krämerseele [1,2020$] hinten
  // #forever { KAUFE region.bauern/100-1 Oel }
  KAUFE 10 Oel
```

## Referenzen 

-