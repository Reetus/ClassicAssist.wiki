# ClassicAssist Macro Commands  
Generated on 7/10/2020 7:49:13 PM  
Version: 0.3.6.211  
  
## Spells  
### Cast  
  
Method Signature:  
  
**Void Cast(System.String)**  
  
#### Parameters  
* name: Spell name.  
  
Description:  
  
**Cast the given named spell and automatically target given object.**  
  
Example:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### Cast  
  
Method Signature:  
  
**Boolean Cast(System.String, System.Object)**  
  
#### Parameters  
* name: Spell name.  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Description:  
  
**Cast the given named spell and automatically target given object.**  
  
Example:  
  
```python  
Cast("Recall", "runebook")  
```  
  



