# Lista komend makr  
Utworzono na 18.06.2020 01:23:02  
Wersja: 0.2.112.180  
Aru (ŁCh)  
  
## Menu  
### InMenu  
  
Sygnatura metody:  
  
**Boolean InMenu(Int32, System.String)**  
  
#### Parametry  
* gumpid: ItemID / Graphic such as  0x3db.  
* text: String value - See description for usage.  
  
Opis:  
  
**Returns True if the menu title or entry titles contains the given text.**  
  
Przykład:  
  
```python  
UseSkill('Tracking')
WaitForMenu(0x1d0, 5000)
ReplyMenu(0x1d0, 3, 0x2106, 0)
# Pass False to allow the menu to be displayed
WaitForMenu(0x1d1, 5000, False)
if InMenu(0x1d1, 'Omar'):
 HeadMsg('Omar is in range', 'self')
  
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
* buttonid: Gump button ID.  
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
  
**Boolean WaitForMenu(Int32, Int32, Boolean)**  
  
#### Parametry  
* gumpid: ItemID / Graphic such as  0x3db. (Opcjonalny)  
* timeout: Timeout specified in milliseconds. (Opcjonalny)  
* filter: True/False value, see description for usage. (Opcjonalny)  
  
Opis:  
  
**Pauses until incoming menu packet is received, optional paramters of gump ID and timeout**  
  
Przykład:  
  
```python  
UseSkill('Tracking')
WaitForMenu(0x1d0, 5000)
ReplyMenu(0x1d0, 3, 0x2106, 0)
# Pass False to allow the menu to be displayed
WaitForMenu(0x1d1, 5000, False)  
```  
  



