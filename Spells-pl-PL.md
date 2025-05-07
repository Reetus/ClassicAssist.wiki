# Lista komend makr  
Utworzono na 07.05.2025 14:43:33  
Wersja: 4.5.4+dbfbbc8ea5b833a0bcd4d78267e45c252f45ed42  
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
  



