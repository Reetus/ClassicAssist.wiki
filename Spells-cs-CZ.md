# Seznam příkazů ClassicAssist  
Generováno na 22.05.2024 3:25:44  
Verze: 4.425.14+02b955c5531d2f6dd7293c86530c03ee445a23e7  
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
  



