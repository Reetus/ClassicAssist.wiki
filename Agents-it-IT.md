# Lista Comandi per gli Script di ClassicAssist  
Generato il 06/11/2025 01:30:13  
Versione: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Tradotto da riin4  
  
## Agenti  
### Autoloot  
  
Sintassi del comando:  
  
**Void Autoloot(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Comanda all'autoloot di controllare un determinato contenitore (anche quando non attivato), saltando il controllo sui tipo di corpse**  
  
Esempio:  
  
```python  
Autoloot("found")  
```  
  
### Autolooting  
  
Sintassi del comando:  
  
**Boolean Autolooting()**  
  
Descrizione:  
  
**Riporta True se stai correntemente controllando una corpse o autolotando oggetti.**  
  
Esempio:  
  
```python  
if Autolooting():  
```  
  
### ClearTrapPouch  
  
Sintassi del comando:  
  
**Void ClearTrapPouch()**  
  
Descrizione:  
  
**Clears the items in the trap pouch agent...**  
  
Esempio:  
  
```python  
ClearTrapPouch()  
```  
  
### Counter  
  
Sintassi del comando:  
  
**Int32 Counter(System.String)**  
  
#### Parametri  
* name: Nome Agent.  
  
Descrizione:  
  
**Conta il numero di oggetti di uno specifico Agente Contatore**  
  
Esempio:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Sintassi del comando:  
  
**Void Dress(System.String)**  
  
#### Parametri  
* name: Nome Agent. (Opzionale)  
  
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
  
**Riporta se un Agente di Dress sta correntemente vestendo o svestendo qualcosa**  
  
Esempio:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Sintassi del comando:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### Parametri  
* name: Nome Agent.  
* sourcecontainer: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
* destinationcontainer: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
  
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
  
**Riporta se un Agente Organizzatore sta correntemente spostanto oggetti**  
  
Esempio:  
  
```python  
if Organizing():  
```  
  
### SetAutoloot  
  
Sintassi del comando:  
  
**Void SetAutoloot(System.String)**  
  
#### Parametri  
* onoff: "on" oppure "off". (Opzionale)  
  
Descrizione:  
  
**Enable/Disable/Toggle the Autoloot agent**  
  
Esempio:  
  
```python  
SetAutoloot("off")  
```  
  
### SetAutolootContainer  
  
Sintassi del comando:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Imposta il contenitore per l'Autoloot Agent, dove mettere gli oggetti lotati.**  
  
Esempio:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### SetOrganizerContainers  
  
Sintassi del comando:  
  
**Void SetOrganizerContainers(System.String, System.Object, System.Object)**  
  
#### Parametri  
* entryname: Nome Agent.  
* sourcecontainer: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
* destinationcontainer: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
  
Descrizione:  
  
**Imposta la l'origine e la destinazione per un Organizer specifico**  
  
Esempio:  
  
```python  
SetOrganizerContainers("Organizer-1", "backpack", "bank")  
```  
  
### SetScavenger  
  
Sintassi del comando:  
  
**Void SetScavenger(System.String)**  
  
#### Parametri  
* onoff: "on" oppure "off". (Opzionale)  
  
Descrizione:  
  
**Attiva/Disattiva l'Agente Scavanger**  
  
Esempio:  
  
```python  
SetScavenger("off")  
```  
  
### SetTrapPouch  
  
Sintassi del comando:  
  
**Void SetTrapPouch(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
  
Descrizione:  
  
**Adds the specified item to the trap pouch agent item list...**  
  
Esempio:  
  
```python  
ClearTrapPouch()

if FindType(0xe79, -1, 'backpack'):
    Cast('Magic Trap', 'found')
    SetTrapPouch('found')  
```  
  
### SetVendorBuyAutoBuy  
  
Sintassi del comando:  
  
**Void SetVendorBuyAutoBuy(System.String, System.String)**  
  
#### Parametri  
* listname: Nome Lista.  
* onoff: "on" oppure "off". (Opzionale)  
  
Descrizione:  
  
**Abilita o Disabilita autobuying per la lista VendorBuy specificata...**  
  
Esempio:  
  
```python  
# set on
SetVendorBuyAutoBuy("regs", "on")
# set off
SetVendorBuyAutoBuy("regs", "off")
# default will toggle
SetVendorBuyAutoBuy("regs")  
```  
  
### StopDress  
  
Sintassi del comando:  
  
**Void StopDress()**  
  
Descrizione:  
  
**Stops the dress agent is it is currently running**  
  
Esempio:  
  
```python  
StopDress()  
```  
  
### StopOrganizer  
  
Sintassi del comando:  
  
**Void StopOrganizer()**  
  
Descrizione:  
  
**Stops the organizer agent if currently running**  
  
Esempio:  
  
```python  
StopOrganizer()  
```  
  
### Undress  
  
Sintassi del comando:  
  
**Void Undress(System.String)**  
  
#### Parametri  
* name: Nome Agent.  
  
Descrizione:  
  
**Svesti tutti gli oggetti presenti in un Agente di Dress**  
  
Esempio:  
  
```python  
Undress("Dress-1")  
```  
  
### UseTrapPouch  
  
Sintassi del comando:  
  
**Void UseTrapPouch()**  
  
Descrizione:  
  
**Uses the first item in the Trap Pouch agent list...**  
  
Esempio:  
  
```python  
UseTrapPouch()  
```  
  



