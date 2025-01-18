# Lista Comandi per gli Script di ClassicAssist  
Generato il 18/01/2025 03:21:04  
Versione: 4.5.2+34d763f0a18c9ee04f9d0c1ef773f33fe21314b5  
Tradotto da riin4  
  
## Scripts  
### IsRunning  
  
Sintassi del comando:  
  
**Boolean IsRunning(System.String)**  
  
#### Parametri  
* name: Nome Script.  
  
Descrizione:  
  
**Risponde True se lo script scelto è in corso**  
  
Esempio:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayCUOMacro  
  
Sintassi del comando:  
  
**Void PlayCUOMacro(System.String)**  
  
#### Parametri  
* name: Nome Script.  
  
Descrizione:  
  
**Avvia una macro specifica di ClassicUO**  
  
Esempio:  
  
```python  
PlayCUOMacro('Paperdoll')  
```  
  
### PlayMacro  
  
Sintassi del comando:  
  
**Void PlayMacro(System.String, System.Object[])**  
  
#### Parametri  
* name: Nome Script.  
* args: Comma seperated list of parameters.  
  
Descrizione:  
  
**Avvia lo Script desiderato**  
  
Esempio:  
  
```python  
# Play another macro

PlayMacro("beep")

# Play another macro passing parameters to it

PlayMacro("beep", 1, "moo")

# In the played macro, args[0] will be 1 and args[1] will be "moo"  
```  
  
### Replay  
  
Sintassi del comando:  
  
**Void Replay(System.Object[])**  
  
#### Parametri  
* args: Comma seperated list of parameters.  
  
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
  



