# Lista Comandi per gli Script di ClassicAssist  
Generato il 20/06/2020 04:32:16  
Versione: 0.2.114.184  
Tradotto da riin4  
  
## Proprietà Oggetti  
### Property  
  
Sintassi del comando:  
  
**Boolean Property(System.Object, System.String)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* value: String value - See description for usage.  
  
Descrizione:  
  
**Risulta se la propietà desiderata è presente in un oggetto (alias)**  
  
Esempio:  
  
```python  
if Property("item", "Defense Chance Increase")  
```  
  
### PropertyValue  
  
Sintassi del comando:  
  
**T PropertyValue[T](System.Object, System.String, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* property: String value - See description for usage.  
* argument: Integer value - See description for usage. (Optional)  
  
Descrizione:  
  
**Risulta il valore della proprietà desiderata. Indice argomento opzionale (int, str).**  
  
Esempio:  
  
```python  
val = PropertyValue[int]("backpack", "Contents")  
```  
  
### WaitForProperties  
  
Sintassi del comando:  
  
**Boolean WaitForProperties(System.Object, Int32)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
* timeout: Timeout specified in milliseconds.  
  
Descrizione:  
  
**Attendi che le propietà di un oggetto siano completamente caricate**  
  
Esempio:  
  
```python  
WaitForProperties("backpack", 5000)  
```  
  



