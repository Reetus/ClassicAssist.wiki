# Seznam příkazů ClassicAssist  
Generováno na 09.05.2024 0:24:43  
Verze: 4.425.13+ec903d9ae47294d42ca94f5d8d0c3ab85e62d61c  
PoodyCZ(Dorchaide)  
  
## Kouzla  
### Cast  
  
Podpis metody:  
  
**Void Cast(System.String)**  
  
#### Parametry  
* name: Název kouzla.  
  
Popis:  
  
**Zakouzlí podle názvu kouzla a automaticky zacílí daný objekt.**  
  
Příklad:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### Cast  
  
Podpis metody:  
  
**Boolean Cast(System.String, System.Object)**  
  
#### Parametry  
* name: Název kouzla.  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
  
Popis:  
  
**Zakouzlí podle názvu kouzla a automaticky zacílí daný objekt.**  
  
Příklad:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### InterruptSpell  
  
Podpis metody:  
  
**Void InterruptSpell()**  
  
Popis:  
  
**Pokusí se přerušit kouzlení rychlým zvednutím předmětu.**  
  
Příklad:  
  
```python  
InterruptSpell()  
```  
  



