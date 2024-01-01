# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 9:15:54  
Verze: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
PoodyCZ(Dorchaide)  
  
## Makra  
### IsRunning  
  
Podpis metody:  
  
**Boolean IsRunning(System.String)**  
  
#### Parametry  
* name: Název makra.  
  
Popis:  
  
**Vrátí True pokud dané makro běží**  
  
Příklad:  
  
```python  
if IsRunning('macro'):  
```  
  
### PlayCUOMacro  
  
Podpis metody:  
  
**Void PlayCUOMacro(System.String)**  
  
#### Parametry  
* name: Název makra.  
  
Popis:  
  
**Plays the specified CUO macro name**  
  
Příklad:  
  
```python  
PlayCUOMacro('Paperdoll')  
```  
  
### PlayMacro  
  
Podpis metody:  
  
**Void PlayMacro(System.String, System.Object[])**  
  
#### Parametry  
* name: Název makra.  
* args: Comma seperated list of parameters.  
  
Popis:  
  
**Přehraje makro s daným názvem.**  
  
Příklad:  
  
```python  
# Play another macro

PlayMacro("beep")

# Play another macro passing parameters to it

PlayMacro("beep", 1, "moo")

# In the played macro, args[0] will be 1 and args[1] will be "moo"  
```  
  
### Replay  
  
Podpis metody:  
  
**Void Replay(System.Object[])**  
  
#### Parametry  
* args: Comma seperated list of parameters.  
  
Popis:  
  
**Zopakuje aktuální makro.**  
  
Příklad:  
  
```python  
Replay()  
```  
  
### Stop  
  
Podpis metody:  
  
**Void Stop(System.String)**  
  
#### Parametry  
* name: Název makra. (Volitelný)  
  
Popis:  
  
**Zastaví aktuální makro.**  
  
Příklad:  
  
```python  
# Zastaví běžící makro
Stop()
# Zastaví makro podle jména
Stop("Background Macro")  
```  
  
### StopAll  
  
Podpis metody:  
  
**Void StopAll()**  
  
Popis:  
  
**Zastaví všechna běžící makra, včetně těch na pozadí.**  
  
Příklad:  
  
```python  
StopAll()  
```  
  



