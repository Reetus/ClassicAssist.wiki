# Lista komend makr  
Utworzono na 09.05.2024 00:24:43  
Wersja: 4.425.13+ec903d9ae47294d42ca94f5d8d0c3ab85e62d61c  
Aru (ŁCh)  
  
## Umiejętności...  
### ActiveAbility  
  
Sygnatura metody:  
  
**Boolean ActiveAbility()**  
  
Opis:  
  
**Zwraca True jeżeli albo pierwsza albo druga umiejętność jest włączona**  
  
Przykład:  
  
```python  
if not ActiveAbility():
 SetAbility("primary", "on")  
```  
  
### ClearAbility  
  
Sygnatura metody:  
  
**Void ClearAbility()**  
  
Opis:  
  
**Wyczyść umiejętności broni
**  
  
Przykład:  
  
```python  
ClearAbility()  
```  
  
### Fly  
  
Sygnatura metody:  
  
**Void Fly()**  
  
Opis:  
  
**(Gargoyle) Zaczyna latać o ile już nie lata.**  
  
Przykład:  
  
```python  
Fly()  
```  
  
### Flying  
  
Sygnatura metody:  
  
**Boolean Flying(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Zwraca true jeśli obiekt mobile obecnie lata.**  
  
Przykład:  
  
```python  
if Flying("self"):  
```  
  
### Land  
  
Sygnatura metody:  
  
**Void Land()**  
  
Opis:  
  
**(Gargoyle) Przestaje latać jeżeli obecnie lata.**  
  
Przykład:  
  
```python  
Land()  
```  
  
### SetAbility  
  
Sygnatura metody:  
  
**Void SetAbility(System.String, System.String)**  
  
#### Parametry  
* ability: Nazwa umiejętności broni. Możliwe wartości: "primary", "secondary", "stun" or "disarm".  
* onoff: "on" lub "off". (Opcjonalny)  
  
Opis:  
  
**Ustawia broń jako "primary" lub "secondary".**  
  
Przykład:  
  
```python  
SetAbility("primary")  
```  
  



