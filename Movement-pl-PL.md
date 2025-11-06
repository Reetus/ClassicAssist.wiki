# Lista komend makr  
Utworzono na 6.11.2025 01:30:14  
Wersja: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Aru (ŁCh)  
  
## Poruszanie  
### Follow  
  
Sygnatura metody:  
  
**Void Follow(System.Object)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'. (Opcjonalny)  
  
Opis:  
  
**Instructs ClassicUO to follow the specified alias/serial, supply no parameter to cancel**  
  
Przykład:  
  
```python  
if FindObject('enemy'):
 Follow('enemy')
 Attack('enemy')
else:
 Follow() # stop following
Pause(1000)  
```  
  
### Following  
  
Sygnatura metody:  
  
**Boolean Following()**  
  
Opis:  
  
**Returns True if currently following a target**  
  
Przykład:  
  
```python  
if not Following():
 Follow('enemy')  
```  
  
### Pathfind  
  
Sygnatura metody:  
  
**Boolean Pathfind(System.Object, Boolean, Int32)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
* checkdistance: Nie zdefiniowano - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* desireddistance: Nie zdefiniowano - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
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
  
**Boolean Pathfind(Int32, Int32, Int32, Boolean, Int32)**  
  
#### Parametry  
* x: Koordynata X.  
* y: Koordynata Y.  
* z: Koordynata Z.  
* checkdistance: Nie zdefiniowano - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* desireddistance: Nie zdefiniowano - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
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
  
### Pathfinding  
  
Sygnatura metody:  
  
**Boolean Pathfinding()**  
  
Opis:  
  
**Returns True if ClassicUO is currently pathfinding**  
  
Przykład:  
  
```python  
Pathfind('enemy')
Pause(25) # there is a delay between calling Pathfind() and Pathfinding() being True

while Pathfinding():
 Pause(50)
 
HeadMsg("die scum", "self")  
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
  
