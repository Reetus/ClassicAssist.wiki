# Seznam příkazů ClassicAssist  
Generováno na 27.10.2024 9:07:01  
Verze: 4.425.20+abc443c419d0fdb371c8b49ae1ca59f1970eaf62  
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
  



