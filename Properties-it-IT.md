# Lista Comandi per gli Script di ClassicAssist  
Generato il 11/08/2026 08:39:35  
Versione: 5.0.4+ad524d3b372995f64349e2905a54266f96789c1f  
Tradotto da riin4  
  
## Proprietà Oggetti  
### Property  
  
Sintassi del comando:  
  
**Boolean Property(System.Object, System.String)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
* value: Valore stringa: vedere la descrizione per l'utilizzo.  
  
Descrizione:  
  
**Riporta se la propietà desiderata è presente in un oggetto (alias)**  
  
Esempio:  
  
```python  
if Property("item", "Defense Chance Increase")  
```  
  
### PropertyValue  
  
Sintassi del comando:  
  
**T PropertyValue[T](System.Object, System.String, Int32)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
* property: Valore stringa: vedere la descrizione per l'utilizzo.  
* argument: Valore intero: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Riporta il valore della proprietà desiderata. Indice argomento opzionale (int, str).**  
  
Esempio:  
  
```python  
val = PropertyValue[int]("backpack", "Contents")  
```  
  
### WaitForProperties  
  
Sintassi del comando:  
  
**Boolean WaitForProperties(System.Object, Int32)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
* timeout: Timeout specificato in millisecondi.  
  
Descrizione:  
  
**Attendi che le propietà di un oggetto siano completamente caricate**  
  
Esempio:  
  
```python  
WaitForProperties("backpack", 5000)  
```  
  



