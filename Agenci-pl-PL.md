# Lista komend makr  
Utworzono na 20.06.2020 00:07:34  
Wersja: 0.2.114.183  
Aru (ŁCh)  
  
## Agenci  
### Counter  
  
Sygnatura metody:  
  
**Int32 Counter(System.String)**  
  
#### Parametry  
* name: Agent entry name.  
  
Opis:  
  
**Zwraca obecną liczbę z licznika podanego agenta zliczania (Counter Agent).**  
  
Przykład:  
  
```python  
Counter("bm")  
```  
  
### Dress  
  
Sygnatura metody:  
  
**Void Dress(System.String)**  
  
#### Parametry  
* name: Agent entry name. (Opcjonalny)  
  
Opis:  
  
**Zakłada wszystkie przedmioty z wybranego agenra ubioru (Dress Agent).**  
  
Przykład:  
  
```python  
Dress("Dress-1")  
```  
  
### DressConfig  
  
Sygnatura metody:  
  
**Void DressConfig()**  
  
Opis:  
  
**Dodaje wszystkie założone przedmioty to temporalnej listy, która nie jest persystentna. Po zamknięciu klienta lista jest niszczona.**  
  
Przykład:  
  
```python  
DressConfig()  
```  
  
### Dressing  
  
Sygnatura metody:  
  
**Boolean Dressing()**  
  
Opis:  
  
**Zwraca "true" jeżeli agent ubioru obecnie wykonuje czynność zakładania/zdejmowania.**  
  
Przykład:  
  
```python  
if Dressing():  
```  
  
### Organizer  
  
Sygnatura metody:  
  
**Void Organizer(System.String, System.Object, System.Object)**  
  
#### Parametry  
* name: Agent entry name.  
* sourcecontainer: An entity serial in integer or hex format, or an alias string such as "self". (Opcjonalny)  
* destinationcontainer: An entity serial in integer or hex format, or an alias string such as "self". (Opcjonalny)  
  
Opis:  
  
**Wykonuje wybranego agenta organizacji.**  
  
Przykład:  
  
```python  
Organize("Organizer-1")  
```  
  
### Organizing  
  
Sygnatura metody:  
  
**Boolean Organizing()**  
  
Opis:  
  
**Zwraca "true" jeżeli obecnie jest uruchomiony agnet organizacji.**  
  
Przykład:  
  
```python  
if Organizing():  
```  
  
### SetAutolootContainer  
  
Sygnatura metody:  
  
**Void SetAutolootContainer(System.Object)**  
  
#### Parametry  
* obj: An entity serial in integer or hex format, or an alias string such as "self".  
  
Opis:  
  
**Ustawia kontener przechowywania obiektów dla agenta autoloot.**  
  
Przykład:  
  
```python  
SetAutolootContainer("backpack")  
```  
  
### Undress  
  
Sygnatura metody:  
  
**Void Undress(System.String)**  
  
#### Parametry  
* name: Agent entry name.  
  
Opis:  
  
**Zdejmij wszystkie przedmioty podanego agenta ubioru.**  
  
Przykład:  
  
```python  
Undress("Dress-1")  
```  
  



