# Seznam příkazů ClassicAssist  
Generováno na 02.09.2024 22:46:13  
Verze: 4.425.19+0c26057dbb7e7e285dbbb7378d1639f9d9112e29  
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
  



