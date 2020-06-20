# Lista Comandi per gli Script di ClassicAssist  
Generato il 20/06/2020 04:32:16  
Versione: 0.2.114.184  
Tradotto da riin4  
  
## Agenti  
### Counter  
  
Sintassi del comando:  
  
**Int32 Counter(System.String)**  
  
#### Parameters  
* name: Agent entry name.  
  
Descrizione:  
  
**Conta il numero di oggetti di uno specifico Agente Contatore**  
  
Esempio:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Sintassi del comando:  
  
**Void Dress(System.String)**  
  
#### Parameters  
* name: Agent entry name. (Optional)  
  
Descrizione:  
  
**Vesti tutti gli oggetti presenti in un Agente di Dress**  
  
Esempio:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
Sintassi del comando:  
  
**Void DressConfig()**  
  
Descrizione:  
  
**Aggiunge tutti gli elementi equipaggiati a un elenco temporaneo che non è persistito alla chiusura del client**  
  
Esempio:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
Sintassi del comando:  
  
**Boolean Dressing()**  
  
Descrizione:  
  
**Risulta se un Agente di Dress sta correntemente vestendo o svestendo qualcosa**  
  
Esempio:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Sintassi del comando:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### Parameters  
* name: Agent entry name.  
* sourcecontainer: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
* destinationcontainer: An entity serial in integer or hex format, or an alias string such as "self". (Optional)  
  
Descrizione:  
  
**Esegui un Agente Organizzatore**  
  
Esempio:  
  
```python  
Organize("Organizer-1")  
```  
  
### Organizing  
  
Sintassi del comando:  
  
**Boolean Organizing()**  
  
Descrizione:  
  
**Risulta se un Agente Organizzatore sta correntemente spostanto oggetti**  
  
Esempio:  
  
```python  
if Organizing():  
```  
  
### SetAutolootContainer  
  
Sintassi del comando:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### Parameters  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Descrizione:  
  
**Imposta il contenitore per l'Autoloot Agent, dove mettere gli oggetti lotati.**  
  
Esempio:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### Undress  
  
Sintassi del comando:  
  
**Void Undress(System.String)**  
  
#### Parameters  
* name: Agent entry name.  
  
Descrizione:  
  
**Svesti tutti gli oggetti presenti in un Agente di Dress**  
  
Esempio:  
  
```python  
Undress("Dress-1")  
```  
  



