# Lista Comandi per gli Script di ClassicAssist  
Generato il 02/07/2020 20:37:51  
Versione: 0.2.126.200  
Tradotto da riin4  
  
## Scripts  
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
* name: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
  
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
  
**Stops all running macros including background macros.**  
  
Esempio:  
  
```python  
StopAll()  
```  
  



