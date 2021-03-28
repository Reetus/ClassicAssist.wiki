# Lista komend makr  
Utworzono na 28.03.2021 13:56:57  
Wersja: 0.3.267.304  
Aru (ŁCh)  
  
## Makra  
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
* name: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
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
  



