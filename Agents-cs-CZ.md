# Seznam příkazů ClassicAssist  
Generováno na 06.11.2025 1:30:34  
Verze: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
PoodyCZ(Dorchaide)  
  
## Agenti  
### Autoloot  
  
Podpis metody:  
  
**Void Autoloot(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Causes autoloot to check a particular container, even when not enabled, and bypassing the corpse type check**  
  
Příklad:  
  
```python  
Autoloot("found")  
```  
  
### Autolooting  
  
Podpis metody:  
  
**Boolean Autolooting()**  
  
Popis:  
  
**Returns True if currently checking corpse / autolooting items.**  
  
Příklad:  
  
```python  
if Autolooting():  
```  
  
### ClearTrapPouch  
  
Podpis metody:  
  
**Void ClearTrapPouch()**  
  
Popis:  
  
**Clears the items in the trap pouch agent...**  
  
Příklad:  
  
```python  
ClearTrapPouch()  
```  
  
### Counter  
  
Podpis metody:  
  
**Int32 Counter(System.String)**  
  
#### Parametry  
* name: Název agenta.  
  
Popis:  
  
**Vrátí počet daného počítadla.**  
  
Příklad:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Podpis metody:  
  
**Void Dress(System.String)**  
  
#### Parametry  
* name: Název agenta. (Volitelný)  
  
Popis:  
  
**Oblékne všechny předměty definované v agentu oblékání.**  
  
Příklad:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
Podpis metody:  
  
**Void DressConfig()**  
  
Popis:  
  
**Přidá všechny oblečené předměty do dočasného seznamu, který je po vypnutí klienta smazán.**  
  
Příklad:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
Podpis metody:  
  
**Boolean Dressing()**  
  
Popis:  
  
**Vrátí True pokud agent oblékání právě obléká nebo svléká.**  
  
Příklad:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Podpis metody:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### Parametry  
* name: Název agenta.  
* sourcecontainer: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
* destinationcontainer: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
  
Popis:  
  
**Spustí agenta organizování.**  
  
Příklad:  
  
```python  
Organizer("Organizer-1")  
```  
  
### Organizing  
  
Podpis metody:  
  
**Boolean Organizing()**  
  
Popis:  
  
**Vrátí True pokud právě běží agent organizování.**  
  
Příklad:  
  
```python  
if Organizing():  
```  
  
### SetAutoloot  
  
Podpis metody:  
  
**Void SetAutoloot(System.String)**  
  
#### Parametry  
* onoff: "on" nebo "off". (Volitelný)  
  
Popis:  
  
**Enable/Disable/Toggle the Autoloot agent**  
  
Příklad:  
  
```python  
SetAutoloot("off")  
```  
  
### SetAutolootContainer  
  
Podpis metody:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Nastaví kontejner pro autoloot agenta.**  
  
Příklad:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### SetOrganizerContainers  
  
Podpis metody:  
  
**Void SetOrganizerContainers(System.String, System.Object, System.Object)**  
  
#### Parametry  
* entryname: Název agenta.  
* sourcecontainer: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
* destinationcontainer: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
  
Popis:  
  
**Nastaví zdroj a cíl pro daný organizér**  
  
Příklad:  
  
```python  
SetOrganizerContainers("Organizer-1", "backpack", "bank")  
```  
  
### SetScavenger  
  
Podpis metody:  
  
**Void SetScavenger(System.String)**  
  
#### Parametry  
* onoff: "on" nebo "off". (Volitelný)  
  
Popis:  
  
**Enable/Disable/Toggle the Scavenger agent**  
  
Příklad:  
  
```python  
SetScavenger("off")  
```  
  
### SetTrapPouch  
  
Podpis metody:  
  
**Void SetTrapPouch(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Adds the specified item to the trap pouch agent item list...**  
  
Příklad:  
  
```python  
ClearTrapPouch()

if FindType(0xe79, -1, 'backpack'):
    Cast('Magic Trap', 'found')
    SetTrapPouch('found')  
```  
  
### SetVendorBuyAutoBuy  
  
Podpis metody:  
  
**Void SetVendorBuyAutoBuy(System.String, System.String)**  
  
#### Parametry  
* listname: Název seznamu.  
* onoff: "on" nebo "off". (Volitelný)  
  
Popis:  
  
**Zapne nebo vypne automatické nakupování od daného vendora...**  
  
Příklad:  
  
```python  
# zapnout
SetVendorBuyAutoBuy("regs", "on")
# vypnout
SetVendorBuyAutoBuy("regs", "off")
# přepne on/off
SetVendorBuyAutoBuy("regs")  
```  
  
### StopDress  
  
Podpis metody:  
  
**Void StopDress()**  
  
Popis:  
  
**Stops the dress agent is it is currently running**  
  
Příklad:  
  
```python  
StopDress()  
```  
  
### StopOrganizer  
  
Podpis metody:  
  
**Void StopOrganizer()**  
  
Popis:  
  
**Stops the organizer agent if currently running**  
  
Příklad:  
  
```python  
StopOrganizer()  
```  
  
### Undress  
  
Podpis metody:  
  
**Void Undress(System.String)**  
  
#### Parametry  
* name: Název agenta.  
  
Popis:  
  
**Svlékne všechny předměty definované v agentu oblékání.**  
  
Příklad:  
  
```python  
Undress("Dress-1")  
```  
  
### UseTrapPouch  
  
Podpis metody:  
  
**Void UseTrapPouch()**  
  
Popis:  
  
**Uses the first item in the Trap Pouch agent list...**  
  
Příklad:  
  
```python  
UseTrapPouch()  
```  
  



