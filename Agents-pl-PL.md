# Lista komend makr  
Utworzono na 6.11.2025 01:30:34  
Wersja: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Aru (ŁCh)  
  
## Agenci  
### Autoloot  
  
Sygnatura metody:  
  
**Void Autoloot(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Causes autoloot to check a particular container, even when not enabled, and bypassing the corpse type check**  
  
Przykład:  
  
```python  
Autoloot("found")  
```  
  
### Autolooting  
  
Sygnatura metody:  
  
**Boolean Autolooting()**  
  
Opis:  
  
**Returns True if currently checking corpse / autolooting items.**  
  
Przykład:  
  
```python  
if Autolooting():  
```  
  
### ClearTrapPouch  
  
Sygnatura metody:  
  
**Void ClearTrapPouch()**  
  
Opis:  
  
**Clears the items in the trap pouch agent...**  
  
Przykład:  
  
```python  
ClearTrapPouch()  
```  
  
### Counter  
  
Sygnatura metody:  
  
**Int32 Counter(System.String)**  
  
#### Parametry  
* name: Nazwa agenta.  
  
Opis:  
  
**Zwraca obecną liczbę z licznika podanego agenta zliczania (Counter Agent).**  
  
Przykład:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Sygnatura metody:  
  
**Void Dress(System.String)**  
  
#### Parametry  
* name: Nazwa agenta. (Opcjonalny)  
  
Opis:  
  
**Zakłada wszystkie przedmioty z wybranego agenra ubioru (Dress Agent).**  
  
Przykład:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
Sygnatura metody:  
  
**Void DressConfig()**  
  
Opis:  
  
**Dodaje wszystkie założone przedmioty to temporalnej listy, która nie jest persystentna. Po zamknięciu klienta lista jest niszczona.**  
  
Przykład:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
Sygnatura metody:  
  
**Boolean Dressing()**  
  
Opis:  
  
**Zwraca "true" jeżeli agent ubioru obecnie wykonuje czynność zakładania/zdejmowania.**  
  
Przykład:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Sygnatura metody:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### Parametry  
* name: Nazwa agenta.  
* sourcecontainer: identyfikator lub liczba lub hex albo alias np 'self'. (Opcjonalny)  
* destinationcontainer: identyfikator lub liczba lub hex albo alias np 'self'. (Opcjonalny)  
  
Opis:  
  
**Wykonuje wybranego agenta organizacji.**  
  
Przykład:  
  
```python  
Organize("Organizer-1")  
```  
  
### Organizing  
  
Sygnatura metody:  
  
**Boolean Organizing()**  
  
Opis:  
  
**Zwraca "true" jeżeli obecnie jest uruchomiony agnet organizacji.**  
  
Przykład:  
  
```python  
if Organizing():  
```  
  
### SetAutoloot  
  
Sygnatura metody:  
  
**Void SetAutoloot(System.String)**  
  
#### Parametry  
* onoff: "on" lub "off". (Opcjonalny)  
  
Opis:  
  
**Enable/Disable/Toggle the Autoloot agent**  
  
Przykład:  
  
```python  
SetAutoloot("off")  
```  
  
### SetAutolootContainer  
  
Sygnatura metody:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Ustawia kontener przechowywania obiektów dla agenta autoloot.**  
  
Przykład:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### SetOrganizerContainers  
  
Sygnatura metody:  
  
**Void SetOrganizerContainers(System.String, System.Object, System.Object)**  
  
#### Parametry  
* entryname: Nazwa agenta.  
* sourcecontainer: identyfikator lub liczba lub hex albo alias np 'self'. (Opcjonalny)  
* destinationcontainer: identyfikator lub liczba lub hex albo alias np 'self'. (Opcjonalny)  
  
Opis:  
  
**Ustaw źródło i cel dla konkretnej nazwy organizera**  
  
Przykład:  
  
```python  
SetOrganizerContainers("Organizer-1", "backpack", "bank")  
```  
  
### SetScavenger  
  
Sygnatura metody:  
  
**Void SetScavenger(System.String)**  
  
#### Parametry  
* onoff: "on" lub "off". (Opcjonalny)  
  
Opis:  
  
**Enable/Disable/Toggle the Scavenger agent**  
  
Przykład:  
  
```python  
SetScavenger("off")  
```  
  
### SetTrapPouch  
  
Sygnatura metody:  
  
**Void SetTrapPouch(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Adds the specified item to the trap pouch agent item list...**  
  
Przykład:  
  
```python  
ClearTrapPouch()

if FindType(0xe79, -1, 'backpack'):
    Cast('Magic Trap', 'found')
    SetTrapPouch('found')  
```  
  
### SetVendorBuyAutoBuy  
  
Sygnatura metody:  
  
**Void SetVendorBuyAutoBuy(System.String, System.String)**  
  
#### Parametry  
* listname: Nazwa listy.  
* onoff: "on" lub "off". (Opcjonalny)  
  
Opis:  
  
**Włącza lub wyłącza autokupowanie z podanej nazwy listy zakupów dla wybranego vendora**  
  
Przykład:  
  
```python  
# set on
SetVendorBuyAutoBuy("regs", "on")
# set off
SetVendorBuyAutoBuy("regs", "off")
# default will toggle
SetVendorBuyAutoBuy("regs")  
```  
  
### StopDress  
  
Sygnatura metody:  
  
**Void StopDress()**  
  
Opis:  
  
**Stops the dress agent is it is currently running**  
  
Przykład:  
  
```python  
StopDress()  
```  
  
### StopOrganizer  
  
Sygnatura metody:  
  
**Void StopOrganizer()**  
  
Opis:  
  
**Stops the organizer agent if currently running**  
  
Przykład:  
  
```python  
StopOrganizer()  
```  
  
### Undress  
  
Sygnatura metody:  
  
**Void Undress(System.String)**  
  
#### Parametry  
* name: Nazwa agenta.  
  
Opis:  
  
**Zdejmij wszystkie przedmioty podanego agenta ubioru.**  
  
Przykład:  
  
```python  
Undress("Dress-1")  
```  
  
### UseTrapPouch  
  
Sygnatura metody:  
  
**Void UseTrapPouch()**  
  
Opis:  
  
**Uses the first item in the Trap Pouch agent list...**  
  
Przykład:  
  
```python  
UseTrapPouch()  
```  
  



