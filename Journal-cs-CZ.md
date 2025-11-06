# Seznam příkazů ClassicAssist  
Generováno na 06.11.2025 1:30:34  
Verze: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
PoodyCZ(Dorchaide)  
  
## Deník  
### ClearJournal  
  
Podpis metody:  
  
**Void ClearJournal(System.String)**  
  
#### Parametry  
* buffer: Řetězec - viz popisek. (Volitelný)  
  
Popis:  
  
**Vymaže všechen text deníku z paměti.**  
  
Příklad:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Podpis metody:  
  
**Boolean InJournal(System.String, System.String, Int32, Int32, System.String)**  
  
#### Parametry  
* text: Řetězec - viz popisek.  
* author: Řetězec - viz popisek. (Volitelný)  
* hue: Barva předmětu nebo -1 pro libovolnou. (Volitelný)  
* timeout: Časový limit v milisekundách. (Volitelný)  
* buffer: Řetězec - viz popisek. (Volitelný)  
  
Popis:  
  
**Zkontroluje řetězec v deníku, volitelně i název zdroje.**  
  
Příklad:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
Podpis metody:  
  
**System.ValueTuple`2[System.Nullable`1[System.Int32],System.String] WaitForJournal(System.Collections.Generic.IEnumerable`1[System.String], Int32, System.String)**  
  
#### Parametry  
* entries: Seznam řetězců.  
* timeout: Časový limit v milisekundách.  
* author: Řetězec - viz popisek. (Volitelný)  
  
Popis:  
  
**Vyčkat až se jeden nebo více z daných řetězců objeví v deníku nebo max timeout**  
  
Příklad:  
  
```python  
(idx, text) = WaitForJournal(['sex', 'drugs'], 5000)

if idx != None:
 print "Found text '{}' at index {}".format(text, idx)
else:
 print 'None of them were found :('  
```  
  
### WaitForJournal  
  
Podpis metody:  
  
**Boolean WaitForJournal(System.String, Int32, System.String, Int32)**  
  
#### Parametry  
* text: Řetězec - viz popisek.  
* timeout: Časový limit v milisekundách.  
* author: Řetězec - viz popisek. (Volitelný)  
* hue: Barva předmětu nebo -1 pro libovolnou. (Volitelný)  
  
Popis:  
  
**Pozastaví skript na danou dobu nebo dokud se neobjeví daný řetězec.**  
  
Příklad:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  



