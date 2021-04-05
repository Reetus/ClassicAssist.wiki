# Lista komend makr  
Utworzono na 05.04.2021 13:50:32  
Wersja: 0.3.275.309  
Aru (ŁCh)  
  
## Makra  
### IsRunning  
  
Sygnatura metody:  
  
**Boolean IsRunning(System.String)**  
  
#### Parametry  
* name: Nazwa makra.  
  
Opis:  
  
**Returns True if the specified macro name is currently running**  
  
Przykład:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayMacro  
  
Sygnatura metody:  
  
**Void PlayMacro(System.String)**  
  
#### Parametry  
* name: Nazwa makra.  
  
Opis:  
  
**Uruchamia podane makro.**  
  
Przykład:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
Sygnatura metody:  
  
**Void Replay()**  
  
Opis:  
  
**Odgrywa ponownie obecne makro.**  
  
Przykład:  
  
```python  
Replay()  
```  
  
### Stop  
  
Sygnatura metody:  
  
**Void Stop(System.String)**  
  
#### Parametry  
* name: Nazwa makra. (Opcjonalny)  
  
Opis:  
  
**Zatrzymuje obecne makro.**  
  
Przykład:  
  
```python  
# Stop the current macro
Stop()
# Stop a macro by name
Stop("Background Macro")  
```  
  
### StopAll  
  
Sygnatura metody:  
  
**Void StopAll()**  
  
Opis:  
  
**Zatrzymuje wszystkie makra włącznie z tymi działającymi w tle.**  
  
Przykład:  
  
```python  
StopAll()  
```  
  



