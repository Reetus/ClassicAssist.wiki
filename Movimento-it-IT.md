# Lista Comandi per gli Script di ClassicAssist  
Generato il 02/07/2020 03:50:23  
Versione: 0.2.126.198  
Tradotto da riin4  
  
## Movimento  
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
  
