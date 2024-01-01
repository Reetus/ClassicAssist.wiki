# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 7:23:54  
Verze: 0.5.0-develop+1277.a6aa7dba182b9a0fe7f90e4c1c97bb8f4ae88aa0  
PoodyCZ(Dorchaide)  
  
## Deník  
### ClearJournal  
  
Podpis metody:  
  
**Void ClearJournal()**  
  
Popis:  
  
**Vymaže všechen text deníku z paměti.**  
  
Příklad:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Podpis metody:  
  
**Boolean InJournal(System.String, System.String, Int32, Int32)**  
  
#### Parametry  
* text: Řetězec - viz popisek.  
* author: Řetězec - viz popisek. (Volitelný)  
* hue: Barva předmětu nebo -1 pro libovolnou. (Volitelný)  
* timeout: Časový limit v milisekundách. (Volitelný)  
  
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
  



