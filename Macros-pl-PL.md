# Lista komend makr  
Utworzono na 10.01.2024 19:39:11  
Wersja: 4.425.6+7a4b6f1ae04ced9051fc6ba95b11b6456a824746  
Aru (ŁCh)  
  
## Makra  
### IsRunning  
  
Sygnatura metody:  
  
**Boolean IsRunning(System.String)**  
  
#### Parametry  
* name: Nazwa makra.  
  
Opis:  
  
**Zwraca True jeśli podane makro jest obecnie uruchomione**  
  
Przykład:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayCUOMacro  
  
Sygnatura metody:  
  
**Void PlayCUOMacro(System.String)**  
  
#### Parametry  
* name: Nazwa makra.  
  
Opis:  
  
**Plays the specified CUO macro name**  
  
Przykład:  
  
```python  
PlayCUOMacro('Paperdoll')  
```  
  
### PlayMacro  
  
Sygnatura metody:  
  
**Void PlayMacro(System.String, System.Object[])**  
  
#### Parametry  
* name: Nazwa makra.  
* args: Comma seperated list of parameters.  
  
Opis:  
  
**Uruchamia podane makro.**  
  
Przykład:  
  
```python  
# Play another macro

PlayMacro("beep")

# Play another macro passing parameters to it

PlayMacro("beep", 1, "moo")

# In the played macro, args[0] will be 1 and args[1] will be "moo"  
```  
  
### Replay  
  
Sygnatura metody:  
  
**Void Replay(System.Object[])**  
  
#### Parametry  
* args: Comma seperated list of parameters.  
  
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
# zatrzymanie obecnego makra
Stop()
# zatrzymanie obecnego makra z podaniem nazwy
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
  



