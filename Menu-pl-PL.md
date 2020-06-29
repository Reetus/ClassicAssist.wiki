# Lista komend makr  
Utworzono na 29.06.2020 20:59:29  
Wersja: 0.2.123.195  
Aru (ŁCh)  
  
## Menu  
### CloseMenu  
  
Sygnatura metody:  
  
**Void CloseMenu(Int32)**  
  
#### Parametry  
* gumpid: ItemID / Graphic such as  0x3db.  
  
Opis:  
  
**Closes the specified menu id**  
  
Przykład:  
  
```python  
CloseMenu(0x1d1)  
```  
  
### InMenu  
  
Sygnatura metody:  
  
**Boolean InMenu(Int32, System.String)**  
  
#### Parametry  
* gumpid: ItemID / Graphic such as  0x3db.  
* text: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
  
Opis:  
  
**Returns True if the menu title or entry titles contains the given text.**  
  
Przykład:  
  
```python  
UseSkill('Tracking')
WaitForMenu(0x1d0, 5000)
ReplyMenu(0x1d0, 3, 0x2106, 0)
WaitForMenu(0x1d1, 5000)
if InMenu(0x1d1, 'Omar'):
 HeadMsg('Omar is in range', 'self')
CloseMenu(0x1d1)  
```  
  
### MenuExists  
  
Sygnatura metody:  
  
**Boolean MenuExists(Int32)**  
  
Opis:  
  
**Return true if the given menu id exists.**  
  
Przykład:  
  
```python  
if MenuExists(0x1d1):  
```  
  
### ReplyMenu  
  
Sygnatura metody:  
  
**Void ReplyMenu(Int32, Int32, Int32, Int32)**  
  
#### Parametry  
* gumpid: ItemID / Graphic such as  0x3db.  
* buttonid: ID przycisku Gump.  
* itemid: ItemID / Graphic such as  0x3db. (Opcjonalny)  
* hue: Item Hue or -1 for any. (Opcjonalny)  
  
Opis:  
  
**Sends a button reply to server menu**  
  
Przykład:  
  
```python  
ReplyMenu(0x1d0, 3, 0x2106, 0)  
```  
  
### WaitForMenu  
  
Sygnatura metody:  
  
**Boolean WaitForMenu(Int32, Int32)**  
  
#### Parametry  
* gumpid: ItemID / Graphic such as  0x3db. (Opcjonalny)  
* timeout: Timeout specified in milliseconds. (Opcjonalny)  
  
Opis:  
  
**Pauses until incoming menu packet is received, optional paramters of gump ID and timeout**  
  
Przykład:  
  
```python  
UseSkill('Tracking')
WaitForMenu(0x1d0, 5000)
ReplyMenu(0x1d0, 3, 0x2106, 0)
WaitForMenu(0x1d1, 5000)  
```  
  



