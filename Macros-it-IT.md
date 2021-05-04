# Lista Comandi per gli Script di ClassicAssist  
Generato il 04/05/2021 14:37:35  
Versione: 0.3.304.326  
Tradotto da riin4  
  
## Scripts  
### IsRunning  
  
Sintassi del comando:  
  
**Boolean IsRunning(System.String)**  
  
#### Parametri  
* name: Nome Script.  
  
Descrizione:  
  
**Returns True if the specified macro name is currently running**  
  
Esempio:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayMacro  
  
Sintassi del comando:  
  
**Void PlayMacro(System.String)**  
  
#### Parametri  
* name: Nome Script.  
  
Descrizione:  
  
**Avvia lo Script desiderato**  
  
Esempio:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
Sintassi del comando:  
  
**Void Replay()**  
  
Descrizione:  
  
**Ripeti lo Script corrente**  
  
Esempio:  
  
```python  
Replay()  
```  
  
### Stop  
  
Sintassi del comando:  
  
**Void Stop(System.String)**  
  
#### Parametri  
* name: Nome Script. (Opzionale)  
  
Descrizione:  
  
**Ferma lo Script corrente**  
  
Esempio:  
  
```python  
# Stop the current macro
Stop()
# Stop a macro by name
Stop("Background Macro")  
```  
  
### StopAll  
  
Sintassi del comando:  
  
**Void StopAll()**  
  
Descrizione:  
  
**Ferma tutti gli scripts, compresi quelli in background**  
  
Esempio:  
  
```python  
StopAll()  
```  
  



