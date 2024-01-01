# Lista komend makr  
Utworzono na 01.01.2024 08:12:37  
Wersja: 0.4.424+a09560b3aaca8e2f31885410196f50e92c69f37e  
Aru (ŁCh)  
  
## World Map  
### AddMapMarker  
  
Sygnatura metody:  
  
**Void AddMapMarker(System.String, Int32, Int32, Int32, Int32, System.String)**  
  
#### Parametry  
* name: Zmienna string reprezentująca nazwę, np. "Snoopy".  
* x: Koordynata X.  
* y: Koordynata Y.  
* facet: Zmianna typu integer - zobacz opis, aby zobaczyć użycie.  
* zoomlevel: Zmianna typu integer - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
* iconname: Zmienna typu string - zobacz opis, aby zobaczyć użycie. (Opcjonalny)  
  
Opis:  
  
**Adds a marker on the world map**  
  
Przykład:  
  
```python  
AddMapMarker("Treasure", 1000, 1000, 0)  
```  
  
### ClearMapMarkers  
  
Sygnatura metody:  
  
**Void ClearMapMarkers()**  
  
Opis:  
  
**Clears all map markers**  
  
Przykład:  
  
```python  
ClearMapMarkers()  
```  
  
### RemoveMapMarker  
  
Sygnatura metody:  
  
**Void RemoveMapMarker(System.String)**  
  
#### Parametry  
* name: Zmienna typu string - zobacz opis, aby zobaczyć użycie.  
  
Opis:  
  
**Removes all map markers with the specified name from the world map**  
  
Przykład:  
  
```python  
RemoveMapMarker("Treasure")  
```  
  



