# Lista komend makr  
Utworzono na 11.10.2026 19:51:01  
Wersja: 5.0.6+96f220b408dc395962286743be8b64f80ce2fd9a  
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
  



