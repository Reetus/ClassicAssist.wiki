# Lista Comandi per gli Script di ClassicAssist  
Generato il 08/06/2020 22:47:36  
Versione: 0.2.102.175  
Tradotto da riin4  
  
## Liste  
### ClearList  
  
Sintassi del comando:  
  
**Void ClearList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Pulisci la lista desiderata**  
  
Esempio:  
  
```python  
ClearList("list")  
```  
  
### CreateList  
  
Sintassi del comando:  
  
**Void CreateList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Crea una lista. Se già esiste, viene sovrascritta**  
  
Esempio:  
  
```python  
CreateList("list")  
```  
  
### GetList  
  
Sintassi del comando:  
  
**Int32[] GetList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Risulta la matrice di tutte le voci di una lista, da utilizzare con For, Loop, etc.**  
  
Esempio:  
  
```python  
GetList("list")  
```  
  
### InList  
  
Sintassi del comando:  
  
**Boolean InList(System.String, Int32)**  
  
#### Parameters  
* listname: List name.  
* value: Integer value - See description for usage.  
  
Descrizione:  
  
**Controlla se in una lista è presente un dato elemento**  
  
Esempio:  
  
```python  
if InList("shmoo", 1):  
```  
  
### List  
  
Sintassi del comando:  
  
**Int32 List(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Risulta il numero degli elementi presenti in una lista**  
  
Esempio:  
  
```python  
if List("list") < 5:  
```  
  
### ListExists  
  
Sintassi del comando:  
  
**Boolean ListExists(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Risulta se una lista esiste**  
  
Esempio:  
  
```python  
if ListExists("list"):  
```  
  
### PushList  
  
Sintassi del comando:  
  
**Void PushList(System.String, Int32)**  
  
#### Parameters  
* listname: List name.  
* value: Integer value - See description for usage.  
  
Descrizione:  
  
**Inserisce un valore alla fine di una lista, crea la lista se non esiste**  
  
Esempio:  
  
```python  
PushList("list", 1)  
```  
  
### RemoveList  
  
Sintassi del comando:  
  
**Void RemoveList(System.String)**  
  
#### Parameters  
* listname: List name.  
  
Descrizione:  
  
**Rimuove la lista desiderata**  
  
Esempio:  
  
```python  
RemoveList("list")  
```  
  



