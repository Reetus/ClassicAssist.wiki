# Lista komend makr  
Utworzono na 21.06.2020 23:15:02  
Wersja: 0.2.115.187  
Aru (ŁCh)  
  
## Poruszanie  
### Run  
  
Sygnatura metody:  
  
**Boolean Run(System.String)**  
  
#### Parametry  
* direction: Direction, ie "West". See Also: [Direction](#Direction)  
  
Opis:  
  
**Biegnie postacią gracza w określonym kierunku. Dopuszczalne wartości: "east", "west", "north", "south".**  
  
Przykład:  
  
```python  
Run("east")  
```  
  
### SetForceWalk  
  
Sygnatura metody:  
  
**Void SetForceWalk(Boolean)**  
  
Opis:  
  
**Ustawia wymuszenie chodzenia. Dopuszczalne wartości: "True", "False".**  
  
Przykład:  
  
```python  
SetForceWalk(True)  
```  
  
### ToggleForceWalk  
  
Sygnatura metody:  
  
**Void ToggleForceWalk()**  
  
Opis:  
  
**Przełącza wymuszone chodzenie.**  
  
Przykład:  
  
```python  
ToggleForceWalk()  
```  
  
### Turn  
  
Sygnatura metody:  
  
**Void Turn(System.String)**  
  
#### Parametry  
* direction: Direction, ie "West". See Also: [Direction](#Direction)  
  
Opis:  
  
**Odwraca postać gracza w zadanym kierunku. Dopuszczalne wartości: "east", "west", "north", "south".**  
  
Przykład:  
  
```python  
Turn("east")  
```  
  
### Walk  
  
Sygnatura metody:  
  
**Boolean Walk(System.String)**  
  
#### Parametry  
* direction: Direction, ie "West".  
  
Opis:  
  
**Idzie postacią gracza w zadanym kierunku. Dopuszczalne wartości: "east", "west", "north", "south".**  
  
Przykład:  
  
```python  
Walk("east")  
```  
  



## Types  
### Direction  
* North  
* Northeast  
* East  
* Southeast  
* South  
* Southwest  
* West  
* Northwest  
* Invalid  
  
