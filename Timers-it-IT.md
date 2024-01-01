# Lista Comandi per gli Script di ClassicAssist  
Generato il 01/01/2024 09:15:54  
Versione: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
Tradotto da riin4  
  
## Timers  
### CreateTimer  
  
Sintassi del comando:  
  
**Void CreateTimer(System.String)**  
  
#### Parametri  
* name: Nome Timer.  
  
Descrizione:  
  
**Crea un timer**  
  
Esempio:  
  
```python  
CreateTimer("shmoo")  
```  
  
### RemoveTimer  
  
Sintassi del comando:  
  
**Void RemoveTimer(System.String)**  
  
#### Parametri  
* name: Nome Timer.  
  
Descrizione:  
  
**Rimuovi un timer**  
  
Esempio:  
  
```python  
RemoveTimer("shmoo")  
```  
  
### SetTimer  
  
Sintassi del comando:  
  
**Void SetTimer(System.String, Int32)**  
  
#### Parametri  
* name: Un'entità seriale in formato intero o esadecimale o una stringa alias come "self".  
* milliseconds: Valore intero: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Imposta il valore di un timer (millisecondi)**  
  
Esempio:  
  
```python  
SetTimer("shmoo", 0)  
```  
  
### Timer  
  
Sintassi del comando:  
  
**Int64 Timer(System.String)**  
  
#### Parametri  
* name: Nome Timer.  
  
Descrizione:  
  
**Riporta il valore di un timer (millisecondi)**  
  
Esempio:  
  
```python  
if Timer("shmoo") > 10000:  
```  
  
### TimerExists  
  
Sintassi del comando:  
  
**Boolean TimerExists(System.String)**  
  
#### Parametri  
* name: Nome Timer.  
  
Descrizione:  
  
**Riporta se un timer esiste**  
  
Esempio:  
  
```python  
if TimerExists("shmoo"):  
```  
  
### TimerMsg  
  
Sintassi del comando:  
  
**Void TimerMsg(System.String)**  
  
#### Parametri  
* name: Nome Timer.  
  
Descrizione:  
  
**Mostra il valore di un timer come messaggio di sistema**  
  
Esempio:  
  
```python  
TimerMsg("shmoo")  
```  
  



