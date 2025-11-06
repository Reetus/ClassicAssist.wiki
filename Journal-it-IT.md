# Lista Comandi per gli Script di ClassicAssist  
Generato il 06/11/2025 01:30:34  
Versione: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Tradotto da riin4  
  
## Journal  
### ClearJournal  
  
Sintassi del comando:  
  
**Void ClearJournal(System.String)**  
  
#### Parametri  
* buffer: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Pulisci il Journal dal testo presente**  
  
Esempio:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Sintassi del comando:  
  
**Boolean InJournal(System.String, System.String, Int32, Int32, System.String)**  
  
#### Parametri  
* text: Valore stringa: vedere la descrizione per l'utilizzo.  
* author: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
* hue: ID colore oggetto o -1 per tutti. (Opzionale)  
* timeout: Timeout specificato in millisecondi. (Opzionale)  
* buffer: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Cerca del testo all'interno del Journal, il tipo di font del testo è opzionale (system, nome pg..)**  
  
Esempio:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
Sintassi del comando:  
  
**Boolean WaitForJournal(System.String, Int32, System.String, Int32)**  
  
#### Parametri  
* text: Valore stringa: vedere la descrizione per l'utilizzo.  
* timeout: Timeout specificato in millisecondi.  
* author: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
* hue: ID colore oggetto o -1 per tutti. (Opzionale)  
  
Descrizione:  
  
**Attendi per un dato ammontare di tempo che si presenti nel Journal il testo desiderato**  
  
Esempio:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  
### WaitForJournal  
  
Sintassi del comando:  
  
**System.ValueTuple`2[System.Nullable`1[System.Int32],System.String] WaitForJournal(System.Collections.Generic.IEnumerable`1[System.String], Int32, System.String)**  
  
#### Parametri  
* entries: An array of strings.  
* timeout: Timeout specificato in millisecondi.  
* author: Valore stringa: vedere la descrizione per l'utilizzo. (Opzionale)  
  
Descrizione:  
  
**Attendi por un determinato ammontare di tempo che appaia del testo desiderato nel journal**  
  
Esempio:  
  
```python  
(idx, text) = WaitForJournal(['sex', 'drugs'], 5000)

if idx != None:
 print "Found text '{}' at index {}".format(text, idx)
else:
 print 'None of them were found :('  
```  
  



