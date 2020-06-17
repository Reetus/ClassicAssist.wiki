# ClassicAssist Macro Commands  
Generated on 6/17/2020 1:59:37 PM  
Version: 0.2.111.179  
  
## Menus  
### ReplyMenu  
  
Method Signature:  
  
**Void ReplyMenu(Int32, Int32, Int32, Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db.  
* buttonid: Gump button ID.  
* itemid: ItemID / Graphic such as  0x3db. (Optional)  
* hue: Item Hue or -1 for any. (Optional)  
  
Description:  
  
**Sends a button reply to server menu**  
  
Example:  
  
```python  
ReplyMenu(0xff, 0, 0xff, 0)  
```  
  
### WaitForMenu  
  
Method Signature:  
  
**Boolean WaitForMenu(Int32, Int32)**  
  
#### Parameters  
* gumpid: ItemID / Graphic such as  0x3db. (Optional)  
* timeout: Timeout specified in milliseconds. (Optional)  
  
Description:  
  
**Pauses until incoming menu packet is received, optional paramters of gump ID and timeout**  
  
Example:  
  
```python  
WaitForMenu(0xff, 5000)  
```  
  



