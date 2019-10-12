# CreateRegionHeader 

## Beschreibung 

Mit dieser optionalen Callback-Prozedur kann man nun selber das Aussehen des Regionskopfes bestimmen. Es können so alle Infos oder Erscheinungsformen von Regionsköpfen erstellt werden. Für Eressea ist zu beachten, dass mindestens die `REGION`-Zeile erzeugt wird.

## Beispiel 

```
#proc CreateRegionHeader
{
    ; REGION-Zeile aufbauen
    #var $Line
    $Line='REGION '+region.x+','+region.y
    #if region.z { $Line=$Line+','+region.z }
    $Line=$Line+' \59 '+region.name+' ('+region.terrain+', '
    $Line=$Line+region.personen+', '+region.pool.silber+'$ Silber)'

    ; REGION-Zeile ausgeben
    $Line

    ; ECheck-Kommentar
    #message 'ECheck Lohn '+region.lohn
}
```

## Referenzen 

[[Rückruf-Prozeduren allgemein|VorlageDokuRueckrufProzeduren]]