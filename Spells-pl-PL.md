# Lista komend makr  
Utworzono na 6.11.2025 01:30:34  
Wersja: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Aru (ŁCh)  
  
## Czary  
### Cast  
  
Sygnatura metody:  
  
**Boolean Cast(System.String, System.Object)**  
  
#### Parametry  
* name: Nazwa czaru.  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Używa wybrany czas i automatycznie ustawia na cel wybrany obiekt.**  
  
Przykład:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### Cast  
  
Sygnatura metody:  
  
**Void Cast(System.String)**  
  
#### Parametry  
* name: Nazwa czaru.  
  
Opis:  
  
**Używa wybrany czas i automatycznie ustawia na cel wybrany obiekt.**  
  
Przykład:  
  
```python  
Cast("Recall", "runebook")  
```  
  
### InterruptSpell  
  
Sygnatura metody:  
  
**Void InterruptSpell()**  
  
Opis:  
  
**Próbuje przerwać rzucanie czaru poprzez chwilowe podniesienie przedmiotu.**  
  
Przykład:  
  
```python  
InterruptSpell()  
```  
  



