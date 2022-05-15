# ClassicAssist Macro Commands  
Generated on 5/15/2022 12:53:30 PM  
Version: 0.4.404  
  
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
  
### PlayCUOMacro  
  
Method Signature:  
  
**Void PlayCUOMacro(System.String)**  
  
#### Parameters  
* name: Macro name.  
  
Description:  
  
**Plays the specified CUO macro name**  
  
Example:  
  
```python  
PlayCUOMacro('Paperdoll')  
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
  



