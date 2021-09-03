# Lista Comandi per gli Script di ClassicAssist  
Generato il 03/09/2021 09:04:49  
Versione: 0.4.357  
Tradotto da riin4  
  
## Journal  
### ClearJournal  
  
Sintassi del comando:  
  
**Void ClearJournal()**  
  
Descrizione:  
  
**Pulisci il Journal dal testo presente**  
  
Esempio:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Sintassi del comando:  
  
**Boolean InJournal(System.String, System.String, Int32)**  
  
Descrizione:  
  
**Cerca del testo all'interno del Journal, il tipo di font del testo è opzionale (system, nome pg..)**  
  
Esempio:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
Sintassi del comando:  
  
**System.ValueTuple`2[System.Nullable`1[System.Int32],System.String] WaitForJournal(System.Collections.Generic.IEnumerable`1[System.String], Int32, System.String)**  
  
Descrizione:  
  
**Wait up the given timeout for one of any of provided array of string to appear in journal**  
  
Esempio:  
  
```python  
(idx, text) = WaitForJournal(['sex', 'drugs'], 5000)

if idx != None:
 print "Found text '{}' at index {}".format(text, idx)
else:
 print 'None of them were found :('  
```  
  
### WaitForJournal  
  
Sintassi del comando:  
  
**Boolean WaitForJournal(System.String, Int32, System.String)**  
  
Descrizione:  
  
**Attendi per un dato ammontare di tempo che si presenti nel Journal il testo desiderato**  
  
Esempio:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  



