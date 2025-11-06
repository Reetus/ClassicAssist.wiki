# Lista Comandi per gli Script di ClassicAssist  
Generato il 06/11/2025 01:30:13  
Versione: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Tradotto da riin4  
  
## Movimento  
### Follow  
  
Sintassi del comando:  
  
**Void Follow(System.Object)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self". (Opzionale)  
  
Descrizione:  
  
**Comanda ClassicUO di seguire uno specifico Alias o seriale, se non specifichi il parametro smette di seguire.**  
  
Esempio:  
  
```python  
if FindObject('enemy'):
 Follow('enemy')
 Attack('enemy')
else:
 Follow() # stop following
Pause(1000)  
```  
  
### Following  
  
Sintassi del comando:  
  
**Boolean Following()**  
  
Descrizione:  
  
**Riporta True se stai correntemente seguendo un target**  
  
Esempio:  
  
```python  
if not Following():
 Follow('enemy')  
```  
  
### Pathfind  
  
Sintassi del comando:  
  
**Boolean Pathfind(System.Object, Boolean, Int32)**  
  
#### Parametri  
* obj: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
* checkdistance: Non specificato: vedere la descrizione per l'utilizzo. (Opzionale)  
* desireddistance: Non specificato: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Attiva pathfind del Client alle cordinate/alias specifiche**  
  
Esempio:  
  
```python  
#Pathfind to coordinates
Pathfind(1438, 1630, 20)

#Pathfind to entity
SetEnemy(0x3c9)
Pathfind('enemy')

# Cancel pathfind in progress
Pathfind(-1)  
```  
  
### Pathfind  
  
Sintassi del comando:  
  
**Boolean Pathfind(Int32, Int32, Int32, Boolean, Int32)**  
  
#### Parametri  
* x: X Coordinate.  
* y: Y Coordinate.  
* z: Z Coordinate.  
* checkdistance: Non specificato: vedere la descrizione per l'utilizzo. (Opzionale)  
* desireddistance: Non specificato: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Attiva pathfind del Client alle cordinate/alias specifiche**  
  
Esempio:  
  
```python  
#Pathfind to coordinates
Pathfind(1438, 1630, 20)

#Pathfind to entity
SetEnemy(0x3c9)
Pathfind('enemy')

# Cancel pathfind in progress
Pathfind(-1)  
```  
  
### Pathfinding  
  
Sintassi del comando:  
  
**Boolean Pathfinding()**  
  
Descrizione:  
  
**Riporta True se stai correntemente usando pathfinding**  
  
Esempio:  
  
```python  
Pathfind('enemy')
Pause(25) # there is a delay between calling Pathfind() and Pathfinding() being True

while Pathfinding():
 Pause(50)
 
HeadMsg("die scum", "self")  
```  
  
### Run  
  
Sintassi del comando:  
  
**Boolean Run(System.String)**  
  
#### Parametri  
* direction: Direzione. Per esempio "West". Guarda anche: [Direction](#Direction)  
  
Descrizione:  
  
**Corri nella direzione desiderata**  
  
Esempio:  
  
```python  
Run("east")  
```  
  
### SetForceWalk  
  
Sintassi del comando:  
  
**Void SetForceWalk(Boolean)**  
  
Descrizione:  
  
**Imposta Camminata Forzata (True o False)**  
  
Esempio:  
  
```python  
SetForceWalk(True)  
```  
  
### ToggleForceWalk  
  
Sintassi del comando:  
  
**Void ToggleForceWalk()**  
  
Descrizione:  
  
**Abilita/Disabilita Camminata Forzata**  
  
Esempio:  
  
```python  
ToggleForceWalk()  
```  
  
### Turn  
  
Sintassi del comando:  
  
**Void Turn(System.String)**  
  
#### Parametri  
* direction: Direzione. Per esempio "West". Guarda anche: [Direction](#Direction)  
  
Descrizione:  
  
**Girati nella direzione desiderata**  
  
Esempio:  
  
```python  
Turn("east")  
```  
  
### Walk  
  
Sintassi del comando:  
  
**Boolean Walk(System.String)**  
  
#### Parametri  
* direction: Direzione. Per esempio "West".  
  
Descrizione:  
  
**Cammina nella direzione desiderata**  
  
Esempio:  
  
```python  
Walk("east")  
```  
  



## Tipi  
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
  
