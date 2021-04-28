# ClassicAssist Macro Commands  
Generated on 4/28/2021 7:58:14 AM  
Version: 0.3.298.320  
  
## Macros  
### IsRunning  
  
Method Signature:  
  
**Boolean IsRunning(System.String)**  
  
#### Parameters  
* name: Macro name.  
  
Description:  
  
**Returns True if the specified macro name is currently running**  
  
Example:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayMacro  
  
Method Signature:  
  
**Void PlayMacro(System.String)**  
  
#### Parameters  
* name: Macro name.  
  
Description:  
  
**Plays the given macro name.**  
  
Example:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
Method Signature:  
  
**Void Replay()**  
  
Description:  
  
**Replay the current macro**  
  
Example:  
  
```python  
Replay()  
```  
  
### Stop  
  
Method Signature:  
  
**Void Stop(System.String)**  
  
#### Parameters  
* name: Macro name. (Optional)  
  
Description:  
  
**Stops the current macro.**  
  
Example:  
  
```python  
# Stop the current macro
Stop()
# Stop a macro by name
Stop("Background Macro")  
```  
  
### StopAll  
  
Method Signature:  
  
**Void StopAll()**  
  
Description:  
  
**Stops all running macros including background macros.**  
  
Example:  
  
```python  
StopAll()  
```  
  



