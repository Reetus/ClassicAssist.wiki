# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 7:23:54  
Verze: 0.5.0-develop+1277.a6aa7dba182b9a0fe7f90e4c1c97bb8f4ae88aa0  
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
  



