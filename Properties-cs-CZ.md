# Seznam příkazů ClassicAssist  
Generováno na 31.10.2025 4:10:29  
Verze: 4.5.8+9ab889a12597535fb1bfb50e9ba0b3d512883482  
PoodyCZ(Dorchaide)  
  
## Vlastnosti  
### Property  
  
Podpis metody:  
  
**Boolean Property(System.Object, System.String)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
* value: Řetězec - viz popisek.  
  
Popis:  
  
**Vrátí True pokud se daný řetězec vyskytuje ve vlastnostech předmětu.**  
  
Příklad:  
  
```python  
if Property("item", "Defense Chance Increase"):  
```  
  
### PropertyValue  
  
Podpis metody:  
  
**T PropertyValue[T](System.Object, System.String, Int32)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
* property: Řetězec - viz popisek.  
* argument: Číslo - viz popisek. (Volitelný)  
  
Popis:  
  
**Vrátí hodnotu argumentu dané vlastnosti. Volitelný je index argumentu.**  
  
Příklad:  
  
```python  
val = PropertyValue[int]("backpack", "Contents")  
```  
  
### WaitForProperties  
  
Podpis metody:  
  
**Boolean WaitForProperties(System.Object, Int32)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
* timeout: Časový limit v milisekundách.  
  
Popis:  
  
**Vyčká na přijetí vlastností daného předmětu.**  
  
Příklad:  
  
```python  
WaitForProperties("backpack", 5000)  
```  
  



