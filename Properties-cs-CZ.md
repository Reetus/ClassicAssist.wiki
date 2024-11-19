# Seznam příkazů ClassicAssist  
Generováno na 19.11.2024 9:37:22  
Verze: 4.425.21+c3389d07e9187700cf4e49961c840f7e07e97a4a  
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
  



