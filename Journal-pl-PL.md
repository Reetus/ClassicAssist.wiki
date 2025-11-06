# Lista komend makr  
Utworzono na 6.11.2025 01:30:34  
Wersja: 4.500.1+caef4152379b9d2d54089cfe4fb7fe02fa3f2184  
Aru (ŁCh)  
  
## Dziennik  
### ClearJournal  
  
Sygnatura metody:  
  
**Void ClearJournal(System.String)**  
  
#### Parametry  
* buffer: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Wyczyść dziennik. (Nie powoduje wyczyszczenia dziennika widocznego w grze, ale jego kopię w Classic Assist).**  
  
Przykład:  
  
```python  
ClearJournal()  
```  
  
### InJournal  
  
Sygnatura metody:  
  
**Boolean InJournal(System.String, System.String, Int32, Int32, System.String)**  
  
#### Parametry  
* text: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
* author: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* hue: Kolor przedmiotu (-1 jeśli jakikolwiek). (Opcjonalny)  
* timeout: Timeout w milisekundach. (Opcjonalny)  
* buffer: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Sprawdź czy podany tekst występuje w dzienniku. Opcjonalnie można podać źródło wpisu do dziennika.**  
  
Przykład:  
  
```python  
if InJournal("town guards", "system"):  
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
  



