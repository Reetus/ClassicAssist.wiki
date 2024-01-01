# Lista komend makr  
Utworzono na 01.01.2024 09:45:01  
Wersja: 0.4.425-prerelease+13.05d6669675767b51088de6f48576f41c52927487  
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
  



