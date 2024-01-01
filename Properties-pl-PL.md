# Lista komend makr  
Utworzono na 01.01.2024 08:03:09  
Wersja: 0.4.424+a09560b3aaca8e2f31885410196f50e92c69f37e  
Aru (ŁCh)  
  
## Właściwości  
### Property  
  
Sygnatura metody:  
  
**Boolean Property(System.Object, System.String)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
* value: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
  
Opis:  
  
**Zwraca "true" jeśli dany tekst pojawi się we właściwościach przedmiotu.**  
  
Przykład:  
  
```python  
if Property("item", "Defense Chance Increase"):  
```  
  
### PropertyValue  
  
Sygnatura metody:  
  
**T PropertyValue[T](System.Object, System.String, Int32)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
* property: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
* argument: Zmianna typu integer - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Zwraca wartość danej właściwości przedmiotu. Opcjonalnym argumentem jest index właściwości.**  
  
Przykład:  
  
```python  
val = PropertyValue[int]("backpack", "Contents")  
```  
  
### WaitForProperties  
  
Sygnatura metody:  
  
**Boolean WaitForProperties(System.Object, Int32)**  
  
#### Parametry  
* obj: identyfikator lub liczba lub hex albo alias np 'self'.  
* timeout: Timeout w milisekundach.  
  
Opis:  
  
**Oczekuje na pakiet z właściwościami przedmiotu.**  
  
Przykład:  
  
```python  
WaitForProperties("backpack", 5000)  
```  
  



