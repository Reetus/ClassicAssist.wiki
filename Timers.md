# ClassicAssist Macro Commands  
Generated on 7/7/2024 6:12:26 AM  
Version: 4.425.15+8ee2b137429a554263e456a2b3b4250ffae649f7  
  
## Timers  
### CreateTimer  
  
Method Signature:  
  
**Void CreateTimer(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Description:  
  
**Create a new named timer.**  
  
Example:  
  
```python  
CreateTimer("shmoo")  
```  
  
### RemoveTimer  
  
Method Signature:  
  
**Void RemoveTimer(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Description:  
  
**Removes the named timer.**  
  
Example:  
  
```python  
RemoveTimer("shmoo")  
```  
  
### SetTimer  
  
Method Signature:  
  
**Void SetTimer(System.String, Int32)**  
  
#### Parameters  
* name: An entity serial in integer or hex format, or an alias string such as "self".  
* milliseconds: Integer value - See description for usage. (Optional)  
  
Description:  
  
**Set a timer value and create in case it does not exist.**  
  
Example:  
  
```python  
SetTimer("shmoo", 0)  
```  
  
### Timer  
  
Method Signature:  
  
**Int64 Timer(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Description:  
  
**Check for a named timer value.**  
  
Example:  
  
```python  
if Timer("shmoo") > 10000:  
```  
  
### TimerExists  
  
Method Signature:  
  
**Boolean TimerExists(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Description:  
  
**Returns true if the timer exists.**  
  
Example:  
  
```python  
if TimerExists("shmoo"):  
```  
  
### TimerMsg  
  
Method Signature:  
  
**Void TimerMsg(System.String)**  
  
#### Parameters  
* name: Timer name.  
  
Description:  
  
**Outputs the elapsed timer value as a SystemMessage**  
  
Example:  
  
```python  
TimerMsg("shmoo")  
```  
  



