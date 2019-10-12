# #tag 

Einfügen von Tags in den CR

## Syntax 

```
#tag <BlockName> <TagName> <expr>
```

## Beschreibung 

Der Befehl erlaubt es bei Verwendung mit Option `'-cr'`, in den erzeugten Report zusätzliche Tags einzufügen. So könnte z.B. mit `'[[#tag|VorlageDokuCmdTag]] EINHEIT bestaetigt 1'` ein CR-Eintrag `'1;bestaetigt'` für die aktuelle Einheit erzeugt werden. Das würde z.B. in Zusammenarbeit mit Magellan bewirken, das die aktuelle Einheit als bereits bearbeitet gilt.

Der Befehl arbeitet nur nur für SCHIFF-, BURG-, REGION- und EINHEIT-Blöcke. Innerhalb von [[OnRegion|VorlageDokuOnRegion]]/EndRegion bzw. innerhalb von [[OnUnit|VorlageDokuOnUnit]]/EndUnit kann man für REGION oder EINHEIT auf die Angabe der Nummer verzichten ausserhalb deren Kontextes und für SCHIFF oder BURG ist immer die Angabe der Nummer nötig.

## Parameter 

<dl>
<dt><code>BlockName</code></dt><dd> Der zu verändernde Block (also <code>REGION</code> oder <code>EINHEIT</code>, evtl. mit ID, also auch <code>REGION[x,y]</code>, <code>EINHEIT[enr]</code>, <code>BURG[bnr]</code> oder <code>SCHIFF[snr]</code>)  </dd>
<dt><code>TagName</code></dt><dd> Frei wählbarer Name für ein CR-Tag, das aber kein vom Server verwendetes sein darf  </dd>
<dt><code>expr</code></dt><dd> Ausdruck der Ausgewertet und in den CR eingetragen wird, wobei bei Strings umgebende Anführungszeichen erzeugt werden  </dd>
</dl>

## Beispiel 

Sorry, noch kein Beispiel.

## Referenzen 

-