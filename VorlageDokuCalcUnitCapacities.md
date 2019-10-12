# CalcUnitCapacities 

## Beschreibung 

Mit dieser überschreibbaren Funktion kann man für eine Einheit die Kapazitäten per Skript berechnen,
falls der interne Algorithmus nicht für ein bestimmtes Spiel funktioniert. Die Funktion muss dann
ein Array zurückliefern, das folgenden Aufbau hat:

```
[<fKapReiten>,<fFKapReiten>,<nRHO>,<fKapGehen>,<fFKapGehen>,<nGHO>]
```

Hier bedeuten:

<dl>
<dt><code>fKapReiten</code></dt><dd> Ein float mit der Kapazität zum Reiten  </dd>
<dt><code>fFKapReiten</code></dt><dd> Ein float mit der freien Kapazität zum Reiten  </dd>
<dt><code>nRHO</code></dt><dd> Wie viele Pferde zum Reiten zu viel sind (&gt;=0)  </dd>
<dt><code>fKapGehen</code></dt><dd> Ein float mit der Kapazität zum Gehen  </dd>
<dt><code>fFKapGehen</code></dt><dd> Ein float mit der freien Kapazität zum Gehen  </dd>
<dt><code>nGHO</code></dt><dd> Wie viele Pferde zum Gehen zu viel sind (&gt;=0)  </dd>
</dl>

Historisch gewachsen gibt `fKapReiten` die maximale Ladung ohne Abzug des Fahrergewichts an, obwohl die Fahrer nötig
sind. Das ist wie bei Autos, wo man die maximale Zuladung auch angibt, ohne das Gewicht des Fahrers zu berücksichtigen. Bei der freien
Kapazität zum Reiten ist das Gewicht der Fahrer hingegen abgezogen.

## Beispiel 

Statt eines Beispiels sei hier nur der Rahmen für die Funktion geliefert:

```
#func CalcUnitCapacities $ENr
{
    ; passende Variable anlegen
    #var $fKapReiten $fFKapReiten $nRHO $fKapGehen $fFKapGehen $nGHO

    ; Hier wird nun alles mögliche berechnet
    ; ...

    ; Nun noch die Ergebnisse richtig verpackt zurückgeben
    #return [$fKapReiten,$fFKapReiten,$nRHO,$fKapGehen,$fFKapGehen,$nGHO]
}
```

## Referenzen 

[[Rückruf-Prozedurem allgemein|VorlageDokuRueckrufProzeduren]]