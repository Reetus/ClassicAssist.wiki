# Lista komend makr  
Utworzono na 20.08.2021 23:40:14  
Wersja: 0.4.347  
Aru (ŁCh)  
  
## Poruszanie  
### Pathfind  
  
Sygnatura metody:  
  
**Void Pathfind(Int32, Int32, Int32)**  
  
#### Parametry  
* x: Koordynata X.  
* y: Koordynata Y.  
* z: Koordynata Z.  
  
Opis:  
  
**Prosi klienta, żeby wyszukał drogę do podanych koordynatów / przedmiotu**  
  
Przykład:  
  
```python  
#Znajdywanie drogi do koordynat
Pathfind(1438, 1630, 20)

#Znajdywanie drogi do postaci
SetEnemy(0x3c9)
Pathfind('enemy')  
```  
  
### Pathfind  
  
Sygnatura metody:  
  
**Void Pathfind(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
  
Opis:  
  
**Prosi klienta, żeby wyszukał drogę do podanych koordynatów / przedmiotu**  
  
Przykład:  
  
```python  
#Znajdywanie drogi do koordynat
Pathfind(1438, 1630, 20)

#Znajdywanie drogi do postaci
SetEnemy(0x3c9)
Pathfind('enemy')  
```  
  
### Run  
  
Sygnatura metody:  
  
**Boolean Run(System.String)**  
  
#### Parametry  
* direction: Kierunek, np. "West". Zobacz też: [Direction](#Direction)  
  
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
* direction: Kierunek, np. "West". Zobacz też: [Direction](#Direction)  
  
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
* direction: Kierunek, np. "West".  
  
Opis:  
  
**Idzie postacią gracza w zadanym kierunku. Dopuszczalne wartości: "east", "west", "north", "south".**  
  
Przykład:  
  
```python  
Walk("east")  
```  
  



## Typy  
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
  
