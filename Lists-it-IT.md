# Lista Comandi per gli Script di ClassicAssist  
Generato il 01/01/2024 09:15:54  
Versione: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Tradotto da riin4  
  
## Liste  
### ClearList  
  
Sintassi del comando:  
  
**Void ClearList(System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
  
Descrizione:  
  
**Pulisci la lista desiderata**  
  
Esempio:  
  
```python  
ClearList("list")  
```  
  
### CreateList  
  
Sintassi del comando:  
  
**Void CreateList(System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
  
Descrizione:  
  
**Crea una lista. Se già esiste, viene sovrascritta**  
  
Esempio:  
  
```python  
CreateList("list")  
```  
  
### GetList  
  
Sintassi del comando:  
  
**System.Object[] GetList(System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
  
Descrizione:  
  
**Riporta la matrice di tutte le voci di una lista, da utilizzare con For, Loop, etc.**  
  
Esempio:  
  
```python  
GetList("list")  
```  
  
### InList  
  
Sintassi del comando:  
  
**Boolean InList(System.String, System.Object)**  
  
#### Parametri  
* listname: Nome Lista.  
* value: Valore intero: vedere la descrizione per l'utilizzo.  
  
Descrizione:  
  
**Controlla se in una lista è presente un dato elemento**  
  
Esempio:  
  
```python  
if InList("shmoo", 1):  
```  
  
### List  
  
Sintassi del comando:  
  
**Int32 List(System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
  
Descrizione:  
  
**Riporta il numero degli elementi presenti in una lista**  
  
Esempio:  
  
```python  
if List("list") < 5:  
```  
  
### ListExists  
  
Sintassi del comando:  
  
**Boolean ListExists(System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
  
Descrizione:  
  
**Riporta se una lista esiste**  
  
Esempio:  
  
```python  
if ListExists("list"):  
```  
  
### PopList  
  
Sintassi del comando:  
  
**Int32 PopList(System.String, System.Object)**  
  
#### Parametri  
* listname: Nome Lista.  
* elementvalue: Valore Elemento da rimuovere dalla lista, oppure 'front' per rimuovere il primo oggetto della lista, oppure 'back' per rimuovere l'ultimo. (default: 'back') (Opzionale). (Opzionale)  
  
Descrizione:  
  
**Rimuove elementi da una lista e riporta il numero di elementi rimossi**  
  
Esempio:  
  
```python  
CreateList("hippies")
PushList("hippies", 1)
PushList("hippies", 2)
PushList("hippies", 3)

PopList("hippies", "front") # Removes 1
PopList("hippies", "back") # Removes 3
PopList("hippies", "2") # Removes any 2's that exist in the list


for x in GetList("hippies"):
 print x # Never reached because list is empty
  
```  
  
### PushList  
  
Sintassi del comando:  
  
**Void PushList(System.String, System.Object)**  
  
#### Parametri  
* listname: Nome Lista.  
* value: Valore intero: vedere la descrizione per l'utilizzo.  
  
Descrizione:  
  
**Inserisce un valore alla fine di una lista, crea la lista se non esiste**  
  
Esempio:  
  
```python  
PushList("list", 1)  
```  
  
### RemoveList  
  
Sintassi del comando:  
  
**Void RemoveList(System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
  
Descrizione:  
  
**Rimuove la lista desiderata**  
  
Esempio:  
  
```python  
RemoveList("list")  
```  
  



