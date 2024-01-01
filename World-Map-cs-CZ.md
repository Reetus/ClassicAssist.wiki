# Seznam příkazů ClassicAssist  
Generováno na 01.01.2024 10:00:59  
Verze: 0.4.424+a09560b3aaca8e2f31885410196f50e92c69f37e  
PoodyCZ(Dorchaide)  
  
## World Map  
### AddMapMarker  
  
Podpis metody:  
  
**Void AddMapMarker(System.String, Int32, Int32, Int32, Int32, System.String)**  
  
#### Parametry  
* name: Řetězec reprezentující název, např. "Snoopy".  
* x: Souřadnice X.  
* y: Souřadnice Y.  
* facet: Číslo - viz popisek.  
* zoomlevel: Číslo - viz popisek. (Volitelný)  
* iconname: Řetězec - viz popisek. (Volitelný)  
  
Popis:  
  
**Adds a marker on the world map**  
  
Příklad:  
  
```python  
AddMapMarker("Treasure", 1000, 1000, 0)  
```  
  
### ClearMapMarkers  
  
Podpis metody:  
  
**Void ClearMapMarkers()**  
  
Popis:  
  
**Clears all map markers**  
  
Příklad:  
  
```python  
ClearMapMarkers()  
```  
  
### RemoveMapMarker  
  
Podpis metody:  
  
**Void RemoveMapMarker(System.String)**  
  
#### Parametry  
* name: Řetězec - viz popisek.  
  
Popis:  
  
**Removes all map markers with the specified name from the world map**  
  
Příklad:  
  
```python  
RemoveMapMarker("Treasure")  
```  
  



