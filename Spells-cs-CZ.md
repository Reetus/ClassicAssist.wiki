# Seznam příkazů ClassicAssist  
Generováno na 02.10.2025 5:53:25  
Verze: 4.5.6+2c50801795ee1de885a0599aef2498d87828975c  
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
  



