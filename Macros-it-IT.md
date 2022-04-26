# Lista Comandi per gli Script di ClassicAssist  
Generato il 26/04/2022 06:49:05  
Versione: 0.4.400  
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
  
**Plays the specified CUO macro name**  
  
Esempio:  
  
```python  
PlayCUOMacro('Paperdoll')  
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
  



