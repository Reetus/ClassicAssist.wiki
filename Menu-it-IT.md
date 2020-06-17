# Lista Comandi per gli Script di ClassicAssist  
Generato il 17/06/2020 13:59:37  
Versione: 0.2.111.179  
Tradotto da riin4  
  
## Menu  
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
ReplyMenu(0xff, 0, 0xff, 0)  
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
WaitForMenu(0xff, 5000)  
```  
  



