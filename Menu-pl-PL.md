# Lista komend makr  
Utworzono na 17.06.2020 13:59:37  
Wersja: 0.2.111.179  
Aru (ŁCh)  
  
## Menu  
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
ReplyMenu(0xff, 0, 0xff, 0)  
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
WaitForMenu(0xff, 5000)  
```  
  



