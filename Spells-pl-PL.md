# Lista komend makr  
Utworzono na 01.01.2024 07:23:54  
Wersja: 0.5.0-develop+1277.a6aa7dba182b9a0fe7f90e4c1c97bb8f4ae88aa0  
Aru (ŁCh)  
  
## Czary  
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
  
### InterruptSpell  
  
Sygnatura metody:  
  
**Void InterruptSpell()**  
  
Opis:  
  
**Próbuje przerwać rzucanie czaru poprzez chwilowe podniesienie przedmiotu.**  
  
Przykład:  
  
```python  
InterruptSpell()  
```  
  



