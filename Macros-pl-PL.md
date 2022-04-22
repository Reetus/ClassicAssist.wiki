# Lista komend makr  
Utworzono na 22.04.2022 03:09:33  
Wersja: 0.4.398  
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
  



