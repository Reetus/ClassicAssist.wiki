# Lista komend makr  
Utworzono na 11.08.2026 19:11:01  
Wersja: 5.0.4+ad524d3b372995f64349e2905a54266f96789c1f  
Aru (ŁCh)  
  
## Mapa świata  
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
  



