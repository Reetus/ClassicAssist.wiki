# Lista Comandi per gli Script di ClassicAssist  
Generato il 20/06/2020 08:24:20  
Versione: 0.2.114.185  
Tradotto da riin4  
  
## Menu  
### CloseMenu  
  
Sintassi del comando:  
  
**Void CloseMenu(Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db.  
  
Descrizione:  
  
**Closes the specified menu id**  
  
Esempio:  
  
```python  
CloseMenu(0x1d1)  
```  
  
### InMenu  
  
Sintassi del comando:  
  
**Boolean InMenu(Int32, System.String)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db.  
* text: String value - See description for usage.  
  
Descrizione:  
  
**Returns True if the menu title or entry titles contains the given text.**  
  
Esempio:  
  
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
  
Sintassi del comando:  
  
**Boolean MenuExists(Int32)**  
  
Descrizione:  
  
**Return true if the given menu id exists.**  
  
Esempio:  
  
```python  
if MenuExists(0x1d1):  
```  
  
### ReplyMenu  
  
Sintassi del comando:  
  
**Void ReplyMenu(Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db.  
* buttonid: Gump button ID.  
* itemid: ItemID / Graphic such as  0x3db. (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Descrizione:  
  
**Sends a button reply to server menu**  
  
Esempio:  
  
```python  
ReplyMenu(0x1d0, 3, 0x2106, 0)  
```  
  
### WaitForMenu  
  
Sintassi del comando:  
  
**Boolean WaitForMenu(Int32, Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db. (Optional)  
* timeout: Timeout specified in milliseconds. (Optional)  
  
Descrizione:  
  
**Pauses until incoming menu packet is received, optional paramters of gump ID and timeout**  
  
Esempio:  
  
```python  
UseSkill('Tracking')
WaitForMenu(0x1d0, 5000)
ReplyMenu(0x1d0, 3, 0x2106, 0)
WaitForMenu(0x1d1, 5000)  
```  
  



