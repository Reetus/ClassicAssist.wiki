# Seznam příkazů ClassicAssist  
Generováno na 06.11.2025 1:30:14  
Verze: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
PoodyCZ(Dorchaide)  
  
## Pohyb  
### Follow  
  
Podpis metody:  
  
**Void Follow(System.Object)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self". (Volitelný)  
  
Popis:  
  
**CUO začne následovat daný alias/serial, volání bez parametru sledování ukončí**  
  
Příklad:  
  
```python  
if FindObject('enemy'):
 Follow('enemy')
 Attack('enemy')
else:
 Follow() # stop following
Pause(1000)  
```  
  
### Following  
  
Podpis metody:  
  
**Boolean Following()**  
  
Popis:  
  
**Vrátí True pokud následuješ cíl**  
  
Příklad:  
  
```python  
if not Following():
 Follow('enemy')  
```  
  
### Pathfind  
  
Podpis metody:  
  
**Boolean Pathfind(Int32, Int32, Int32, Boolean, Int32)**  
  
#### Parametry  
* x: Souřadnice X.  
* y: Souřadnice Y.  
* z: Souřadnice Z.  
* checkdistance: Nespecifikováno - viz popisek. (Volitelný)  
* desireddistance: Nespecifikováno - viz popisek. (Volitelný)  
  
Popis:  
  
**Vyžádá klienta, aby našel cestu na dané souřadnice / k objektu.**  
  
Příklad:  
  
```python  
#Hledání cesty na souřadnice
Pathfind(1438, 1630, 20)

#Hledání cesty k postavě
SetEnemy(0x3c9)
Pathfind('enemy')  
```  
  
### Pathfind  
  
Podpis metody:  
  
**Boolean Pathfind(System.Object, Boolean, Int32)**  
  
#### Parametry  
* obj: Serial entinty jako číslo nebo hex, nebo alias jako např. "self".  
* checkdistance: Nespecifikováno - viz popisek. (Volitelný)  
* desireddistance: Nespecifikováno - viz popisek. (Volitelný)  
  
Popis:  
  
**Vyžádá klienta, aby našel cestu na dané souřadnice / k objektu.**  
  
Příklad:  
  
```python  
#Hledání cesty na souřadnice
Pathfind(1438, 1630, 20)

#Hledání cesty k postavě
SetEnemy(0x3c9)
Pathfind('enemy')  
```  
  
### Pathfinding  
  
Podpis metody:  
  
**Boolean Pathfinding()**  
  
Popis:  
  
**Vrátí True pokud CUO právě hledá cestu (Pathfinding)**  
  
Příklad:  
  
```python  
Pathfind('enemy')
Pause(25) # Je tu odezva mezi začátkem pathfindingu a tím že Pathfinding() vrátí True

while Pathfinding():
 Pause(50)
 
HeadMsg("Zemři bídný červe", "self")  
```  
  
### Run  
  
Podpis metody:  
  
**Boolean Run(System.String)**  
  
#### Parametry  
* direction: Směr, např. "West". Viz také: [Direction](#Direction)  
  
Popis:  
  
**Postava vyběhne daným směrem.**  
  
Příklad:  
  
```python  
Run("east")  
```  
  
### SetForceWalk  
  
Podpis metody:  
  
**Void SetForceWalk(Boolean)**  
  
Popis:  
  
**Nastaví vynucení běhu, True nebo False**  
  
Příklad:  
  
```python  
SetForceWalk(True)  
```  
  
### ToggleForceWalk  
  
Podpis metody:  
  
**Void ToggleForceWalk()**  
  
Popis:  
  
**Přepne vynucení běhu**  
  
Příklad:  
  
```python  
ToggleForceWalk()  
```  
  
### Turn  
  
Podpis metody:  
  
**Void Turn(System.String)**  
  
#### Parametry  
* direction: Směr, např. "West". Viz také: [Direction](#Direction)  
  
Popis:  
  
**Otočí postavu daným směrem.**  
  
Příklad:  
  
```python  
Turn("east")  
```  
  
### Walk  
  
Podpis metody:  
  
**Boolean Walk(System.String)**  
  
#### Parametry  
* direction: Směr, např. "West".  
  
Popis:  
  
**Postava vyjde daným směrem.**  
  
Příklad:  
  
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
  
