# Lista komend makr  
Utworzono na 22.05.2024 03:25:44  
Wersja: 4.425.14+02b955c5531d2f6dd7293c86530c03ee445a23e7  
Aru (ŁCh)  
  
## Dziennik  
### ClearJournal  
  
Sygnatura metody:  
  
**Void ClearJournal()**  
  
Opis:  
  
**Wyczyść dziennik. (Nie powoduje wyczyszczenia dziennika widocznego w grze, ale jego kopię w Classic Assist).**  
  
Przykład:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Sygnatura metody:  
  
**Boolean InJournal(System.String, System.String, Int32, Int32)**  
  
#### Parametry  
* text: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
* author: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* hue: Kolor przedmiotu (-1 jeśli jakikolwiek). (Opcjonalny)  
* timeout: Timeout w milisekundach. (Opcjonalny)  
  
Opis:  
  
**Sprawdź czy podany tekst występuje w dzienniku. Opcjonalnie można podać źródło wpisu do dziennika.**  
  
Przykład:  
  
```python  
if InJournal("town guards", "system"):  
```  
  
### WaitForJournal  
  
Sygnatura metody:  
  
**Boolean WaitForJournal(System.String, Int32, System.String, Int32)**  
  
#### Parametry  
* text: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
* timeout: Timeout w milisekundach.  
* author: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* hue: Kolor przedmiotu (-1 jeśli jakikolwiek). (Opcjonalny)  
  
Opis:  
  
**Czeka określoną ilość czasu aż pojawi się szukany tekst w dzienniku.**  
  
Przykład:  
  
```python  
if WaitForJournal("town guards", 5000, "system"):  
```  
  
### WaitForJournal  
  
Sygnatura metody:  
  
**System.ValueTuple`2[System.Nullable`1[System.Int32],System.String] WaitForJournal(System.Collections.Generic.IEnumerable`1[System.String], Int32, System.String)**  
  
#### Parametry  
* entries: lista stringów.  
* timeout: Timeout w milisekundach.  
* author: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Wait up the given timeout for one of any of provided array of string to appear in journal**  
  
Przykład:  
  
```python  
(idx, text) = WaitForJournal(['sex', 'drugs'], 5000)

if idx != None:
 print "Found text '{}' at index {}".format(text, idx)
else:
 print 'None of them were found :('  
```  
  



