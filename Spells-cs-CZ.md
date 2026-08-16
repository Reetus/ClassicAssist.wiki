# Seznam příkazů ClassicAssist  
Generováno na 16.08.2026 2:17:28  
Verze: 5.0.5+5852c74137fdcbe6c5d9c398da781fe3b59d85ac  
PoodyCZ(Dorchaide)  
  
## Kouzla  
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
  
### InterruptSpell  
  
Podpis metody:  
  
**Void InterruptSpell()**  
  
Popis:  
  
**Pokusí se přerušit kouzlení rychlým zvednutím předmětu.**  
  
Příklad:  
  
```python  
InterruptSpell()  
```  
  



