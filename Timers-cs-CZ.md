# Seznam příkazů ClassicAssist  
Generováno na 11.08.2026 19:11:01  
Verze: 5.0.4+ad524d3b372995f64349e2905a54266f96789c1f  
PoodyCZ(Dorchaide)  
  
## Časovače  
### CreateTimer  
  
Podpis metody:  
  
**Void CreateTimer(System.String)**  
  
#### Parametry  
* name: Název časovače.  
  
Popis:  
  
**Vytvoří nový pojmenovaný časovač.**  
  
Příklad:  
  
```python  
CreateTimer("shmoo")  
```  
  
### RemoveTimer  
  
Podpis metody:  
  
**Void RemoveTimer(System.String)**  
  
#### Parametry  
* name: Název časovače.  
  
Popis:  
  
**Smaže časovač.**  
  
Příklad:  
  
```python  
RemoveTimer("shmoo")  
```  
  
### SetTimer  
  
Podpis metody:  
  
**Void SetTimer(System.String, Int32)**  
  
#### Parametry  
* name: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
* milliseconds: Číslo - viz popisek. (Volitelný)  
  
Popis:  
  
**Nastaví časovač na hodnotu, pokud neexistuje, založí nový.**  
  
Příklad:  
  
```python  
SetTimer("shmoo", 0)  
```  
  
### Timer  
  
Podpis metody:  
  
**Int64 Timer(System.String)**  
  
#### Parametry  
* name: Název časovače.  
  
Popis:  
  
**Zjistí hodnotu časovače.**  
  
Příklad:  
  
```python  
if Timer("shmoo") > 10000:  
```  
  
### TimerExists  
  
Podpis metody:  
  
**Boolean TimerExists(System.String)**  
  
#### Parametry  
* name: Název časovače.  
  
Popis:  
  
**Vrátí True pokud časovač existuje.**  
  
Příklad:  
  
```python  
if TimerExists("shmoo"):  
```  
  
### TimerMsg  
  
Podpis metody:  
  
**Void TimerMsg(System.String)**  
  
#### Parametry  
* name: Název časovače.  
  
Popis:  
  
**Vypíše uběhnutou dobu časovače jako systémovou zprávu**  
  
Příklad:  
  
```python  
TimerMsg("shmoo")  
```  
  



