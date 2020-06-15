# Lista komend makr  
Utworzono na 15.06.2020 07:24:57  
Wersja: 0.2.109.178  
Aru (ŁCh)  
  
## Listy  
### ClearList  
  
Sygnatura metody:  
  
**Void ClearList(System.String)**  
  
#### Parametry  
* listname: List name.  
  
Opis:  
  
**Czyści elementy listy.**  
  
Przykład:  
  
```python  
ClearList("list")  
```  
  
### CreateList  
  
Sygnatura metody:  
  
**Void CreateList(System.String)**  
  
#### Parametry  
* listname: List name.  
  
Opis:  
  
**Tworzy liste o podanej nazwie. Jeśli taka lista istnieje - jest nadpisywana.**  
  
Przykład:  
  
```python  
CreateList("list")  
```  
  
### GetList  
  
Sygnatura metody:  
  
**Int32[] GetList(System.String)**  
  
#### Parametry  
* listname: List name.  
  
Opis:  
  
**Zwraca wszystkie elementy listy, do używania wraz z pętlami itd.**  
  
Przykład:  
  
```python  
GetList("list")  
```  
  
### InList  
  
Sygnatura metody:  
  
**Boolean InList(System.String, Int32)**  
  
#### Parametry  
* listname: List name.  
* value: Integer value - See description for usage.  
  
Opis:  
  
**Sprwadza, czy lista zawiera podany element.**  
  
Przykład:  
  
```python  
if InList("shmoo", 1):  
```  
  
### List  
  
Sygnatura metody:  
  
**Int32 List(System.String)**  
  
#### Parametry  
* listname: List name.  
  
Opis:  
  
**Zwraca liczbę elementów w liście.**  
  
Przykład:  
  
```python  
if List("list") < 5:  
```  
  
### ListExists  
  
Sygnatura metody:  
  
**Boolean ListExists(System.String)**  
  
#### Parametry  
* listname: List name.  
  
Opis:  
  
**Zwraca "true" jeśli lista istnieje, "false" jeśli nie istnieje.**  
  
Przykład:  
  
```python  
if ListExists("list"):  
```  
  
### PushList  
  
Sygnatura metody:  
  
**Void PushList(System.String, Int32)**  
  
#### Parametry  
* listname: List name.  
* value: Integer value - See description for usage.  
  
Opis:  
  
**Dodaje element na koniec listy. Polecenie utworzy listę jeśli nie istnieje.**  
  
Przykład:  
  
```python  
PushList("list", 1)  
```  
  
### RemoveList  
  
Sygnatura metody:  
  
**Void RemoveList(System.String)**  
  
#### Parametry  
* listname: List name.  
  
Opis:  
  
**Usuwa listę o podanej nazwie.**  
  
Przykład:  
  
```python  
RemoveList("list")  
```  
  



