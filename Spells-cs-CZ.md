# Seznam příkazů ClassicAssist  
Generováno na 08.09.2025 3:38:40  
Verze: 4.5.5+9dcdae3abb08234cd395dd7f71acedb1f8f08c62  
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
  



