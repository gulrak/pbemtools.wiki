# equals() 

Toleranter Stringvergleich

## Syntax 

```
<int>=equals(<txt1>,<txt2>)
```

## Beschreibung 

Diese Funktion gibt einen Wert ungleich 0 wenn die Textrepresentationen der beiden Werte sich entsprechen (Case-/Umlaut-Ignorierend).

## Parameter 

<dl>
<dt><code>txt1</b></code>, <code><b>txt2</code></dt><dd> Werte die ohne Berücksichtigung von Groß-/Kleinschreibung und Umlautschreibweise, sowie Leerzeichen verglichen werden sollen.  </dd>
</dl>

## Beispiel 

```
$name="Schlümpfe"
#if equals($name,'SCHLUEMPFE')
{
  #message 'Einheit ist blau'
}
```

## Referenzen 

[[flatten()|VorlageDokuFcnFlatten]]