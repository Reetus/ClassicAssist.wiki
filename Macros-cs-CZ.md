# Seznam příkazů ClassicAssist  
Generováno na 10.11.2021 15:31:43  
Verze: 0.4.370  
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
  
### PlayMacro  
  
Podpis metody:  
  
**Void PlayMacro(System.String)**  
  
#### Parametry  
* name: Název makra.  
  
Popis:  
  
**Přehraje makro s daným názvem.**  
  
Příklad:  
  
```python  
PlayMacro("beep")  
```  
  
### Replay  
  
Podpis metody:  
  
**Void Replay()**  
  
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
  



