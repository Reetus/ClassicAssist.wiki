# Lista Comandi per gli Script di ClassicAssist  
Generato il 01/01/2024 09:45:01  
Versione: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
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
  



