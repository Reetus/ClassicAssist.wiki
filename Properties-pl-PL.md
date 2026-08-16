# Lista komend makr  
Utworzono na 16.08.2026 02:16:09  
Wersja: 5.0.5+5852c74137fdcbe6c5d9c398da781fe3b59d85ac  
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
  



